# E-05: Event-Monitor Families, Targets, Lifecycle, Storage, and Interpretation

```
Lesson ID: E-05
Domain: 05-monitoring-diagnostics
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical CREATE EVENT MONITOR syntax, UE tables, and EVMON_FORMAT_UE_TO_TABLES / db2evmonfmt tools.
  - DPF / pureScale: Global event monitors collect across all partitions/members (`GLOBAL` vs `LOCAL` scope); UE tables scale cleanly across members.
Required Authority: DBADM or SQLADM (to create/activate/drop event monitors); INSERT/SELECT on target event tables.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Capture historical, asynchronous diagnostic events—especially **deadlocks, lock timeouts, historical UOWs, evicted package-cache SQL, and schema change history**—using Db2 **Event Monitor families** (`LOCKING`, `UNIT OF WORK`, `ACTIVITIES`, `PACKAGE CACHE`, `STATISTICS`, `CHANGE HISTORY`), formatting Unformatted Event (UE) tables via `EVMON_FORMAT_UE_TO_TABLES` without filling production tablespaces.

**When to use:** Diagnosing intermittent deadlocks (`SQL0911N rc=2`) or lock timeouts (`rc=68`) that happened overnight (after `MON_GET_LOCKWAITS` is empty), capturing expensive dynamic SQL evicted from package cache, or auditing historical configuration/DDL changes.

**Safest first step:** Always assign event monitors to a **dedicated tablespace with `MAXSIZE`** (so diagnostic logs never fill `USERSPACE1`), enable `MON_LOCKWAIT`/`MON_DEADLOCK` DB CFG flags, and remember to `FLUSH EVENT MONITOR` before querying results.

---

## 2. Learn the Concept

### Event Monitor Architecture: Families, Targets & UE Formatting

Point-in-time functions (`MON_GET_*` and `db2pd`) only show **what is happening right now**. When a deadlock happens at `03:00 AM`, the victim rolls back immediately and disappears from `MON_GET_LOCKWAITS`. **Event Monitors** capture those fleeting events persistently.

```mermaid
flowchart LR
    Engine["Db2 Engine Event\n(Deadlock / Lock Timeout / Evicted SQL)"]
    DBCFG["DB CFG Triggers\n(MON_DEADLOCK, MON_LOCKWAIT)"]
    EvMon["Event Monitor\n(LOCKING / UOW / PKG CACHE / CHANGE HISTORY)"]
    
    subgraph Targets["Target Storage Types"]
        T_UE["UNFORMATTED EVENT (UE) Table\n(Fastest binary row write)"]
        T_TAB["Relational TABLE\n(Direct SQL query, higher insert cost)"]
        T_FILE["FILE / PIPE\n(Legacy / streaming)"]
    end

    Format["Format UE -> Relational Tables\nCALL EVMON_FORMAT_UE_TO_TABLES(...)"]
    Analyze["SQL Query Analysis\n(LOCK_PARTICIPANTS, LOCK_EVENT)"]

    DBCFG --> Engine
    Engine --> EvMon
    EvMon --> T_UE
    EvMon --> T_TAB
    EvMon --> T_FILE
    T_UE --> Format --> Analyze
```

### Key Architectural Concepts:
1. **Event Monitor Families:**
   - **`LOCKING`:** Captures deadlocks, lock timeouts, and lock waits (replaces legacy `DEADLOCKS` monitor). Triggered by `DB CFG` settings `MON_DEADLOCK`, `MON_LOCKTIMEOUT`, and `MON_LOCKWAIT`.
   - **`UNIT OF WORK`:** Records completed UOW resource totals (CPU, elapsed, rows read) when transactions commit/rollback.
   - **`ACTIVITIES`:** Captures individual SQL statement metrics and bound parameter values (often coupled with WLM thresholds!).
   - **`PACKAGE CACHE`:** Saves SQL metrics when statements are **evicted** from the package cache (`PCKCACHESZ`), preserving forensic SQL history.
   - **`CHANGE HISTORY`:** Tracks `UPDATE DB CFG`, DDL, utilities (`BACKUP`/`REORG`), and registry changes.
2. **Unformatted Event (UE) Tables vs. Relational Tables:**
   - Writing directly to a **UE Table** stores raw binary event blobs with minimal CPU/I/O impact on OLTP workloads. Afterward, the DBA runs `SYSPROC.EVMON_FORMAT_UE_TO_TABLES` (or `db2evmonfmt`) to parse the blobs into readable relational tables (`LOCK_EVENT`, `LOCK_PARTICIPANTS`, `LOCK_PARTICIPANT_ACTIVITIES`).
3. **Storage Safety:** Never create high-volume event monitor tables in `USERSPACE1`! Put them in a dedicated, `MAXSIZE`-capped tablespace and set up a retention purge job.

---

## 3. Choose an Approach

| Event Family | Target Type | DB CFG Prerequisite | Best Suited For | Avoid When |
|---|---|---|---|---|
| **`LOCKING`** | **UE Table** (`UNFORMATTED EVENT TABLE`) | `MON_DEADLOCK=WITH_HIST`, `MON_LOCKTIMEOUT=WITH_HIST` | Production deadlock & lock-timeout root cause analysis | Setting `MON_LOCKWAIT=WITHOUT_HIST` at `10ms` (floods disk!) |
| **`PACKAGE CACHE`** | **Relational `TABLE`** | `MON_ACT_METRICS=BASE` | Capturing evicted SQL statements (`WHERE TOTAL_CPU_TIME > ...`) | Capturing every tiny 1-ms lookup without `WHERE` threshold |
| **`CHANGE HISTORY`** | **Relational `TABLE`** | None | Auditing `DB CFG` edits, utility runs, and DDL changes | N/A (extremely low volume; safe to leave `AUTOSTART`) |
| **`ACTIVITIES`** | **Relational `TABLE`** or **UE** | `COLLECT ACTIVITY DATA` on WLM | Capturing exact SQL + bind values for threshold violators | Turning on globally for 100% of OLTP queries |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Dedicated Storage & DB CFG Prep ]
   - Create dedicated tablespace TS_EVMON (MAXSIZE 5G).
   - Enable triggers: UPDATE DB CFG FOR LABDB USING MON_DEADLOCK HIST_AND_VALUES MON_LOCKTIMEOUT HIST_AND_VALUES.
         │
         ▼
[ Phase 2: Create & Activate Event Monitor ]
   - CREATE EVENT MONITOR ev_lock FOR LOCKING WRITE TO UNFORMATTED EVENT TABLE (TABLE app.ue_lock IN ts_evmon) AUTOSTART.
   - SET EVENT MONITOR ev_lock STATE = 1.
         │
         ▼
[ Phase 3: Flush & Format UE Data ]
   - FLUSH EVENT MONITOR ev_lock BUFFER.
   - CALL SYSPROC.EVMON_FORMAT_UE_TO_TABLES('LOCKING', NULL, NULL, NULL, NULL, NULL, NULL, -1, 'SELECT * FROM app.ue_lock').
         │
         ▼
[ Phase 4: Query, Prune, Deactivate & Drop ]
   - Query LOCK_EVENT / LOCK_PARTICIPANTS.
   - Prune old rows; when investigation ends: SET EVENT MONITOR ev_lock STATE = 0 -> DROP EVENT MONITOR ev_lock.
```

---

## 5. Do the Work

### Branch 1: Deploy a `LOCKING` UE Event Monitor and Format Captured Events
*Target:* Db2 CLP on `LABDB`  
*Identity:* `db2inst1`  
*Required Authority:* `DBADM` or `SQLADM`

#### Step 1: Precheck Existing Event Monitors and Locking Config
```bash
# Inspect existing event monitors and their active states
db2 "SELECT EVMONNAME, TARGET_TYPE, EVMONSTATE FROM SYSCAT.EVENTMONITORS"

# Check DB CFG locking event collection flags
db2 "GET DB CFG FOR LABDB" | grep -iE "MON_DEADLOCK|MON_LOCKTIMEOUT|MON_LOCKWAIT"
```

#### Step 2: Scoped Execution — Configure Flags, Dedicated Tablespace & Event Monitor
```bash
# 1. Create dedicated bounded tablespace so event tables never fill USERSPACE1
db2 "CREATE LARGE TABLESPACE ts_evmon PAGESIZE 32K MANAGED BY AUTOMATIC STORAGE INITIALSIZE 100M MAXSIZE 2G"

# 2. Enable deadlock & lock timeout capture with SQL history and bind values
db2 "UPDATE DB CFG FOR LABDB USING MON_DEADLOCK HIST_AND_VALUES IMMEDIATE"
db2 "UPDATE DB CFG FOR LABDB USING MON_LOCKTIMEOUT HIST_AND_VALUES IMMEDIATE"

# 3. Create Locking Event Monitor targeting a UE table
db2 "CREATE EVENT MONITOR ev_lock FOR LOCKING \
     WRITE TO UNFORMATTED EVENT TABLE (TABLE app.ue_lock IN ts_evmon) \
     AUTOSTART"

# 4. Activate the event monitor
db2 "SET EVENT MONITOR ev_lock STATE = 1"
```

#### Step 3: Expected Result
- `SYSCAT.EVENTMONITORS` shows `EV_LOCK` with `EVMONSTATE = '1'` (active).

#### Step 4: Postcheck Verification — Flush and Format Captured Events
```bash
# Flush buffered events to UE table
db2 "FLUSH EVENT MONITOR ev_lock BUFFER"

# Format UE rows into relational LOCK_EVENT / LOCK_PARTICIPANTS tables
db2 "CALL SYSPROC.EVMON_FORMAT_UE_TO_TABLES('LOCKING', NULL, NULL, NULL, NULL, NULL, NULL, -1, 'SELECT * FROM app.ue_lock')"

# Query formatted deadlock/timeout participants
db2 "SELECT EVENT_ID, EVENT_TIMESTAMP, EVENT_TYPE, PARTICIPANT_NO, APPLICATION_HANDLE, AUTH_ID \
     FROM LOCK_PARTICIPANTS ORDER BY EVENT_TIMESTAMP DESC FETCH FIRST 10 ROWS ONLY"
```

#### Step 5: Rollback / Deactivation & Cleanup Boundary
If an event monitor generates excessive disk growth or I/O overhead, deactivate it immediately (`STATE = 0`) before dropping it or pruning target tables:
```bash
db2 "SET EVENT MONITOR ev_lock STATE = 0"
db2 "DROP EVENT MONITOR ev_lock"
```
*(Revert `MON_DEADLOCK`/`MON_LOCKTIMEOUT` if needed, and drop `ts_evmon` once forensic tables are no longer required.)*

---

## 6. Worked Example

### Realistic Scenario: Diagnosing an Overnight `SQL0911N rc=68` Lock Timeout
Every night at `02:15`, a billing job aborts with `SQL0911N rc=68`. By morning, the blocker is long gone. Our active `ev_lock` monitor captured the event.

```bash
[db2inst1@db2node01 ~]$ db2 "FLUSH EVENT MONITOR ev_lock BUFFER"
[db2inst1@db2node01 ~]$ db2 "CALL SYSPROC.EVMON_FORMAT_UE_TO_TABLES('LOCKING', NULL, NULL, NULL, NULL, NULL, NULL, -1, 'SELECT * FROM app.ue_lock')"
  Return Status = 0

[db2inst1@db2node01 ~]$ db2 "SELECT E.EVENT_ID, E.EVENT_TYPE, E.EVENT_TIMESTAMP, P.PARTICIPANT_NO, P.LOCK_STATUS, P.APPLICATION_HANDLE, P.APPL_NAME, SUBSTR(A.STMT_TEXT,1,60) AS SQL_TEXT FROM LOCK_EVENT E JOIN LOCK_PARTICIPANTS P ON E.EVENT_ID = P.EVENT_ID LEFT JOIN LOCK_PARTICIPANT_ACTIVITIES A ON P.EVENT_ID = A.EVENT_ID AND P.PARTICIPANT_NO = A.PARTICIPANT_NO ORDER BY E.EVENT_TIMESTAMP DESC, P.PARTICIPANT_NO"

EVENT_ID EVENT_TYPE   EVENT_TIMESTAMP            PARTICIPANT_NO LOCK_STATUS APPLICATION_HANDLE APPL_NAME   SQL_TEXT
-------- ------------ -------------------------- -------------- ----------- ------------------ ----------- ------------------------------------------------------------
      14 LOCKTIMEOUT  2026-12-10-02.15.44.812000              1 REQUESTER                  884 billing_job UPDATE app.invoices SET status='BILLED' WHERE inv_id=?
      14 LOCKTIMEOUT  2026-12-10-02.15.44.812000              2 OWNER                      209 rpt_export  SELECT * FROM app.invoices WHERE fiscal_yr=2026 WITH RR
```

**Interpretation:**
- `LOCK_EVENT` + `LOCK_PARTICIPANTS` + `LOCK_PARTICIPANT_ACTIVITIES` revealed the exact 02:15 AM lock conflict!
- `PARTICIPANT_NO 2` (`OWNER`, `AppHandle 209`, `rpt_export`) ran a reporting `SELECT ... WITH RR` (Repeatable Read!), holding shared locks across the table and blocking `billing_job` (`REQUESTER`, `AppHandle 884`) until `LOCKTIMEOUT` expired.

---

## 7. Diagnose Problems

### Issue 1: Event Monitor Is Active (`STATE = 1`) Yet Captures Zero Rows
- **Symptom:** After running a deadlock/timeout test, `SELECT COUNT(*) FROM app.ue_lock` returns `0`.
- **Evidence Collection:**
  ```bash
  db2 "SELECT EVMONNAME, EVMONSTATE FROM SYSCAT.EVENTMONITORS WHERE EVMONNAME='EV_LOCK'"
  db2 "GET DB CFG FOR LABDB" | grep -iE "MON_DEADLOCK|MON_LOCKTIMEOUT|MON_LOCKWAIT"
  ```
- **Diagnostic Signature:** `MON_DEADLOCK` or `MON_LOCKTIMEOUT` is set to `NONE`, OR `FLUSH EVENT MONITOR` was not run yet.
- **Root Cause:** Creating a `LOCKING` event monitor alone does not emit events unless the corresponding database configuration triggers (`MON_DEADLOCK`, `MON_LOCKTIMEOUT`) are enabled (`WITHOUT_HIST` or `HIST_AND_VALUES`). Also, Db2 buffers events in RAM until flushed or buffer fills.
- **Safe Correction:**
  1. Enable triggers:
     ```bash
     db2 "UPDATE DB CFG FOR LABDB USING MON_DEADLOCK HIST_AND_VALUES MON_LOCKTIMEOUT HIST_AND_VALUES IMMEDIATE"
     ```
  2. Run `db2 "FLUSH EVENT MONITOR ev_lock BUFFER"` before querying.
- **Recheck:** Trigger a test lock timeout and verify rows appear in `app.ue_lock`.
- **Unsafe Fix to Avoid:** Do not set `MON_LOCKWAIT = HIST_AND_VALUES` with `MON_LW_THRESH = 0`—capturing every tiny 1-millisecond lock wait generates millions of events and cripples performance.

### Issue 2: Event Monitor Table Fills `USERSPACE1` (`SQL0289N`)
- **Symptom:** Database stalls with `SQL0289N Unable to allocate new pages in table space "USERSPACE1"` because an `ACTIVITIES` or `LOCKING` monitor wrote millions of rows.
- **Evidence Collection:**
  ```bash
  db2 "SELECT TABNAME, DATA_OBJECT_P_SIZE FROM TABLE(ADMIN_GET_TAB_INFO('APP', NULL)) ORDER BY DATA_OBJECT_P_SIZE DESC"
  ```
- **Diagnostic Signature:** Event monitor target tables consume gigabytes inside `USERSPACE1`.
- **Root Cause:** Event monitor created without a dedicated bounded tablespace (`MAXSIZE`) and left running indefinitely (`AUTOSTART`) with no retention purge.
- **Safe Correction:**
  1. Immediately disable the runaway monitor:
     ```bash
     db2 "SET EVENT MONITOR ev_lock STATE = 0"
     ```
  2. Truncate/prune the event table (`TRUNCATE TABLE app.ue_lock IMMEDIATE` if data no longer needed) and recreate it inside a dedicated `MAXSIZE`-capped tablespace (`ts_evmon`).
- **Recheck:** Verify `USERSPACE1` free space and `LOWER HIGH WATER MARK` / `REDUCE MAX` if needed.
- **Unsafe Fix to Avoid:** Never drop an active event monitor without setting `STATE = 0` first, and never leave `ACTIVITIES` event monitors capturing 100% of queries on production.

---

## 8. Practice

### Guided Lab: Create, Flush, Format, and Clean Up a Locking Event Monitor

#### Lab Objectives:
1. Enable `MON_LOCKTIMEOUT` and `MON_DEADLOCK` in `DB CFG`.
2. Create an `UNFORMATTED EVENT TABLE` locking monitor.
3. Flush buffers, format with `EVMON_FORMAT_UE_TO_TABLES`, and clean up cleanly.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB
db2 "CONNECT TO LABDB"

# 2. Configure DB CFG locking triggers
db2 "UPDATE DB CFG FOR LABDB USING MON_DEADLOCK HIST_AND_VALUES IMMEDIATE"
db2 "UPDATE DB CFG FOR LABDB USING MON_LOCKTIMEOUT HIST_AND_VALUES IMMEDIATE"

# 3. Create and start locking UE event monitor
db2 "CREATE EVENT MONITOR ev_lab_lock FOR LOCKING WRITE TO UNFORMATTED EVENT TABLE (TABLE app.ue_lab_lock)"
db2 "SET EVENT MONITOR ev_lab_lock STATE = 1"

# 4. Verify active state
db2 "SELECT EVMONNAME, EVMONSTATE FROM SYSCAT.EVENTMONITORS WHERE EVMONNAME='EV_LAB_LOCK'"

# 5. Flush and format (even if 0 events, verify proc runs cleanly)
db2 "FLUSH EVENT MONITOR ev_lab_lock BUFFER"
db2 "CALL SYSPROC.EVMON_FORMAT_UE_TO_TABLES('LOCKING', NULL, NULL, NULL, NULL, NULL, NULL, -1, 'SELECT * FROM app.ue_lab_lock')"

# 6. Safe Failure Drill: Attempt to DROP an active event monitor (STATE = 1)
db2 "DROP EVENT MONITOR ev_lab_lock"
# Expect an error because the monitor is still active (STATE = 1) and must be stopped first!

# 7. Cleanup / Reset
db2 "SET EVENT MONITOR ev_lab_lock STATE = 0"
db2 "DROP EVENT MONITOR ev_lab_lock"
db2 "DROP TABLE app.ue_lab_lock"
db2 "DROP TABLE LOCK_EVENT"
db2 "DROP TABLE LOCK_PARTICIPANTS"
db2 "DROP TABLE LOCK_PARTICIPANT_ACTIVITIES"
db2 "UPDATE DB CFG FOR LABDB USING MON_DEADLOCK WITHOUT_HIST MON_LOCKTIMEOUT NONE IMMEDIATE"
db2 "CONNECT RESET"
db2 "TERMINATE"
```

**Expected Result:** Monitor activates, flushes, formats schema cleanly, refuses `DROP` while active (`STATE = 1`), and all test objects and triggers are cleaned up after `STATE = 0`.

**Explanation:** Unformatted Event (UE) tables capture binary lock/deadlock telemetry asynchronously with minimal overhead, while `EVMON_FORMAT_UE_TO_TABLES` converts them on demand into relational tables; Db2 blocks dropping a running monitor until `STATE = 0` flushes and closes it cleanly.

---

## 9. Check Understanding

1. **Why are Unformatted Event (UE) tables recommended over standard relational `TABLE` targets for production `LOCKING` event monitors?**  
   *Answer:* UE tables append a single raw binary row (`EVENT_DATA`) per event with minimal locking, parsing, or index-maintenance overhead. Parsing into multi-table relational form (`LOCK_EVENT`, `LOCK_PARTICIPANTS`, `LOCK_PARTICIPANT_ACTIVITIES`) is deferred offline via `EVMON_FORMAT_UE_TO_TABLES` only when an incident occurs.

2. **Why can a `LOCKING` event monitor remain empty (`0` rows) even when `SET EVENT MONITOR ... STATE = 1` succeeded?**  
   *Answer:* Two common causes: (a) the database configuration triggers `MON_DEADLOCK` / `MON_LOCKTIMEOUT` / `MON_LOCKWAIT` are still set to `NONE`, so the engine never emits events to the monitor; or (b) events are still sitting in the monitor's RAM buffer and need `FLUSH EVENT MONITOR <name> BUFFER`.

3. **Why should every event monitor target table reside in its own `MAXSIZE`-bounded tablespace rather than `USERSPACE1`?**  
   *Answer:* A sudden burst of lock waits or SQL activities can rapidly fill an unbounded tablespace. Isolating event monitor tables in a dedicated `MAXSIZE`-capped tablespace guarantees that monitoring can never cause `SQL0289N` outages on business application tables in `USERSPACE1`.

---

## 10. Look It Up Later

### Event Monitor Quick Reference:
- [ ] Enable DB triggers: `UPDATE DB CFG FOR <DB> USING MON_DEADLOCK HIST_AND_VALUES MON_LOCKTIMEOUT HIST_AND_VALUES IMMEDIATE`.
- [ ] Create UE monitor: `CREATE EVENT MONITOR <ev> FOR LOCKING WRITE TO UNFORMATTED EVENT TABLE (TABLE <tab> IN <ts>) AUTOSTART`.
- [ ] Start / Stop: `SET EVENT MONITOR <ev> STATE = 1` / `STATE = 0`.
- [ ] Flush buffer: `FLUSH EVENT MONITOR <ev> BUFFER`.
- [ ] Format UE table: `CALL SYSPROC.EVMON_FORMAT_UE_TO_TABLES('LOCKING', NULL, NULL, NULL, NULL, NULL, NULL, -1, 'SELECT * FROM <tab>')`.
- [ ] Check status: `SELECT EVMONNAME, EVMONSTATE FROM SYSCAT.EVENTMONITORS`.

### Related Lessons:
- [E-03: db2pd, Monitor Table Functions, and Snapshots](E-03-db2pd-mon-get-snapshots.md)
- [H-05: Locks, Deadlocks, Isolation, and Concurrency](../08-performance-concurrency-maintenance/H-05-locks-deadlocks-isolation-concurrency.md)
- [H-07: Workload Management, I/O, and Utility Contention](../08-performance-concurrency-maintenance/H-07-wlm-io-utility-contention-maintenance.md)

### Authoritative References:
- [IBM Documentation: CREATE EVENT MONITOR statement](https://www.ibm.com/docs/en/db2/12.1?topic=statements-create-event-monitor)
- [IBM Documentation: MON_LOCKWAITS administrative view / MON_GET_LOCKWAITS](https://www.ibm.com/docs/en/db2/12.1?topic=views-lockwaits)
