# E-04: Connections, Applications, Agents, Transactions, and Long-Running Work

```
Lesson ID: E-04
Domain: 05-monitoring-diagnostics
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical LIST APPLICATIONS, FORCE APPLICATION, QUIESCE, and MON_GET_UNIT_OF_WORK behavior.
  - DPF / pureScale: FORCE APPLICATION (handle) applies cluster-wide; MON_GET_UNIT_OF_WORK(NULL, -2) aggregates across all members/partitions.
Required Authority: SYSMON (read-only inspection); SYSADM, SYSCTRL, or SYSMAINT (FORCE APPLICATION, QUIESCE).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Identify active client connections, isolate long-running or uncommitted transactions holding locks or transaction log space (`UOW_LOG_SPACE_USED`), safely terminate offending sessions with `FORCE APPLICATION (<handle>)`, and monitor rollback completion without panicking.

**When to use:** Resolving `SQL0964C` (transaction log full held by oldest UOW), clearing blocking lock holders, draining connections for maintenance (`QUIESCE`), or auditing idle application pools.

**Safest first step:** Always inspect **who** owns the session, **what SQL** it ran, and **how much log space** it modified (`UOW_LOG_SPACE_USED` in `MON_GET_UNIT_OF_WORK`) before issuing `FORCE APPLICATION`—forcing a 20 GB uncommitted `DELETE` triggers a long rollback!

---

## 2. Learn the Concept

### Unit of Work (UOW) Lifecycle & Force-Application Mechanics

A connection (`AppHandle`) stays open across many Units of Work. Inside a UOW, Db2 tracks start time (`UOW_START_TIME`), transaction state (`EXECUTING`, `IDLE`, `ROLLBACK`), locks held, and active log bytes pinned (`UOW_LOG_SPACE_USED`).

```mermaid
stateDiagram-v2
    [*] --> Connect: Client Connects (AppHandle Assigned)
    Connect --> Idle: Waiting for SQL
    Idle --> Executing: First DML/SQL Starts UOW (UOW_START_TIME set)
    Executing --> IdleInUOW: App forgets COMMIT! (Holds Locks & Log Space!)
    Executing --> Commit: Explicit COMMIT (Locks & Log Space Released)
    IdleInUOW --> Commit: Explicit COMMIT
    Executing --> Rollback: ROLLBACK or FORCE APPLICATION
    IdleInUOW --> Rollback: FORCE APPLICATION (handle)
    Rollback --> Idle: Undo Log Records Replayed cleanly
    Commit --> Idle
    Idle --> [*]: CONNECT RESET / Disconnect
```

### Critical Operational Concepts:
1. **Why "Idle in Transaction" Is Dangerous:** An application that runs `UPDATE ...` and goes `UOW Waiting` (idle without committing) pins **two critical resources**: exclusive row/table locks (blocking others) and the **oldest active transaction log file** (preventing circular log reuse or archive log truncation, eventually causing `SQL0964C`!).
2. **`FORCE APPLICATION` Is Asynchronous:** Running `db2 "FORCE APPLICATION (412)"` returns `DB20000I` immediately—it only *signals* the agent to abort. If `AppHandle 412` modified 5 million rows uncommitted, the session enters **`Rollback`** state and must undo every single change before releasing its locks and log space!
3. **`QUIESCE DATABASE` vs `FORCE APPLICATION ALL`:** `FORCE APPLICATION ALL` severs current connections, but aggressive connection pools immediately reconnect 100ms later. `QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS` blocks new non-admin logins while forcing existing ones.

---

## 3. Choose an Approach

| Operational Need | Recommended Command | Alternative | Critical Caution |
|---|---|---|---|
| **Find oldest log/lock blocker** | `MON_GET_UNIT_OF_WORK(NULL, -2)` | `db2 list applications show detail` | `MON_GET_UNIT_OF_WORK` sorts directly by `UOW_LOG_SPACE_USED` and `UOW_START_TIME` |
| **Terminate single rogue session** | `FORCE APPLICATION (<handle>)` | `FORCE APPLICATION ALL` | Never use `ALL` when only one `AppHandle` is blocking |
| **Drain DB for offline maintenance** | `QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS` | `FORCE APPLICATION ALL` | Prevents connection pools from reconnecting mid-maintenance |
| **Stop a runaway long rollback** | **Wait & monitor `db2pd -transactions`** | `db2stop force` / `kill -9` | Killing the engine forces crash recovery, which still has to roll back the exact same UOW! |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Detect & Rank Offending UOWs ]
   - Query MON_GET_UNIT_OF_WORK ordered by UOW_LOG_SPACE_USED DESC or UOW_START_TIME ASC.
   - Join MON_GET_CONNECTION for CLIENT_HOSTNAME, CLIENT_APPLNAME, SESSION_AUTH_ID.
         │
         ▼
[ Phase 2: Impact Assessment & Owner Contact ]
   - Check UOW_LOG_SPACE_USED: small (<10 MB) rolls back in seconds; huge (>1 GB) takes minutes.
   - Check LAST_EXECUTABLE_ID / MON_GET_ACTIVITY for SQL text.
         │
         ▼
[ Phase 3: Scoped Force Intervention ]
   - Notify app owner (or follow P1 pre-approved runbook).
   - Execute: db2 "FORCE APPLICATION (<AppHandle>)".
         │
         ▼
[ Phase 4: Monitor Rollback & Verify Clearance ]
   - Watch transaction state in db2pd -db LABDB -transactions.
   - Confirm handle disappears from LIST APPLICATIONS and log space frees.
```

---

## 5. Do the Work

### Branch 1: Identify Oldest / Log-Heavy UOW and Safely Force Application
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM`, `SYSCTRL`, or `SYSMAINT` (for `FORCE`)

#### Step 1: Precheck Active Applications and UOW Footprint
```bash
# 1. Quick CLI overview of connected applications
db2 "LIST APPLICATIONS FOR DB LABDB SHOW DETAIL"

# 2. Rank open UOWs by log space held and age
db2 "SELECT U.APPLICATION_HANDLE, C.SESSION_AUTH_ID, C.CLIENT_HOSTNAME, \
            C.CLIENT_APPLNAME, U.UOW_START_TIME, \
            U.UOW_LOG_SPACE_USED / 1048576.0 AS LOG_MB, U.NUM_LOCKS_HELD \
     FROM TABLE(MON_GET_UNIT_OF_WORK(NULL, -2)) AS U \
     JOIN TABLE(MON_GET_CONNECTION(NULL, -2)) AS C \
       ON U.APPLICATION_HANDLE = C.APPLICATION_HANDLE \
     WHERE U.UOW_START_TIME IS NOT NULL \
     ORDER BY U.UOW_LOG_SPACE_USED DESC, U.UOW_START_TIME ASC \
     FETCH FIRST 10 ROWS ONLY"
```

#### Step 2: Scoped Execution — Force Single Offending Handle
```bash
# Inspect SQL executed in that UOW first if needed, then force specific handle (e.g. 412)
db2 "FORCE APPLICATION (412)"
```

#### Step 3: Expected Result
- `DB20000I The FORCE APPLICATION command completed successfully.` (Asynchronous signal sent).

#### Step 4: Postcheck Verification — Monitor Rollback Progress
```bash
# Monitor rollback state via latch-free db2pd (watch LogSpace / State columns)
db2pd -db LABDB -transactions -repeat 3 5

# Verify handle is gone
db2 "LIST APPLICATIONS FOR DB LABDB" | grep " 412 " || echo "Handle 412 cleared"
```

#### Step 5: Rollback / Escalation Boundary & Maintenance Drain (`QUIESCE`)
- **Long Rollback Safety:** If a forced handle enters `ROLLBK` state and stays visible for minutes, **do not** run `db2stop force` or `kill -9` (that triggers full-database crash recovery for the exact same undo work); monitor `db2pd -db LABDB -transactions -repeat 5 5` until rollback finishes.
- **Connection Pool Reconnects:** If you must drain all apps safely for maintenance and block reconnects:
```bash
db2 "CONNECT TO LABDB"
db2 "QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS"
# ... perform maintenance ...
db2 "UNQUIESCE DATABASE"
db2 "CONNECT RESET"
```
If an external XA/2-Phase Commit transaction manager (WebSphere/MQ) crashes mid-commit and leaves a transaction **Indoubt** (holding locks & active logs with zero visible client socket!):
```bash
# Inspect indoubt transactions (interactive resolution via COMMIT / ROLLBACK / FORGET):
db2 "LIST INDOUBT TRANSACTIONS"
# Wait for XA TM recovery first; ONLY force manually if TM lost forever:
# db2 "LIST INDOUBT TRANSACTIONS WITH PROMPTING"
```

---

## 6. Worked Example

### Realistic Scenario: Resolving an Uncommitted Batch Holding `APPLID_HOLDING_OLDEST_XACT`
Transaction log usage reaches 92%. We locate the culprit and force it safely.

```bash
[db2inst1@db2node01 ~]$ db2 "SELECT TOTAL_LOG_USED/1048576 AS USED_MB, TOTAL_LOG_AVAILABLE/1048576 AS FREE_MB, APPLID_HOLDING_OLDEST_XACT FROM TABLE(MON_GET_TRANSACTION_LOG(-2))"

USED_MB              FREE_MB              APPLID_HOLDING_OLDEST_XACT
-------------------- -------------------- --------------------------
                3840                  320                        618

[db2inst1@db2node01 ~]$ db2 "SELECT U.APPLICATION_HANDLE, C.CLIENT_APPLNAME, C.APPLICATION_STATE, U.UOW_START_TIME, U.UOW_LOG_SPACE_USED/1048576 AS UOW_LOG_MB FROM TABLE(MON_GET_UNIT_OF_WORK(618, -2)) U JOIN TABLE(MON_GET_CONNECTION(618, -2)) C ON U.APPLICATION_HANDLE = C.APPLICATION_HANDLE"

APPLICATION_HANDLE   CLIENT_APPLNAME  APPLICATION_STATE  UOW_START_TIME             UOW_LOG_MB
-------------------- ---------------- ------------------ -------------------------- ----------
                 618 python_etl       UOWWAIT            2026-12-10-08.15.10.221000        142

[db2inst1@db2node01 ~]$ db2 "FORCE APPLICATION (618)"
DB20000I  The FORCE APPLICATION command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT TOTAL_LOG_USED/1048576 AS USED_MB, TOTAL_LOG_AVAILABLE/1048576 AS FREE_MB FROM TABLE(MON_GET_TRANSACTION_LOG(-2))"

USED_MB              FREE_MB
-------------------- --------------------
                 110                 4050
```

**Interpretation:**
- `MON_GET_TRANSACTION_LOG` pinpointed `APPLID_HOLDING_OLDEST_XACT = 618`.
- `python_etl` had been sitting in `UOWWAIT` (idle in transaction) since `08:15`, pinning nearly 3.8 GB of sequential active logs behind its uncommitted 142 MB transaction.
- Forcing handle `618` rolled back the 142 MB transaction in seconds and immediately released ~3.7 GB of active log space!

---

## 7. Diagnose Problems

### Issue 1: Forced Application Remains Stuck in `Rollback` State for Minutes
- **Symptom:** After running `FORCE APPLICATION (720)`, `LIST APPLICATIONS` still displays handle `720` in `Rollback` state, and the DBA is tempted to run `db2stop force`.
- **Evidence Collection:**
  ```bash
  db2pd -db LABDB -transactions -repeat 5 3
  ```
- **Diagnostic Signature:** `State` is `ROLLBK` and `LogSpace` / `FirstLSN` is steadily decreasing toward `0` every 5 seconds.
- **Root Cause:** The forced transaction had modified millions of rows without intermediate commits. Rolling back via undo log records takes time proportional to the work done.
- **Safe Correction:**
  1. Monitor `db2pd -transactions -repeat 5 5` to confirm `LogSpace` is shrinking (rollback is progressing normally).
  2. Let the rollback finish cleanly online!
- **Recheck:** Verify handle `720` exits `LIST APPLICATIONS` once rollback finishes.
- **Unsafe Fix to Avoid:** **NEVER** run `db2stop force` or `kill -9` while a huge transaction is actively rolling back! Abruptly terminating the instance takes the entire database offline and forces Crash Recovery upon restart, which still has to execute the exact same rollback *while no one else can connect*.

### Issue 2: Forced Connections Reappear Immediately Before Maintenance
- **Symptom:** Running `FORCE APPLICATION ALL` clears connections for 1 second, then `LIST APPLICATIONS` shows 40 connections again.
- **Evidence Collection:**
  ```bash
  db2 "LIST APPLICATIONS FOR DB LABDB SHOW DETAIL"
  ```
- **Diagnostic Signature:** New `AppHandle` IDs increment rapidly from web/app servers (`ConnectionPool`).
- **Root Cause:** Application connection pools (HikariCP, WebSphere, etc.) automatically replace dropped connections immediately.
- **Safe Correction:**
  1. Quiesce the database (`QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS`) or stop the application pool tier first.
  2. Perform maintenance, then run `UNQUIESCE DATABASE`.
- **Recheck:** Confirm zero non-admin applications remain in `LIST APPLICATIONS`.
- **Unsafe Fix to Avoid:** Do not loop `FORCE APPLICATION ALL` repeatedly in a `while true` shell loop while app servers keep reconnecting and retrying partial writes.

---

## 8. Practice

### Guided Lab: Locate an Idle Uncommitted Transaction and Safely Force It

#### Lab Objectives:
1. Start an uncommitted transaction in Session A (`+c`).
2. Locate Session A's `APPLICATION_HANDLE` and `UOW_LOG_SPACE_USED` from Session B.
3. Force Session A safely and verify log/lock release.

#### Step-by-Step Procedure:
```bash
# Terminal 1 (Session A - Simulated rogue uncommitted batch):
db2 "CONNECT TO LABDB"
db2 +c "CREATE TABLE app.uow_test (id INT)"
db2 +c "INSERT INTO app.uow_test VALUES (1), (2), (3)"
# Leave Terminal 1 open WITHOUT committing!

# Terminal 2 (Session B - DBA Monitoring & Intervention):
db2 "CONNECT TO LABDB"
db2 "SELECT U.APPLICATION_HANDLE, C.APPLICATION_STATE, U.UOW_LOG_SPACE_USED, U.NUM_LOCKS_HELD \
     FROM TABLE(MON_GET_UNIT_OF_WORK(NULL, -2)) U \
     JOIN TABLE(MON_GET_CONNECTION(NULL, -2)) C ON U.APPLICATION_HANDLE = C.APPLICATION_HANDLE \
     WHERE U.NUM_LOCKS_HELD > 0"

# Replace <HANDLE> with the handle observed above:
# db2 "FORCE APPLICATION (<HANDLE>)"

# Safe Failure Drill: Attempt to force a non-existent handle and verify Terminal 1's uncommitted DDL rolled back
db2 "FORCE APPLICATION (999999)"
# Expect SQL0103N/warning or no-op (handle not found) without affecting active connections.
# Once you force the real <HANDLE>, verify in Terminal 1 that SQL1224N occurred and in Terminal 2 that app.uow_test does NOT exist:
db2 "LIST APPLICATIONS FOR DB LABDB"
db2 "SELECT TABNAME FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='UOW_TEST'"

# Cleanup / Reset
db2 "CONNECT RESET"
db2 "TERMINATE"
```

**Expected Result:** Session B identifies the uncommitted handle holding locks/log space; `FORCE APPLICATION (<HANDLE>)` rolls back the uncommitted `app.uow_test` DDL/DML and frees locks cleanly.

**Explanation:** Because Db2 DDL (`CREATE TABLE`) is transactional and Session A omitted `COMMIT` (`db2 +c`), forcing Session A rolls back both the `INSERT` and `CREATE TABLE` via undo log records and immediately releases the pinned `FirstLSN` log space.

---

## 9. Check Understanding

1. **Why can a single tiny uncommitted transaction (`10 KB` modified) cause `SQL0964C` (4 GB transaction log full)?**  
   *Answer:* Db2 transaction logs are strictly sequential. Even if a session only wrote 10 KB at `08:00`, Db2 cannot reuse or free any log file from `08:00` onward (`FirstLSN` of the oldest active transaction). Hundreds of subsequent committed transactions pile up behind it until `LOGPRIMARY + LOGSECOND` files are 100% exhausted.

2. **Why is running `db2stop force` during a long `FORCE APPLICATION` rollback almost always counterproductive?**  
   *Answer:* `FORCE APPLICATION` rolls back only that single session while keeping the database online for all other users. Running `db2stop force` crashes the entire instance, kicks off all healthy users, and forces Crash Recovery on startup—which still has to execute the exact same undo rollback before anyone can reconnect!

3. **How do you prevent connection pools from immediately reconnecting after `FORCE APPLICATION ALL`?**  
   *Answer:* Use `QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS` (which locks out non-administrative logins until `UNQUIESCE DATABASE` is issued) or stop the upstream application pool first.

---

## 10. Look It Up Later

### Connections & UOW Quick Reference:
- [ ] List connections: `db2 "LIST APPLICATIONS FOR DB <DB> SHOW DETAIL"`.
- [ ] Oldest / log-heavy UOWs: `SELECT * FROM TABLE(MON_GET_UNIT_OF_WORK(NULL, -2)) ORDER BY UOW_LOG_SPACE_USED DESC`.
- [ ] Find log-pinning app: `SELECT APPLID_HOLDING_OLDEST_XACT FROM TABLE(MON_GET_TRANSACTION_LOG(-2))`.
- [ ] Force single handle: `db2 "FORCE APPLICATION (<AppHandle>)"`.
- [ ] Monitor rollback: `db2pd -db <DB> -transactions -repeat 3 5`.
- [ ] Maintenance drain: `QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS` -> `UNQUIESCE DATABASE`.

### Related Lessons:
- [E-03: db2pd, Monitor Table Functions, and Snapshots](E-03-db2pd-mon-get-snapshots.md)
- [F-01: Circular/Archive Logging and Log-Full Diagnosis](../06-logging-backup-recovery/F-01-circular-archive-logging-chains-log-full.md)
- [H-05: Locks, Deadlocks, Isolation, and Concurrency](../08-performance-concurrency-maintenance/H-05-locks-deadlocks-isolation-concurrency.md)

### Authoritative References:
- [IBM Documentation: FORCE APPLICATION command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-force-application)
- [IBM Documentation: db2pd — Monitor and troubleshoot Db2 database](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2pd-monitor-troubleshoot-database)
