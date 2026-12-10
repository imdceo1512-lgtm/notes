# J-04: Testable, Idempotent Administrative Automation and Ambiguous Timeout Handling

```
Lesson ID: J-04
Domain: 10-automation-operational-engineering
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Python / Shell / Ansible Db2 Automation)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Universal idempotency patterns (`SYSCAT.*` state checks before DDL/GRANT/CFG) and SQLSTATE-aware retry classification.
  - DPF / pureScale: Query `MON_GET_*(-2)` across all members during post-timeout state reconciliation so partial/remote member completion isn't misread!
Required Authority: DBADM / SYSADM / SECADM (depending on managed object); test harness requires disposable `LABDB` + unit mocks.
Verification Status: Reference-checked against IBM Db2 12.1 SQLSTATEs & SRE reliability patterns; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Design Db2 administrative automation that is **Idempotent** (running the script 1x or 10x converges cleanly to the exact desired state with `changed=false` and zero `SQL0601N` duplicate-object errors), **SQLSTATE-aware** (retrying transient `40001` lock conflicts while failing fast on `42501` auth errors), and safe under **Ambiguous Timeouts** (checking server state *after* a network timeout before retrying!).

**When to use:** Automated schema/tablespace/bufferpool provisioning, `GRANT` / `DB CFG` drift enforcement, CI/CD database pipelines, and resilient job runners.

**Safest first step:** Always implement **Check -> Diff -> Act -> Verify** against `SYSCAT.*` or `SYSIBMADM.DBCFG`, and whenever a remote mutation times out (`SQL30081N` / `TimeoutExpired`), **query the database state first** before assuming the command failed!

---

## 2. Learn the Concept

### Idempotency & The Ambiguous Timeout Trap

Suppose your automation script runs `CREATE BUFFERPOOL bp_32k SIZE 10000 PAGESIZE 32768`, and the client TCP connection times out at 10 seconds. **Did the `CREATE BUFFERPOOL` fail, or did it succeed on the Db2 server right before the ACK packet dropped?** That is an **Ambiguous Timeout**.

```mermaid
flowchart TD
    Start["Desired State:\nEnsure BP_32K Exists (PAGESIZE 32K)"] --> Check["1. Read Current State\nSELECT COUNT(*) FROM SYSCAT.BUFFERPOOLS WHERE BPNAME='BP_32K'"]
    Check -->|"Exists & Matches"| NoOp["Return OK (changed = False)"]
    Check -->|"Missing"| Apply["2. Apply Mutation\nCREATE BUFFERPOOL BP_32K ..."]
    Apply -->|"SQLCODE 0"| Verify["Verify Post-State -> changed = True"]
    Apply -->|"Transient SQLSTATE 40001\n(Deadlock / Lock Timeout)"| Backoff["Exponential Backoff + Jitter -> Retry"]
    Apply -->|"Ambiguous Timeout\n(SQL30081N / TimeoutExpired)"| Reconcile["3. DO NOT Blindly Retry!\nRe-connect & Query SYSCAT.BUFFERPOOLS!"]
    Reconcile -->|"Already Created!"| Verify
    Reconcile -->|"Still Missing"| Apply
    Apply -->|"Permanent SQLSTATE 42501/42601\n(Privilege / Syntax)"| FailFast["Fail Fast Immediately (No Retry!)"]
```

### Critical Engineering Concepts:
1. **Check-Then-Act Idempotency:**
   - Never run bare `CREATE BUFFERPOOL ...` or `CREATE TABLE ...` in repeatable automation without checking `SYSCAT.BUFFERPOOLS` / `SYSCAT.TABLES` first (unless explicitly using Db2's `CREATE OR REPLACE` where supported, e.g., views, triggers, procedures, variables!).
   - For `DB CFG` / `DBM CFG`: Read `SYSIBMADM.DBCFG` (`VALUE` vs `DEFERRED_VALUE`) or `GET DB CFG SHOW DETAIL`; execute `UPDATE DB CFG` **only** if current/deferred value differs from desired value!
2. **Retryable vs. Non-Retryable SQLSTATEs:**
   - **Retry with exponential backoff + jitter:** `40001` (`SQL0911N` deadlock/lock timeout), transient `57019` during brief failover/reconnect (`SQL30108N` ACR).
   - **NEVER retry (Fail Fast!):** `42501` (`SQL0551N` permission denied), `42601` (`SQL0104N` syntax error), `23505` (`SQL0803N` duplicate key), `57011` (`SQL0289N`/`SQL0968C` disk full). Retrying bad credentials locks out PAM accounts!
3. **Resolving Ambiguous Timeouts:** For non-idempotent actions (like `INSERT` without unique key or `BACKUP` or `TAKEOVER HADR`), blindly retrying after a timeout can run the action twice! Always query `MON_GET_UTILITY`, `LIST HISTORY`, `db2pd -hadr`, or `SYSCAT.*` first to observe whether the timed-out operation actually started or finished on the server!

---

## 3. Choose an Approach

| Operation Type | Idempotency Mechanism | Timeout Reconciliation Check |
|---|---|---|
| **Views, Procedures, Functions, Triggers** | Native `CREATE OR REPLACE ...` | Re-query `SYSCAT.ROUTINES` / `VIEWS` (`VALID='Y'`) |
| **Tablespaces, Bufferpools, Roles, Tables** | Pre-check `SYSCAT.TABLESPACES` / `BUFFERPOOLS` / `ROLES` / `TABLES` | Re-query exact catalog table after timeout before retrying |
| **`DB CFG` / `DBM CFG` updates** | Diff against `SYSIBMADM.DBCFG` / `DBMCFG` (`NAME`, `VALUE`, `DEFERRED_VALUE`) | Re-query `SYSIBMADM.DBCFG` |
| **Data mutations (`INSERT`/`UPDATE`)** | `MERGE INTO ...` keyed by natural primary key or idempotency token | Query target row by natural key / `idempotency_key` |

---

## 4. Understand the Lifecycle

```
[ 1. Read Current State (SYSCAT / SYSIBMADM) ]
[ 2. Compute Desired vs Current Diff -> If Equal, Return changed=False ]
[ 3. Apply Change with Bounded Timeout ]
[ 4. On Error: Classify SQLSTATE (Retryable 40001 vs Fail-Fast 42xxx) ]
[ 5. On Ambiguous Timeout: Query State First -> Reconcile Before Retry! ]
[ 6. Post-Verify Final State Matches Contract ]
```

---

## 5. Do the Work

### Branch 1: Write and Unit-Test an Idempotent Bufferpool & `DB CFG` Provisioner in Python
*Target:* Python 3 Script  
*Identity:* `db2inst1`  
*Required Authority:* `DBADM` / `SYSADM`

#### Step 1: Precheck Python Environment & Target Catalog Readability
```bash
python3 --version
db2 "CONNECT TO LABDB" && db2 "SELECT COUNT(*) FROM SYSCAT.BUFFERPOOLS" && db2 "CONNECT RESET"
```

#### Step 2: Author Idempotent Provisioning Module (`/tmp/idempotent_cfg.py`)
```python
#!/usr/bin/env python3
"""Idempotent Db2 bufferpool & DB CFG manager with SQLSTATE retry & timeout reconciliation."""
import random
import time

RETRYABLE_SQLSTATES = {"40001"}  # Deadlock / lock timeout


def is_timeout_error(exc: Exception) -> bool:
    msg = str(exc)
    return "SQL30081N" in msg or "SQLSTATE=08001" in msg or "Timeout" in msg


def ensure_bufferpool(cur, bp_name: str, pagesize: int = 32768) -> dict:
    bp_upper = bp_name.upper()

    def exists() -> bool:
        cur.execute("SELECT COUNT(*) FROM SYSCAT.BUFFERPOOLS WHERE BPNAME = ?", (bp_upper,))
        return cur.fetchone()[0] > 0

    if exists():
        return {"object": bp_upper, "changed": False, "status": "already_present"}

    ddl = f"CREATE BUFFERPOOL {bp_upper} IMMEDIATE SIZE AUTOMATIC PAGESIZE {pagesize}"
    for attempt in range(1, 4):
        try:
            cur.execute(ddl)
            return {"object": bp_upper, "changed": True, "status": "created"}
        except Exception as exc:
            err = str(exc)
            # Ambiguous timeout check: did server create it before socket dropped?
            if is_timeout_error(exc):
                if exists():
                    return {"object": bp_upper, "changed": True, "status": "created_verified_after_timeout"}
            # SQLSTATE retry check (e.g. 40001 catalog lock timeout)
            if any(st in err for st in RETRYABLE_SQLSTATES) and attempt < 3:
                time.sleep((2 ** attempt) + random.uniform(0, 0.5))
                continue
            raise
```

#### Step 3: Unit-Test Idempotency & Ambiguous Timeout Using Python `unittest.mock`
```bash
python3 - << 'EOF'
from unittest.mock import MagicMock
import sys; sys.path.insert(0, "/tmp")
from idempotent_cfg import ensure_bufferpool

# Test 1: Already exists -> changed=False, DDL never called!
cur1 = MagicMock()
cur1.fetchone.return_value = (1,)
res1 = ensure_bufferpool(cur1, "BP_32K")
assert res1 == {"object": "BP_32K", "changed": False, "status": "already_present"}, res1

# Test 2: Ambiguous timeout after CREATE actually succeeded on server!
cur2 = MagicMock()
cur2.fetchone.side_effect = [(0,), (1,)]  # 1st check: missing; post-timeout check: exists!
def side_effect(sql, params=None):
    if sql.startswith("CREATE BUFFERPOOL"):
        raise RuntimeError("SQL30081N Communication timeout SQLSTATE=08001")
cur2.execute.side_effect = side_effect
res2 = ensure_bufferpool(cur2, "BP_32K")
assert res2["status"] == "created_verified_after_timeout", res2
print("All idempotency & ambiguous-timeout unit tests PASSED!")
EOF
rm -f /tmp/idempotent_cfg.py
```

#### Step 4: Expected Result
- Both tests pass cleanly: existing objects return `changed=False`, and ambiguous timeouts query `SYSCAT.BUFFERPOOLS` before retrying!

#### Step 5: Rollback / Escalation Boundary
```bash
rm -f /tmp/idempotent_cfg.py
```
- **Escalation boundary:** If a live timeout reconciliation check cannot reconnect to query `SYSCAT.*` or `MON_GET_UTILITY`, halt retries and escalate to the on-call DBA rather than issuing duplicate `CREATE` or `TAKEOVER` commands.

---

## 6. Worked Example

### Realistic Scenario: Idempotent `MERGE` Preventing Duplicate Transfers After Timeout
A nightly job retries after a client `TimeoutExpired` while loading daily settlement adjustments.

```sql
-- NON-IDEMPOTENT (DANGEROUS on timeout retry!):
INSERT INTO app.settlements (batch_id, acct_id, amount) VALUES ('B20261210', 4412, 500.00);
-- If first call timed out after server committed, retry inserts a SECOND $500!

-- IDEMPOTENT (SAFE on 1x or 10x retries!):
MERGE INTO app.settlements AS T
USING (VALUES ('B20261210', 4412, 500.00)) AS S(batch_id, acct_id, amount)
   ON T.batch_id = S.batch_id AND T.acct_id = S.acct_id
WHEN NOT MATCHED THEN
   INSERT (batch_id, acct_id, amount) VALUES (S.batch_id, S.acct_id, S.amount);
```

**Interpretation:**
- Keying `MERGE INTO` on `(batch_id, acct_id)` ensures that even if the client times out after the server commits and retries 3 times, the row exists at most once!

---

## 7. Diagnose Problems

### Issue 1: Automation Retry Loop Locks Out Service Account in PAM
- **Symptom:** Script hits `SQL30082N rc=24` (bad password after secret rotation) and retries 10 times in 5 seconds, triggering `pam_faillock` account lockout across all other healthy services using that account!
- **Evidence Collection:**
  ```bash
  faillock --user svc_etl
  grep -i "svc_etl" /var/log/secure
  ```
- **Diagnostic Signature:** Retry loop wrapped around *all* exceptions instead of filtering strictly for retryable SQLSTATEs (`40001`).
- **Root Cause:** Retrying non-transient authentication errors (`SQLSTATE 08001` / `SQL30082N`) triggers OS brute-force protection.
- **Safe Correction:** Classify errors explicitly: **Fail fast immediately** on `SQL30082N` (`42501`, `42601`, `23505`, `57011`); retry **only** `SQLSTATE 40001` (or verified `SQL30108N` ACR reconnect).
- **Recheck:** Unit-test mock failure with `SQL30082N` and verify `execute` is called strictly **once**.
- **Unsafe Fix to Avoid:** Never disable OS `pam_faillock` brute-force protection to accommodate sloppy retry loops!

### Issue 2: Blind Retry After Timeout Triggers `SQL0601N` or Double `TAKEOVER HADR`
- **Symptom:** Automation ran `BACKUP` or `CREATE TABLE` -> timed out -> immediately retried -> crashed with `SQL0601N` (object exists) or `SQL2048N` (backup already running)!
- **Evidence Collection:** Check `MON_GET_UTILITY(-2)` and `SYSCAT.TABLES`.
- **Diagnostic Signature:** First invocation is still active (or already completed) on the server!
- **Root Cause:** Client socket timeout disconnected or timed out waiting, while the server kept executing the command.
- **Safe Correction:** In the `Timeout` handler, **always query `MON_GET_UTILITY` / `SYSCAT.*` / `db2pd -hadr` first** to reconcile real server state before deciding whether to wait, skip, or retry!
- **Recheck:** Test timeout path in unit harness with server-already-applied mock.
- **Unsafe Fix to Avoid:** Never assume a client-side `TimeoutExpired` means "nothing happened on the Db2 server"!

---

## 8. Practice

### Guided Lab: Verify Idempotent `SYSIBMADM.DBCFG` Diffing in SQL

#### Lab Objectives:
1. Query `SYSIBMADM.DBCFG` to compare `VALUE` vs `DEFERRED_VALUE` programmatically.
2. Verify idempotent `CHECK -> DIFF -> UPDATE` SQL logic on `LABDB`.
3. Confirm second run produces zero changes.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB and inspect SYSIBMADM.DBCFG programmatic view
db2 "CONNECT TO LABDB"
db2 "SELECT NAME, VALUE, DEFERRED_VALUE, VALUE_FLAGS \
     FROM SYSIBMADM.DBCFG \
     WHERE NAME IN ('locktimeout', 'logprimary', 'auto_del_rec_obj')"

# 2. Check current BUFFERPOOLS catalog (precheck pattern for idempotent DDL)
db2 "SELECT BPNAME, NPAGES, PAGESIZE FROM SYSCAT.BUFFERPOOLS WHERE BPNAME = 'IBMDEFAULTBP'"
db2 "CONNECT RESET"
```

**Expected Result:** `SYSIBMADM.DBCFG` returns structured SQL rows ideal for programmatic diffing before issuing `UPDATE DB CFG`.

#### Safe Failure Drill:
Query a non-existent bufferpool (`'BP_DOES_NOT_EXIST'`) and verify a non-retryable failure (`SQL0551N` / `42501` or `SQL30082N`) fails in a single attempt without retrying:
```bash
db2 "CONNECT TO LABDB"
rc=0; db2 -x "SELECT BPNAME FROM SYSCAT.BUFFERPOOLS WHERE BPNAME = 'BP_DOES_NOT_EXIST'" || rc=$?
echo "Missing object check CLP_RC=${rc} (1 = 0 rows -> needs creation)"
db2 "CONNECT RESET"
```

#### Cleanup / Reset:
```bash
rm -f /tmp/idempotent_cfg.py
db2 terminate >/dev/null 2>&1 || true
```
*(Read-only SQL & unit-mock lab; no bufferpools or `DB CFG` parameters were modified.)*

#### Explanation:
Querying `SYSCAT.BUFFERPOOLS` and `SYSIBMADM.DBCFG` before applying changes implements **Check -> Diff -> Act**, returning `changed=False` when compliant and detecting `rc=1` (missing) cleanly. On an ambiguous network timeout, re-checking catalog state prevents false-positive failures or duplicate-object (`SQL0601N`) errors.

---

## 9. Check Understanding

1. **What are the three rules of an idempotent Db2 provisioning script?**  
   *Answer:* (1) **Inspect current state** in `SYSCAT.*` / `SYSIBMADM.*` first; (2) **apply mutations only if current != desired** (returning `changed=false` cleanly when already compliant); and (3) **verify final state** matches the target contract.

2. **Why should your automation script NEVER blindly retry a `CREATE` or `TAKEOVER HADR` command immediately after a network timeout?**  
   *Answer:* A network timeout is **ambiguous**: the Db2 server may have received and executed (or be actively executing) the request right before the response packet dropped. Always reconnect and **query the server's actual state** (`SYSCAT.*`, `MON_GET_UTILITY`, `MON_GET_HADR`) before deciding whether to wait, succeed, or retry.

3. **Which Db2 `SQLSTATE` should trigger an exponential-backoff retry, and which `SQLSTATE`s must fail fast immediately?**  
   *Answer:* Retry **`40001`** (`SQL0911N` deadlock/lock timeout) with backoff + jitter. Fail fast immediately on **`42501`** (privilege denied), **`42601`** (syntax error), **`23505`** (unique violation), **`57011`** (disk/log full), and **`SQL30082N`** (auth failure, to avoid PAM account lockouts).

---

## 10. Look It Up Later

### Idempotent Automation Quick Reference:
- [ ] Precheck DB CFG programmatically: `SELECT NAME, VALUE, DEFERRED_VALUE FROM SYSIBMADM.DBCFG`.
- [ ] Precheck objects: `SYSCAT.TABLES`, `SYSCAT.BUFFERPOOLS`, `SYSCAT.TABLESPACES`, `SYSCAT.ROLES`.
- [ ] Idempotent data upsert: `MERGE INTO ... ON (...) WHEN NOT MATCHED THEN INSERT ...`.
- [ ] Retry ONLY transient `SQLSTATE 40001`; fail fast on auth/syntax/disk errors.
- [ ] On ambiguous timeout: **Query server state first** (`MON_GET_UTILITY` / `SYSCAT.*`)!

### Related Lessons:
- [J-03: Python Automation (`ibm_db`, Timeouts, Secrets)](J-03-python-automation-ibm-db-timeouts-secrets.md)
- [J-06: Fleet Automation, Canaries, Concurrency Limits, and Rollback](J-06-fleet-automation-canaries-concurrency-rollback.md)

### Authoritative References:
- [IBM Documentation: Configuration parameters summary](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-configuration-summary)
- [IBM Documentation: MON_GET_DATABASE table function - Get database metrics](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
