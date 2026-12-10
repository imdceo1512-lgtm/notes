# I-05: Federation, Wrappers, Servers, User Mappings, Nicknames, and Pushdown Diagnosis

```
Lesson ID: I-05
Domain: 09-change-upgrades-migration-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Db2-to-Db2 DRDA Federation on LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical SQL Federation DDL (`CREATE WRAPPER`, `CREATE SERVER`, `CREATE USER MAPPING`, `CREATE NICKNAME`), `FEDERATED YES` DBM CFG, and `db2exfmt` `SHIP` operator.
  - Heterogeneous Sources: Non-Db2 sources (Oracle, SQL Server, PostgreSQL via ODBC) require the IBM InfoSphere Federation Server license / ODBC drivers configured in `odbc.ini`. DRDA federation (Db2-to-Db2) is included natively!
  - DPF / pureScale: Federated queries compile on the coordinator and can push joins/filters down via `SHIP` operators.
Required Authority: SYSADM (`FEDERATED YES` in `DBM CFG`); DBADM (create wrapper, server, user mapping, nickname); EXPLAIN (`db2exfmt`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Configure **Db2 Federation** (`FEDERATED YES` -> `CREATE WRAPPER` -> `CREATE SERVER` -> `CREATE USER MAPPING` -> `CREATE NICKNAME`) to query remote databases transparently (or execute cross-network `LOAD FROM CURSOR`), and diagnose **query pushdown** in `db2exfmt` by verifying the **`SHIP`** operator covers `WHERE`/`JOIN` predicates rather than shipping whole tables across the network!

**When to use:** Cross-database joins, querying remote Db2 instances without ETL staging, zero-disk `LOAD FROM CURSOR` migrations, or troubleshooting slow federated queries (`SQL1822N` or missing pushdown).

**Safest first step:** Always inspect `db2exfmt` on any new federated query to confirm the **`SHIP`** operator contains your `WHERE` filter and `JOIN` predicates—a `SHIP` pulling an unfiltered 10M-row remote table saturates networks instantly!

---

## 2. Learn the Concept

### Federation Object Hierarchy & Pushdown Optimization

Db2 Federation creates a virtual proxy (`NICKNAME`) in your local catalog that maps to a physical table on a remote server. The Federated Optimizer decides how much SQL work to **push down (`SHIP`)** to the remote database vs. pull back and process locally.

```mermaid
flowchart LR
    Query["Local Query:\nSELECT * FROM app.nick_rem_ord\nWHERE order_dt >= '2026-12-01'"]
    
    subgraph LocalDb2["Local Federated Db2 (FEDERATED = YES)"]
        Opt["Federated Optimizer\n(Evaluates SERVER OPTIONS & Pushdown)"]
        Ship["SHIP Operator in db2exfmt\n(Sends remote SQL via DRDA/ODBC)"]
        Nick["NICKNAME: app.nick_rem_ord"]
        Map["USER MAPPING (Local User -> Remote Auth)"]
        Srv["SERVER: srv_rem (Type DB2/UDB 12.1)"]
        Wrap["WRAPPER: DRDA (libdb2drda.so)"]
    end

    RemDB[("Remote Db2 Server\n(192.0.2.20:50000 / REMDB)")]

    Query --> Opt --> Ship --> Nick --> Map --> Srv --> Wrap
    Wrap <-->|"Pushed SQL (WHERE order_dt >= ...)\nReturns ONLY matching rows!"| RemDB
```

### Critical Architectural Concepts:
1. **Four-Object Setup Chain:**
   - **Enable `FEDERATED YES`** in `DBM CFG` (requires `db2stop`/`db2start`!).
   - **`CREATE WRAPPER DRDA`:** Loads the protocol driver (`libdb2drda.so` on Linux).
   - **`CREATE SERVER <name> TYPE DB2/UDB VERSION '12.1' WRAPPER DRDA OPTIONS (...)`:** Defines the remote target (`NODE` or `HOST`/`PORT`/`DBNAME`), plus optimizer tuning options (`COLLATING_SEQUENCE 'Y'`, `DB2_MAXIMAL_PUSHDOWN 'Y'`, `PUSHDOWN 'Y'`).
   - **`CREATE USER MAPPING FOR <local_user> SERVER <name> OPTIONS (REMOTE_AUTHID '...', REMOTE_PASSWORD '...')`:** Maps local identity to remote credentials (never commit passwords into Git; apply via secure vault/CLI!).
   - **`CREATE NICKNAME app.rem_orders FOR srv_rem.app.orders`:** Creates the local virtual table proxy.
2. **Pushdown & the `SHIP` Operator:**
   - Look at `db2exfmt` for every federated query. Below `RETURN`, you want **`SHIP`** directly feeding `RETURN` (meaning the remote database ran the filter, join, or aggregation!).
   - If you see `FILTER` or `HSJOIN` **above** `SHIP` in `db2exfmt`, Db2 pulled all unfiltered rows across the network and filtered locally! Common cause: local UDFs, mismatched collating sequences, or `PUSHDOWN 'N'`.

---

## 3. Choose an Approach

| Integration Need | Recommended Mechanism | Why | Avoid When |
|---|---|---|---|
| **Live cross-DB lookup / ad-hoc join** | **Db2 Federation (`DRDA` + `NICKNAME`)** | Real-time data, zero ETL copies, pushdown optimization | Joining 50M-row local + 50M-row remote tables every second (high network latency!) |
| **One-time fast table copy across DBs** | **`DECLARE C1 CURSOR FOR SELECT ...` + `LOAD FROM C1 OF CURSOR`** | Zero intermediate `.ixf` staging disk required | Long-running cross-WAN transfers without network resiliency |
| **Disconnected analytical copies** | **Q Replication (`G-05`) / `db2move`** | Local disk speed, isolates OLTP source | Tiny infrequent lookups |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Enable Federated Engine ]
   - db2 "UPDATE DBM CFG USING FEDERATED YES" -> db2stop -> db2start.
   - Catalog remote node (if using NODE option) or pass HOST/PORT/DBNAME directly.
         │
         ▼
[ Phase 2: Create Wrapper, Server, User Mapping & Nickname ]
   - CREATE WRAPPER DRDA -> CREATE SERVER -> CREATE USER MAPPING -> CREATE NICKNAME.
         │
         ▼
[ Phase 3: Validate Connectivity & Verify SHIP Pushdown ]
   - Run SELECT COUNT(*) or SET PASSTHRU <srv>.
   - Run db2exfmt and inspect RMTQTXT (Remote Query Text) inside the SHIP operator!
         │
         ▼
[ Phase 4: Tune Server Options / Retire Cleanly ]
   - Adjust SERVER OPTIONS (COLLATING_SEQUENCE, DB2_MAXIMAL_PUSHDOWN) if filters didn't push.
   - Cleanup in reverse order: DROP NICKNAME -> USER MAPPING -> SERVER -> WRAPPER.
```

---

## 5. Do the Work

### Branch 1: Configure DRDA Federation and Verify `SHIP` Pushdown in `db2exfmt`
*Target:* Db2 CLP (`LABDB` connecting to remote `REMDB`)  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` (`DBM CFG`); `DBADM` (Federation DDL)

#### Step 1: Precheck & Enable `FEDERATED YES`
```bash
# Check if FEDERATED is already YES
db2 "GET DBM CFG SHOW DETAIL" | grep -i FEDERATED

# If NO: Enable and restart instance (deferred!)
db2 "UPDATE DBM CFG USING FEDERATED YES"
db2stop
db2start
```

#### Step 2: Scoped Execution — Create DRDA Wrapper, Server, User Mapping, and Nickname
```bash
db2 "CONNECT TO LABDB"

# 1. Create DRDA Wrapper
db2 "CREATE WRAPPER DRDA"

# 2. Create Server pointing to remote Db2 node (cataloged node 'N_REM' or HOST/PORT)
db2 "CREATE SERVER srv_rem TYPE DB2/UDB VERSION '12.1' WRAPPER DRDA \
     OPTIONS (DBNAME 'REMDB', HOST '192.0.2.20', PORT '50000', \
              PUSHDOWN 'Y', COLLATING_SEQUENCE 'Y', DB2_MAXIMAL_PUSHDOWN 'Y')"

# 3. Create User Mapping (Source FED_REMOTE_PWD securely from vault/prompt; never hardcode secrets!)
db2 "CREATE USER MAPPING FOR db2inst1 SERVER srv_rem \
     OPTIONS (REMOTE_AUTHID 'fed_ro', REMOTE_PASSWORD '${FED_REMOTE_PWD}')"

# 4. Create Nickname for remote table APP.ORDERS
db2 "CREATE NICKNAME app.rem_orders FOR srv_rem.app.orders"
```

#### Step 3: Expected Result
- `CREATE WRAPPER`, `CREATE SERVER`, `CREATE USER MAPPING`, and `CREATE NICKNAME` all return `DB20000I`.
- `SELECT COUNT(*) FROM app.rem_orders` returns remote row count cleanly.

#### Step 4: Postcheck Verification — Inspect `SHIP` Pushdown via `db2exfmt`
```bash
# Explain a filtered query against the nickname
db2 "CALL SYSPROC.SYSINSTALLOBJECTS('EXPLAIN', 'C', NULL, CURRENT SCHEMA)"
db2 "SET CURRENT EXPLAIN MODE = EXPLAIN"
db2 "SELECT order_id, total_amt FROM app.rem_orders WHERE cust_id = 1001"
db2 "SET CURRENT EXPLAIN MODE = NO"
db2 "CONNECT RESET"

# Format and inspect the SHIP operator & Remote SQL Statement (RMTQTXT)
db2exfmt -d LABDB -1 -o /tmp/fed_plan.txt
grep -A 25 -E "SHIP|Remote Statement" /tmp/fed_plan.txt
```

#### Step 5: Rollback / Escalation & Reverse-Order Cleanup Boundary
```bash
db2 "DROP NICKNAME app.rem_orders"
db2 "DROP USER MAPPING FOR db2inst1 SERVER srv_rem"
db2 "DROP SERVER srv_rem"
db2 "DROP WRAPPER DRDA"
```
- **Escalation Boundary:** If `db2exfmt` shows `FILTER` or `HSJOIN` *above* `SHIP` (pulling millions of unfiltered rows over the network), disable/hold the federated query path immediately rather than saturating WAN bandwidth, and escalate to tune `SERVER OPTIONS`, rewrite predicates without local UDFs, or switch to `LOAD FROM CURSOR` / Q Replication (`G-05`).

---

## 6. Worked Example

### Realistic Scenario: Reading `db2exfmt` `SHIP` Output to Confirm Pushdown
We examine `/tmp/fed_plan.txt` after explaining a query against `app.rem_orders`:

```text
Access Plan:
-----------
                Rows
               RETURN
               (   1)
                 |
                12.5
                SHIP
               (   2)
               142.3
                 |
            NICKNAME: APP
              REM_ORDERS

Operator #2 (SHIP) Details:
  RMTQTXT : Remote Statement:
    SELECT A0."ORDER_ID", A0."TOTAL_AMT" FROM "APP"."ORDERS" A0
    WHERE (A0."CUST_ID" = 1001)
```

**Interpretation:**
- `SHIP` sits directly under `RETURN` with **zero `FILTER` above it**.
- `RMTQTXT` proves the remote `WHERE (A0."CUST_ID" = 1001)` predicate was pushed down completely to `REMDB`—only 12.5 matching rows cross the network!

---

## 7. Diagnose Problems

### Issue 1: `SQL1822N` Remote Data Source Error on Nickname Query
- **Symptom:** Querying `app.rem_orders` fails with `SQL1822N Unexpected error code "-30082" received from data source "SRV_REM". Associated text and tokens: "Security processing failed". SQLSTATE=560BD`.
- **Evidence Collection:**
  ```bash
  db2 "SELECT SERVERNAME, OPTION, SETTING FROM SYSCAT.SERVEROPTIONS WHERE SERVERNAME='SRV_REM'"
  db2 "SELECT AUTHID, SERVERNAME, OPTION FROM SYSCAT.USEROPTIONS WHERE SERVERNAME='SRV_REM'"
  ```
- **Diagnostic Signature:** `SQL1822N` wraps the remote server's exact `SQLCODE` (here `-30082` auth failure, or `-30081` network timeout, or `-204` remote table missing!).
- **Root Cause:** Remote `REMOTE_PASSWORD` expired/changed, local user lacks a `USER MAPPING`, or firewall blocks port `50000` from the federated Db2 server to `192.0.2.20`.
- **Safe Correction:**
  1. Decode the inner error token inside `SQL1822N` (e.g., `-30082` -> fix `ALTER USER MAPPING` password; `-30081` -> test `nc -zv` from the local Db2 server to `192.0.2.20:50000`).
- **Recheck:** Re-run `SELECT COUNT(*) FROM app.rem_orders`.
- **Unsafe Fix to Avoid:** Never share one superuser `DATAACCESS` remote mapping for `PUBLIC` (`CREATE USER MAPPING FOR PUBLIC`)—map individual least-privilege service accounts or roles!

### Issue 2: Federated Query Pulls Millions of Rows Over Network (`FILTER` Above `SHIP`)
- **Symptom:** Query `SELECT * FROM app.rem_orders WHERE UCASE(status) = 'P'` takes 4 minutes instead of 20 ms!
- **Evidence Collection:**
  ```bash
  db2exfmt -d LABDB -1 -o /tmp/fed_slow.txt
  grep -A 25 "SHIP" /tmp/fed_slow.txt
  ```
- **Diagnostic Signature:** `db2exfmt` shows **`FILTER`** above **`SHIP`**, and `RMTQTXT` is `SELECT ... FROM "APP"."ORDERS" A0` with **no `WHERE` clause**!
- **Root Cause:** Either a local custom UDF prevented pushdown, `COLLATING_SEQUENCE` didn't match (`'N'`), or `SERVER` lacked `DB2_MAXIMAL_PUSHDOWN 'Y'` / `FUNCTION MAPPING`.
- **Safe Correction:**
  1. Verify `SERVEROPTIONS`: `ALTER SERVER srv_rem OPTIONS (ADD COLLATING_SEQUENCE 'Y', ADD DB2_MAXIMAL_PUSHDOWN 'Y')` (if remote codepage/collation genuinely matches!).
  2. Avoid local-only UDFs inside `WHERE` predicates on nicknames, or pass native SQL via `SET PASSTHRU srv_rem`.
- **Recheck:** Re-explain and confirm `WHERE` appears inside `RMTQTXT` under `SHIP`.
- **Unsafe Fix to Avoid:** Never set `COLLATING_SEQUENCE 'Y'` if local and remote databases actually have incompatible collations (e.g., `SYSTEM` vs `IDENTITY`)—`ORDER BY` / range results could diverge silently!

---

## 8. Practice

### Guided Lab: Verify Federation Configuration & Author a DRDA Nickname Workflow

#### Lab Objectives:
1. Check `FEDERATED` status in `DBM CFG` and inspect `SYSCAT.WRAPPERS` / `SYSCAT.SERVERS`.
2. Practice loopback DRDA Federation setup on `LABDB` (connecting `LABDB` to itself via loopback `127.0.0.1` for safe local testing!).
3. Explain a nickname query via `db2exfmt` and inspect `RMTQTXT`.

#### Step-by-Step Procedure:
```bash
# 1. Check FEDERATED DBM CFG parameter
db2 "GET DBM CFG SHOW DETAIL" | grep -i FEDERATED

# 2. Query existing federation catalogs
db2 "CONNECT TO LABDB"
db2 "SELECT WRAPNAME, LIBRARY FROM SYSCAT.WRAPPERS"
db2 "SELECT SERVERNAME, SERVERTYPE, SERVERVERSION FROM SYSCAT.SERVERS"
db2 "SELECT TABSCHEMA, TABNAME, SERVERNAME, REMOTE_SCHEMA, REMOTE_TABLE FROM SYSCAT.NICKNAMES"

# 3. Verify loopback DRDA wrapper creation syntax (if FEDERATED=YES)
# db2 "CREATE WRAPPER DRDA"
# db2 "DROP WRAPPER DRDA"
db2 "CONNECT RESET"
```

**Expected Result:** Federation catalog views (`SYSCAT.WRAPPERS`, `SERVERS`, `NICKNAMES`) and `FEDERATED` DBM setting are verified cleanly.

#### Safe Failure Drill:
- Check `FEDERATED` in `DBM CFG`: if `FEDERATED = NO`, any `CREATE WRAPPER` statement safely fails until `UPDATE DBM CFG USING FEDERATED YES` + `db2stop`/`db2start` is performed; likewise, Db2 enforces reverse-order dependencies (`DROP SERVER` fails while dependent `USER MAPPING` or `NICKNAME` objects still exist).

#### Cleanup / Reset:
- Read-only catalog audit lab (`db2 "CONNECT RESET"`). If you uncommented and tested `CREATE WRAPPER DRDA`, drop it cleanly (`db2 "DROP WRAPPER DRDA"`) before disconnecting; unset `FED_REMOTE_PWD` if exported (`unset FED_REMOTE_PWD`).

#### Explanation:
- Inspecting `FEDERATED` readiness and `SYSCAT` federation catalogs confirms the 4-tier dependency chain (`WRAPPER -> SERVER -> USER MAPPING -> NICKNAME`), while `db2exfmt` `SHIP` + `RMTQTXT` inspection prevents unpushed full-table network transfers.

---

## 9. Check Understanding

1. **In `db2exfmt`, how do you verify that a federated query's `WHERE` filter was actually pushed down to the remote database?**  
   *Answer:* Inspect the **`SHIP`** operator details and **`RMTQTXT` (Remote Statement)**. If the `WHERE` predicate appears inside `RMTQTXT` and there is no `FILTER` operator above `SHIP` in the local plan, the filter ran on the remote source!

2. **What must you configure and restart before any `CREATE WRAPPER` or `CREATE SERVER` statement will succeed?**  
   *Answer:* You must set `FEDERATED YES` in the instance `DBM CFG` (`UPDATE DBM CFG USING FEDERATED YES`) and restart the instance (`db2stop` / `db2start`).

3. **When `SQL1822N` occurs on a nickname query, how do you identify the true root cause?**  
   *Answer:* `SQL1822N` is a generic wrapper error carrying the remote source's exact error code inside its message tokens (e.g. `-30082` authentication failed, `-30081` network failure, `-204` remote table dropped). Fix the inner remote cause on the target server or `USER MAPPING`!

---

## 10. Look It Up Later

### Federation Quick Reference:
- [ ] Enable Federation: `UPDATE DBM CFG USING FEDERATED YES` -> `db2stop && db2start`.
- [ ] Create Wrapper: `CREATE WRAPPER DRDA`.
- [ ] Create Server: `CREATE SERVER <srv> TYPE DB2/UDB VERSION '12.1' WRAPPER DRDA OPTIONS (DBNAME '<DB>', HOST '<IP>', PORT '50000', PUSHDOWN 'Y', DB2_MAXIMAL_PUSHDOWN 'Y')`.
- [ ] Create User Mapping: `CREATE USER MAPPING FOR <local> SERVER <srv> OPTIONS (REMOTE_AUTHID '<u_rem>', REMOTE_PASSWORD '<pw>')`.
- [ ] Create Nickname: `CREATE NICKNAME <loc_tab> FOR <srv>.<rem_schema>.<rem_tab>`.
- [ ] Verify pushdown: `db2exfmt -d <DB> -1` -> check `SHIP` & `RMTQTXT`.

### Related Lessons:
- [H-02: Compilation, Access Plans, EXPLAIN, and `db2exfmt`](../08-performance-concurrency-maintenance/H-02-compilation-access-plans-explain-db2exfmt.md)
- [I-04: Cross-Platform Migration and Logical Data Movement](I-04-cross-platform-migration-endianness-reconciliation.md)

### Authoritative References:
- [IBM Documentation: Federated systems](https://www.ibm.com/docs/en/db2/12.1?topic=systems-federated)
- [IBM Documentation: db2exfmt — Explain table format command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2exfmt-explain-table-format-command)
