# H-05: Locks, Deadlocks, Isolation, Transaction Design, and Safe Intervention

```
Lesson ID: H-05
Domain: 08-performance-concurrency-maintenance
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical lock modes (`IS`, `IX`, `S`, `U`, `X`, `Z`), `LOCKLIST`/`MAXLOCKS`, `LOCKTIMEOUT`, `CUR_COMMIT`, and `db2dlock` EDU.
  - DPF / pureScale: In DPF, `db2dlock` detects cross-partition global deadlocks; in pureScale, Global Lock Manager (GLM) on the CF coordinates row/table locks across members.
Required Authority: SYSMON (`MON_GET_LOCKWAITS`, `db2pd -wlocks`); DBADM/SYSADM (`LOCKLIST`, `LOCKTIMEOUT`, `FORCE APPLICATION`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Diagnose and resolve lock contention, **lock escalations (`SQL0912N` / `LOCK_ESCALS`)**, **lock timeouts (`SQL0911N rc=68`)**, and **deadlocks (`SQL0911N rc=2`)** using `MON_GET_LOCKWAITS` and `db2pd -wlocks`, protect concurrency with **`CUR_COMMIT`** and proper `LOCKTIMEOUT` / `LOCKLIST AUTOMATIC` settings, and fix transaction design root causes.

**When to use:** Application queries hang waiting on locks, `LOCK_WAIT_TIME` dominates `H-01` time-spent breakdown, or `SQL0911N` / `SQL0912N` errors spike in application logs.

**Safest first step:** Query `SELECT * FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))` (or `db2pd -db LABDB -wlocks`) to find the **Root Holder (`HLD_APPLICATION_HANDLE`)** at the head of the wait chain before forcing anything!

---

## 2. Learn the Concept

### Lock Modes, Escalation, Deadlocks & `CUR_COMMIT`

```mermaid
flowchart TD
    subgraph LockChain["Blocking Chain (Identify Root Holder!)"]
        H["Root Holder: AppHandle 412\n(Idle in UOW! Holds Row X Lock)"]
        W1["Waiter 1: AppHandle 519\n(Requests Row U Lock -> Holds Table IX)"]
        W2["Waiter 2: AppHandle 603\n(Requests Row S/X Lock)"]
        W1 -->|Blocked By| H
        W2 -->|Blocked By| W1
    end

    subgraph DeadlockCycle["Deadlock (SQL0911N rc=2)"]
        A["Tx A holds Row 1 (X)\nRequests Row 2 (X)"]
        B["Tx B holds Row 2 (X)\nRequests Row 1 (X)"]
        A -->|Waits On| B
        B -->|Waits On| A
        DL["db2dlock EDU breaks cycle\nRolls back 1 victim!"]
    end
```

### Key Architectural Concepts:
1. **Common Lock Modes:**
   - **`IS` / `IX` (Intent Share / Intent Exclusive):** Table-level markers allowing fine-grained **Row** locks underneath (`S`/`X`).
   - **`S` (Share):** Read lock (skipped cleanly by `CS` + `CUR_COMMIT`!).
   - **`U` (Update):** Acquired during `SELECT ... FOR UPDATE`; compatible with `S`, upgrades to `X` on modification—prevents common read-then-write deadlocks!
   - **`X` (Exclusive):** Row or table modification lock (`INSERT`/`UPDATE`/`DELETE`).
   - **`Z` (Super-Exclusive):** Required for `DROP`/`ALTER`/`REORG`/`TRUNCATE`—blocks everyone!
2. **Lock Escalation (`LOCKLIST` & `MAXLOCKS`):**
   - Each lock consumes bytes in `LOCKLIST`. If a single huge batch modifies 500,000 rows without intermediate `COMMIT`s and exceeds `MAXLOCKS` % of `LOCKLIST`, Db2 **escalates** thousands of row locks into a **single Exclusive (`X`) or Share (`S`) Table Lock**, blocking every other user on that table!
   - Setting `LOCKLIST AUTOMATIC` and `MAXLOCKS AUTOMATIC` lets STMM expand lock memory dynamically instead of escalating prematurely.
3. **`LOCKTIMEOUT` (Seconds):**
   - Never leave `LOCKTIMEOUT = -1` (infinite wait—causes silent app thread pool hangs!). Production OLTP standard is **`15` to `30` seconds**, so blocked transactions fail cleanly with `SQL0911N rc=68` instead of piling up forever.
4. **Deadlock (`rc=2`) vs. Lock Timeout (`rc=68`):**
   - **Deadlock (`rc=2`):** Cyclic wait (`A -> B -> A`). Detected periodically (`DLCHKTIME`, e.g., `10000 ms`) by the `db2dlock` EDU, which rolls back the cheaper victim (`SQL0911N rc=2`).
   - **Lock Timeout (`rc=68`):** Linear wait (`B -> A`) exceeding `LOCKTIMEOUT`. Captured historically via a `LOCKING` event monitor (`E-05`).

---

## 3. Choose an Approach

| Concurrency Issue | Best Immediate Triage | Long-Term Root Fix | Avoid |
|---|---|---|---|
| **Single blocking chain** | Find Root Holder via `MON_GET_LOCKWAITS` -> inspect UOW -> `FORCE APPLICATION (<root>)` | Commit transactions sooner; never leave UOW open during user think-time / HTTP calls | Forcing Waiters (`519`, `603`) instead of Root Holder (`412`) |
| **Readers blocking Writers** | Verify `CUR_COMMIT = ON` (`DB CFG`) and `CS` isolation | Ensure reporting jobs don't accidentally run with `RR`/`RS` | Switching transactional apps to `UR` (dirty reads!) |
| **Lock Escalations (`LOCK_ESCALS > 0`)** | Set `LOCKLIST AUTOMATIC` + `MAXLOCKS AUTOMATIC` | Batch `DELETE`/`UPDATE` in chunks of 5,000–10,000 rows with `COMMIT` | Setting `LOCKLIST` huge while leaving batch commits disabled (still causes log full!) |
| **Frequent Deadlocks (`rc=2`)** | Enable `LOCKING` Event Monitor (`E-05`) | Access tables & rows in consistent canonical order; use `FOR UPDATE` (`U` lock) | Catching `SQL0911N` by ignoring errors without retry logic |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Configure Defensive Locking Defaults ]
   - Set LOCKTIMEOUT 30, CUR_COMMIT ON, LOCKLIST AUTOMATIC, MAXLOCKS AUTOMATIC.
   - Keep LOCKING UE Event Monitor ready (MON_DEADLOCK + MON_LOCKTIMEOUT = HIST_AND_VALUES).
         │
         ▼
[ Phase 2: Live Contention Triage ]
   - Query MON_GET_LOCKWAITS(NULL, -2) (or db2pd -wlocks if DB slow).
   - Trace HLD_APPLICATION_HANDLE recursively to find the Root Holder (not itself waiting!).
         │
         ▼
[ Phase 3: Safe Intervention ]
   - Inspect Root Holder UOW (MON_GET_UNIT_OF_WORK) & SQL text.
   - Notify owner or execute FORCE APPLICATION (<Root_Handle>).
         │
         ▼
[ Phase 4: Prevent Recurrence ]
   - Fix application commit boundaries, missing indexes (scans lock MORE rows!), or lock ordering.
```

---

## 5. Do the Work

### Branch 1: Configure Safe Locking Defaults & Trace Root Blockers
*Target:* Db2 CLP on `LABDB`  
*Identity:* `db2inst1`  
*Required Authority:* `DBADM` (`DB CFG`); `SYSMON` (queries); `SYSADM`/`SYSMAINT` (`FORCE`)

#### Step 1: Precheck Locking Configuration & Cumulative Escalations
```bash
# 1. Check LOCKTIMEOUT, LOCKLIST, MAXLOCKS, DLCHKTIME, CUR_COMMIT
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -iE "LOCKTIMEOUT|LOCKLIST|MAXLOCKS|DLCHKTIME|CUR_COMMIT"

# 2. Check historical lock timeouts, deadlocks, and escalations
db2 "SELECT DEADLOCKS, LOCK_TIMEOUTS, LOCK_ESCALS, LOCK_WAIT_TIME FROM TABLE(MON_GET_DATABASE(-2))"
```

#### Step 2: Scoped Execution — Apply Production-Safe Locking Settings
```bash
db2 "UPDATE DB CFG FOR LABDB USING \
     LOCKTIMEOUT 30 \
     LOCKLIST AUTOMATIC \
     MAXLOCKS AUTOMATIC \
     CUR_COMMIT ON IMMEDIATE"

# Note: Concurrency Registry Variables (use cautiously for legacy lock-avoidance if CUR_COMMIT cannot apply):
# DB2_SKIPINSERTED=ON (skip uncommitted inserted rows), DB2_EVALUNCOMMITTED=ON, DB2_SKIPDELETED=ON
# DB2_PARALLEL_IO=*:16 (for multi-disk RAID/SAN prefetching in container striping)
```
*(Note: `CUR_COMMIT ON` may require reactivation if previously `OFF`—check `SHOW DETAIL`!)*

#### Step 3: Live Root-Blocker Isolation Query
```bash
# Find active lock waiters and holders (with SQL text if available)
db2 "SELECT W.HLD_APPLICATION_HANDLE AS HOLDER, \
            W.HLD_USERID, \
            W.REQ_APPLICATION_HANDLE AS WAITER, \
            W.LOCK_OBJECT_TYPE, \
            W.LOCK_MODE, \
            W.LOCK_MODE_REQUESTED, \
            TIMESTAMPDIFF(2, CHAR(CURRENT TIMESTAMP - W.LOCK_WAIT_START_TIME)) AS WAIT_SEC \
     FROM TABLE(MON_GET_LOCKWAITS(NULL, -2)) AS W \
     ORDER BY WAIT_SEC DESC"
```

#### Step 4: Postcheck Verification
```bash
# Also check who is NOT waiting on anyone (the true Root Blocker!):
db2 "SELECT DISTINCT HLD_APPLICATION_HANDLE AS ROOT_HOLDER \
     FROM TABLE(MON_GET_LOCKWAITS(NULL, -2)) \
     WHERE HLD_APPLICATION_HANDLE NOT IN (SELECT REQ_APPLICATION_HANDLE FROM TABLE(MON_GET_LOCKWAITS(NULL, -2)))"
```

#### Step 5: Rollback / Escalation Boundary
- Record original `LOCKTIMEOUT`, `LOCKLIST`, `MAXLOCKS`, and `CUR_COMMIT` values (Step 1) before applying changes.
- **Rollback:** Revert `LOCKTIMEOUT`, `LOCKLIST`, or `MAXLOCKS` via `UPDATE DB CFG FOR LABDB USING ... IMMEDIATE` (or during maintenance if `CUR_COMMIT` requires reactivation).
- **Escalation Boundary:** Never force waiters or blindly force a massive long-running batch Root Holder without estimating its `ROLLBACK` duration (`MON_GET_UNIT_OF_WORK` / `UOW_LOG_SPACE_USED`)—forcing a huge uncommitted UOW can stall the database even longer during rollback; escalate to the application owner first.

---

## 6. Worked Example

### Realistic Scenario: Eliminating Lock Escalation (`SQL0912N`) During Nightly Purge
Nightly purge `DELETE FROM app.audit_events WHERE event_dt < CURRENT DATE - 90 DAYS` escalates to a table `X` lock, blocking all logins!

```bash
# 1. Check MON_GET_DATABASE:
[db2inst1@db2node01 ~]$ db2 "SELECT LOCK_ESCALS, LOCK_TIMEOUTS FROM TABLE(MON_GET_DATABASE(-2))"
LOCK_ESCALS          LOCK_TIMEOUTS
-------------------- --------------------
                  14                  289

# 2. Root cause: Purge matched 850,000 rows in ONE single UOW, blowing past MAXLOCKS!
# 3. Fix: Chunk the purge into 5,000-row committed batches (via FETCH FIRST 5000 ROWS ONLY loop):
[db2inst1@db2node01 ~]$ db2 "DELETE FROM (SELECT 1 FROM app.audit_events WHERE event_dt < CURRENT DATE - 90 DAYS FETCH FIRST 5000 ROWS ONLY)"
# Commit after every 5,000 rows inside a simple loop until SQLCODE = +100 (0 rows deleted)!
```

**Interpretation:**
- Even with `LOCKLIST AUTOMATIC`, holding 850,000 exclusive row locks in one UOW risks escalation (`SQL0912N`) and log exhaustion (`SQL0964C`).
- Chunking deletes into `FETCH FIRST 5000 ROWS ONLY` + `COMMIT` keeps row locks tiny, eliminates `LOCK_ESCALS`, and lets concurrent OLTP run smoothly!

---

## 7. Diagnose Problems

### Issue 1: Unindexed Foreign Key Causes Full-Table Lock Escalation on Parent `DELETE`
- **Symptom:** Deleting 1 customer from `app.customers` freezes the entire `app.orders` table (`LOCK_WAIT_TIME` spikes across all order inserts)!
- **Evidence Collection:**
  ```bash
  db2 "SELECT INDNAME, COLNAMES FROM SYSCAT.INDEXES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"
  db2 "SELECT * FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))"
  ```
- **Diagnostic Signature:** Parent `DELETE` triggers a `TBSCAN` on child table `app.orders` to verify no orphan FK rows exist, acquiring share/next-key locks across millions of child rows!
- **Root Cause:** Foreign key column `app.orders(cust_id)` has **no index**!
- **Safe Correction:**
  1. Always create an index on every Foreign Key child column (`CREATE INDEX app.ix_ord_fk_cust ON app.orders(cust_id)`).
  2. Run `RUNSTATS` on `app.orders`.
- **Recheck:** `DELETE` on `app.customers` probes `ix_ord_fk_cust` in milliseconds without scanning `app.orders`.
- **Unsafe Fix to Avoid:** Never drop Foreign Key constraints to avoid parent-delete locking when a simple child FK index solves it cleanly!

### Issue 2: `LOCKTIMEOUT = -1` Causes Application Thread Pool Exhaustion
- **Symptom:** Application servers run out of HTTP worker threads (`504 Gateway Timeout`), yet zero `SQL0911N` errors appear in logs!
- **Evidence Collection:**
  ```bash
  db2 "GET DB CFG FOR LABDB" | grep -i LOCKTIMEOUT
  db2 "SELECT COUNT(*) AS WAITING_SESSIONS FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))"
  ```
- **Diagnostic Signature:** `LOCKTIMEOUT = -1` (infinite wait!), and 120 sessions are queued behind 1 idle blocker.
- **Root Cause:** Infinite lock timeout prevents blocked transactions from failing fast and releasing app worker threads.
- **Safe Correction:**
  ```bash
  db2 "UPDATE DB CFG FOR LABDB USING LOCKTIMEOUT 30 IMMEDIATE"
  ```
- **Recheck:** Confirm `LOCKTIMEOUT = 30` in `GET DB CFG SHOW DETAIL`.
- **Unsafe Fix to Avoid:** Never set `LOCKTIMEOUT = 1` second in high-load environments (causes false-positive aborts during normal 2-second checkpoints/utilities).

---

## 8. Practice

### Guided Lab: Reproduce a 2-Session Lock Wait, Trace Root Holder, and Resolve

#### Lab Objectives:
1. Configure `LOCKTIMEOUT 30` and verify `CUR_COMMIT ON`.
2. Induce a controlled 2-session `UPDATE` lock wait on the same row.
3. Identify `HOLDER`, `WAITER`, and `WAIT_SEC` via `MON_GET_LOCKWAITS` and resolve cleanly via `COMMIT`.

#### Step-by-Step Procedure:
```bash
# Setup test table
db2 "CONNECT TO LABDB"
db2 "CREATE TABLE app.lock_lab (id INT NOT NULL PRIMARY KEY, val INT)"
db2 "INSERT INTO app.lock_lab VALUES (1, 100)"
db2 "COMMIT"

# Terminal 1 (Root Holder): Update row 1 WITHOUT committing
db2 +c "UPDATE app.lock_lab SET val = 200 WHERE id = 1"

# Terminal 2 (Waiter): Update same row 1 (will block up to LOCKTIMEOUT=30s!)
db2 +c "UPDATE app.lock_lab SET val = 300 WHERE id = 1"

# Terminal 3 (DBA Monitor - run within 30s while Terminal 2 is waiting):
db2 "CONNECT TO LABDB"
db2 "SELECT HLD_APPLICATION_HANDLE, REQ_APPLICATION_HANDLE, LOCK_OBJECT_TYPE, LOCK_MODE, LOCK_MODE_REQUESTED FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))"

# Resolve cleanly in Terminal 1:
# db2 +c "COMMIT"
# Cleanup:
# db2 "DROP TABLE app.lock_lab"
```

**Expected Result:** Terminal 3 catches the exact `HLD_APPLICATION_HANDLE`, `REQ_APPLICATION_HANDLE`, `ROW`, `X`, and requested `X`/`U` mode; committing Terminal 1 immediately unblocks Terminal 2.

#### Safe Failure Drill:
- Keep Terminal 1 uncommitted past `LOCKTIMEOUT` (or set a short session timeout in Terminal 2 with `db2 "SET CURRENT LOCK TIMEOUT 5"` before running the `UPDATE`) to observe Terminal 2 fail cleanly with `SQL0911N` reason code `68` instead of hanging indefinitely—then verify `LOCK_TIMEOUTS` incremented in `MON_GET_DATABASE(-2)`.

#### Cleanup / Reset:
- Commit or roll back Terminal 1 (`db2 +c "COMMIT"`), reset any session lock timeout (`db2 "SET CURRENT LOCK TIMEOUT NULL"`), drop the lab table (`db2 "DROP TABLE app.lock_lab"`), and run `db2 "CONNECT RESET"` in all terminals.

#### Explanation:
- Tracing `HLD_APPLICATION_HANDLE` in `MON_GET_LOCKWAITS` pinpoints the single Root Holder at the head of a blocking chain, while bounded `LOCKTIMEOUT` prevents indefinite connection-pool stalls.

---

## 9. Check Understanding

1. **Why is finding the *Root Holder* (`HLD_APPLICATION_HANDLE` not in `REQ_APPLICATION_HANDLE`) essential when 30 sessions are blocked in `MON_GET_LOCKWAITS`?**  
   *Answer:* Blocking cascades like a traffic jam: Session A blocks B, B blocks C..Z. Forcing C..Z accomplishes nothing—they remain stuck or retry into the same jam. Finding and resolving Session A (the single Root Holder) clears all 29 waiters simultaneously.

2. **How does a missing index on a child table's Foreign Key column cause severe locking during a parent table `DELETE`?**  
   *Answer:* When deleting a parent row, Db2 must verify no child rows reference that parent key. Without an index on the child's FK column, Db2 executes a full `TBSCAN` on the child table, acquiring locks across thousands/millions of unrelated child rows and blocking concurrent transactions.

3. **Why is `LOCKTIMEOUT = -1` dangerous in production OLTP systems?**  
   *Answer:* With `-1`, a blocked transaction waits indefinitely, tying up application server connection pools and HTTP worker threads until the entire application tier freezes (`504 Gateway Timeout`). A bounded `LOCKTIMEOUT` (e.g. `30` seconds) fails fast with `SQL0911N rc=68` so applications can recover or retry cleanly.

---

## 10. Look It Up Later

### Locking & Concurrency Quick Reference:
- [ ] Safe defaults: `UPDATE DB CFG FOR <DB> USING LOCKTIMEOUT 30 LOCKLIST AUTOMATIC MAXLOCKS AUTOMATIC CUR_COMMIT ON IMMEDIATE`.
- [ ] Check live lock waits: `SELECT * FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))`.
- [ ] Latch-free lock dump: `db2pd -db <DB> -wlocks`.
- [ ] Check escalations/deadlocks: `SELECT DEADLOCKS, LOCK_TIMEOUTS, LOCK_ESCALS FROM TABLE(MON_GET_DATABASE(-2))`.
- [ ] Force ONLY Root Blocker: `db2 "FORCE APPLICATION (<root_handle>)"`.

### Related Lessons:
- [C-01: SQL, Transactions, Isolation, and Error Handling](../03-sql-catalogs-storage-utilities/C-01-sql-transactions-isolation-sqlcode-sqlstate.md)
- [E-04: Connections, Applications, Agents, and Long-Running Work](../05-monitoring-diagnostics/E-04-connections-applications-uow-long-running.md)
- [E-05: Event-Monitor Families (LOCKING UE Tables)](../05-monitoring-diagnostics/E-05-event-monitors-targets-lifecycle-ue.md)

### Authoritative References:
- [IBM Documentation: MON_GET_LOCKWAITS administrative view / table function](https://www.ibm.com/docs/en/db2/12.1?topic=views-lockwaits)
- [IBM Documentation: locktimeout configuration parameter](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-locktimeout)
