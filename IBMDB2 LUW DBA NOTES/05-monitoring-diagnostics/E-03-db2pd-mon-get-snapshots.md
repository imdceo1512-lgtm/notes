# E-03: db2pd, Monitor Table Functions, and Snapshots

```
Lesson ID: E-03
Domain: 05-monitoring-diagnostics
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical db2pd CLI flags and MON_GET_* SQL table functions.
  - DPF / pureScale: db2pd accepts `-alldbpartitionnums` (DPF) or `-allmembers` (pureScale); MON_GET_* accepts member `-2` for all members/partitions.
Required Authority: db2inst1 (`SYSADM` / `SYSMON`) for `db2pd` and `GET SNAPSHOT`; `SYSMON` or `DATAACCESS` / `EXECUTE` on `MON_GET_*`.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Choose and operate Db2's three live inspection mechanisms accurately—**`db2pd`** (latch-free shared-memory inspection), **`MON_GET_*`** (lightweight SQL monitoring table functions), and **legacy `GET SNAPSHOT` / `SNAP_GET_*`** (deprecated switch-based snapshots)—and correlate `APPLICATION_HANDLE` and `EDU_ID` across tools.

**When to use:** Inspecting live locks, active SQL, transactions, memory pools, tablespaces, or HADR state during both normal steady-state monitoring and severe database hangs.

**Safest first step:** Use **`MON_GET_*`** in SQL scripts/dashboards during healthy operation, and switch immediately to **`db2pd`** if the database is hung or rejecting SQL connections.

---

## 2. Learn the Concept

### Comparing `db2pd` vs. `MON_GET_*` vs. Legacy Snapshots

Understanding *how* each monitoring tool reads Db2 internals prevents making an outage worse.

```mermaid
flowchart TD
    Target["Db2 Shared Memory (db2sysc)"]
    
    subgraph DB2PD["1. db2pd (CLI Shared-Memory Reader)"]
        PD_Desc["Reads memory directly WITHOUT SQL engine or latches\nZero overhead; works even if DB is HUNG!\nRisk: Point-in-flight dirty reads possible"]
    end

    subgraph MONGET["2. MON_GET_* (SQL Table Functions)"]
        MG_Desc["Lightweight latch-free/minimal-latch SQL interface\nNo monitor switches needed; aggregates across members (-2)\nRequires SQL connection & agent"]
    end

    subgraph SNAP["3. GET SNAPSHOT / SNAP_GET_* (Legacy - Deprecated)"]
        SN_Desc["Acquires heavy monitor latches; requires DFT_MON_* switches\nCan worsen CPU/latch contention under load!"]
    end

    Target --> DB2PD
    Target --> MONGET
    Target --> SNAP
```

### Key Architectural Differences:
1. **`db2pd` (Problem Determination Tool):**
   - Runs as a local OS command (`db2pd -db LABDB -locks -wlocks -transactions`).
   - Attaches directly to Db2 shared memory **without connecting to the database** and **without acquiring latches**. That is why `db2pd` succeeds instantaneously even when all `db2agent` workers are deadlocked or `MAX_COORDAGENTS` is full!
   - Trade-off: Because it reads memory without latches, counters can occasionally skew slightly mid-update, and it must be run locally on the database host.
2. **`MON_GET_*` Table Functions:**
   - Standard SQL interface (`MON_GET_CONNECTION`, `MON_GET_UNIT_OF_WORK`, `MON_GET_ACTIVITY`, `MON_GET_BUFFERPOOL`, `MON_GET_LOCKWAITS`, `MON_GET_HADR`).
   - Can be queried remotely over JDBC/CLI, supports `ORDER BY`/`WHERE` SQL filtering, and aggregates across all DPF/pureScale members (`-2`).
3. **Legacy `GET SNAPSHOT` / `SNAP_GET_*` & Interactive CLI (`dsmtop` / `db2top`):**
   - `GET SNAPSHOT` / `SNAP_GET_*` are **deprecated in Db2 12.1**. They relied on legacy monitor switches (`DFT_MON_*`) and heavy latch serialization.
   - For real-time interactive top-style terminal monitoring, **`dsmtop`** (modern replacement built on `MON_GET_*`!) replaces the older `db2top` snapshot-based utility (`dsmtop -d LABDB -n localhost -p 50000 -u db2inst1`).

---

## 3. Choose an Approach

| Scenario | Best Tool | Why | Avoid |
|---|---|---|---|
| **Database completely hung / `SQL1224N`** | **`db2pd`** | Needs no SQL connection or agent; works during latch hangs | `MON_GET_*` (cannot connect if agents exhausted) |
| **Ongoing dashboards & SQL bottleneck hunting** | **`MON_GET_*`** | Remote SQL access, `-2` cluster aggregation, clean sorting | `GET SNAPSHOT` (high overhead, deprecated) |
| **Quick local HADR / Memory / EDU check** | **`db2pd -hadr` / `-mempools` / `-edus`** | Instant text summary on host CLI | Parsing verbose multi-page `GET SNAPSHOT` text |
| **Checking legacy apps still using `SNAP_GET_*`** | Migrate to `MON_GET_*` | `MON_GET_*` provides higher granularity with lower CPU cost | Turning on all `DFT_MON_*` switches permanently |

---

## 4. Understand the Lifecycle

```
[ Step 1: Assess Engine Responsiveness ]
   - Can you execute `db2 "SELECT 1 FROM SYSIBM.SYSDUMMY1"` in < 1 sec?
         │
    ┌────┴──────────────────────┐
    ▼ YES (Engine Responsive)   ▼ NO (Engine Hung / Agents Full)
[ Use MON_GET_* SQL ]       [ Use db2pd CLI Only ]
 - MON_GET_CONNECTION         - db2pd -db LABDB -applications
 - MON_GET_LOCKWAITS          - db2pd -db LABDB -transactions -locks -wlocks
 - MON_GET_ACTIVITY           - db2pd -db LABDB -latches -edus
    │                           │
    └────────────┬──────────────┘
                 ▼
[ Step 2: Correlate Handles & Take Action ]
   - Match APPLICATION_HANDLE (AppHandl) <-> TranHdl <-> EDUID <-> SQL Text.
```

---

## 5. Do the Work

### Branch 1: Capture Correlated `db2pd` & `MON_GET_*` Diagnostics
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSMON` or `SYSADM`

#### Step 1: Precheck Monitoring Switches (Ensure Legacy Switches Aren't Causing Overhead)
```bash
db2 "GET DBM CFG" | grep -i DFT_MON
```

#### Step 2: Scoped Execution — Run `db2pd` and `MON_GET_*` Side-by-Side
```bash
# 1. Latch-free db2pd lock wait, transaction, and application capture
db2pd -db LABDB -applications -transactions -locks -wlocks

# 2. Repeat db2pd 3 times at 2-second intervals (-repeat) to see if locks/latches are moving or stuck
db2pd -db LABDB -wlocks -repeat 2 3

# 3. Equivalent SQL MON_GET_* query for active connections & activities
db2 "SELECT A.APPLICATION_HANDLE, C.CLIENT_APPLNAME, A.ACTIVITY_STATE, \
            A.ELAPSED_TIME_SEC, SUBSTR(A.STMT_TEXT, 1, 80) AS SQL_SNIPPET \
     FROM TABLE(MON_GET_ACTIVITY(NULL, -2)) AS A \
     JOIN TABLE(MON_GET_CONNECTION(NULL, -2)) AS C \
       ON A.APPLICATION_HANDLE = C.APPLICATION_HANDLE \
     ORDER BY A.ELAPSED_TIME_SEC DESC"
```

#### Step 3: Expected Result
- `db2pd` prints `Applications:`, `Transactions:`, `Locks:`, and `Locks Wait:` sections immediately.
- `MON_GET_ACTIVITY` joined with `MON_GET_CONNECTION` returns live running SQL statements and client names.

#### Step 4: Postcheck Verification
Cross-check that `AppHandl` in `db2pd -applications` matches `APPLICATION_HANDLE` in `MON_GET_CONNECTION`.

#### Step 5: Escalation / Stop Boundary
- If `MON_GET_*` hangs or fails with `SQL1224N` (agent exhaustion or latch hang), **stop** running SQL monitoring queries immediately so you do not consume more `db2agent` slots.
- Switch exclusively to latch-free `db2pd -edus -latches -wlocks` and capture `db2fodc -hang` before issuing `FORCE APPLICATION` or escalating to `db2stop force`.

---

## 6. Worked Example

### Realistic Scenario: Correlating a Lock Wait Across `db2pd` and `MON_GET_LOCKWAITS`
Users report an order update hanging. We inspect both `db2pd` and `MON_GET_LOCKWAITS`.

```bash
[db2inst1@db2node01 ~]$ db2pd -db LABDB -wlocks -locks wait
Locks being waited on:
AppHandl [nod-index] TranHdl    Lockname                   Type       Mode Conv Sts CoorEDU    AppName
412      [000-00412] 14         020004000A0000000000000052 Row        ..X       G   58         batch_upd
519      [000-00519] 22         020004000A0000000000000052 Row        ..U       W   71         web_checkout

[db2inst1@db2node01 ~]$ db2 "SELECT HLD_APPLICATION_HANDLE, HLD_USERID, REQ_APPLICATION_HANDLE, LOCK_OBJECT_TYPE, LOCK_MODE_REQUESTED, LOCK_WAIT_START_TIME FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))"

HLD_APPLICATION_HANDLE HLD_USERID   REQ_APPLICATION_HANDLE LOCK_OBJECT_TYPE LOCK_MODE_REQUESTED LOCK_WAIT_START_TIME
---------------------- ------------ ---------------------- ---------------- ------------------- --------------------------
                   412 BATCHSVC                        519 ROW              U                   2026-12-10-15.41.02.118920
```

**Interpretation:**
- `db2pd -wlocks` shows `AppHandl 412` (`batch_upd`) **Granted (`G`)** an Exclusive (`..X`) row lock on lockname `020004...52`, while `AppHandl 519` (`web_checkout`) is **Waiting (`W`)** for an Update (`..U`) lock on the exact same row.
- `MON_GET_LOCKWAITS` confirms the same holder (`412`) and waiter (`519`) plus exact wait start timestamp.

---

## 7. Diagnose Problems

### Issue 1: `MON_GET_*` Query Hangs or Fails with `SQL1224N` During Outage
- **Symptom:** Running `SELECT * FROM TABLE(MON_GET_CONNECTION(NULL,-2))` hangs forever or fails with `SQL1224N The database manager is not able to accept new requests`.
- **Evidence Collection:**
  ```bash
  db2pd -edus
  db2pd -latches
  db2pd -db LABDB -applications
  ```
- **Diagnostic Signature:** `MAX_COORDAGENTS` reached, or an EDU holds an internal latch (`SQLO_LT_*`) blocking new SQL connections.
- **Root Cause:** `MON_GET_*` requires an available `db2agent` to execute SQL; during an agent-exhaustion or latch-hang crisis, no new SQL sessions can start.
- **Safe Correction:**
  1. Immediately use latch-free `db2pd` (`-latches`, `-applications`, `-wlocks`, `-edus`) to locate the blocker.
  2. If all `db2agent` slots are full of idle/rogue sessions, force the offending handles (`FORCE APPLICATION (<handle>)`) or capture `db2fodc -hang`.
- **Recheck:** Once handles clear, verify `MON_GET_CONNECTION` responds in `< 1` second.
- **Unsafe Fix to Avoid:** Do not keep spawning dozens of SQL monitoring scripts in a retry loop during an agent-exhaustion outage; every retry consumes another connection attempt!

### Issue 2: `GET SNAPSHOT` Shows All Zeroes (`0`) for Bufferpool / Statement Counters
- **Symptom:** Legacy monitoring scripts using `GET SNAPSHOT FOR BUFFERPOOLS` return `0` for reads/sorts.
- **Evidence Collection:**
  ```bash
  db2 "GET DBM CFG" | grep -i DFT_MON
  ```
- **Diagnostic Signature:** `DFT_MON_BUFPOOL`, `DFT_MON_SORT`, or `DFT_MON_STMT` are `OFF`.
- **Root Cause:** Legacy snapshot commands require explicit `DFT_MON_*` switches, whereas `MON_GET_*` uses the newer lightweight `MON_REQ_METRICS` / `MON_ACT_METRICS` DB CFG settings (enabled by default in Db2 12.1!).
- **Safe Correction:**
  1. Replace legacy `GET SNAPSHOT` / `SNAP_GET_*` queries with `MON_GET_BUFFERPOOL`, `MON_GET_DATABASE`, and `MON_GET_PKG_CACHE_STMT`.
  2. Verify `MON_REQ_METRICS` and `MON_ACT_METRICS` in `DB CFG` are `BASE` or `EXTENDED`.
- **Recheck:** Run `SELECT BP_NAME, POOL_DATA_L_READS FROM TABLE(MON_GET_BUFFERPOOL('', -2))` and confirm non-zero live counters.
- **Unsafe Fix to Avoid:** Do not enable `DFT_MON_STMT = ON` in production—legacy statement snapshot switches add heavy overhead compared to `MON_GET_PKG_CACHE_STMT`.

---

## 8. Practice

### Guided Lab: Compare `db2pd` and `MON_GET_*` Correlation

#### Lab Objectives:
1. Run `db2pd` with `-repeat` to observe live shared-memory counters.
2. Query `MON_GET_CONNECTION` and `MON_GET_ACTIVITY`.
3. Verify `APPLICATION_HANDLE` correlation across both tools.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB
db2 "CONNECT TO LABDB"

# 2. Capture active applications via db2pd
db2pd -db LABDB -applications -transactions

# 3. Query active connections via SQL MON_GET_CONNECTION
db2 "SELECT APPLICATION_HANDLE, APPLICATION_NAME, CLIENT_IDLE_TIME, TOTAL_CPU_TIME \
     FROM TABLE(MON_GET_CONNECTION(NULL, -2))"

# 4. Inspect repeating db2pd log stats (2s interval, 2 iterations)
db2pd -db LABDB -logs -repeat 2 2

# 5. Safe Failure Drill: Contrast legacy snapshot switches vs db2pd without SQL connection
db2 "CONNECT RESET"
db2 "SELECT COUNT(*) FROM TABLE(MON_GET_CONNECTION(NULL, -2))"
# Expect SQL1024N (no DB connection), whereas db2pd still reads shared memory cleanly:
db2pd -db LABDB -applications

# 6. Cleanup / Reset (Read-only lab; reset CLP state)
db2 "TERMINATE"
```

**Expected Result:** Both `db2pd` and `MON_GET_CONNECTION` display the active CLP connection handle identically when connected, and `db2pd` continues working even when no SQL connection is active.

**Explanation:** `MON_GET_*` requires an active SQL connection and available `db2agent`, whereas `db2pd` reads `db2sysc` shared memory directly without locks or SQL agents—making `db2pd` essential during connection exhaustion or engine hangs.

---

## 9. Check Understanding

1. **Why is `db2pd` the primary tool during an engine hang or `MAX_COORDAGENTS` exhaustion, even though `MON_GET_*` is recommended for steady-state monitoring?**  
   *Answer:* `MON_GET_*` requires establishing or using an SQL connection and acquiring a `db2agent` EDU. During an engine hang or agent exhaustion, SQL queries hang or fail with `SQL1224N`. `db2pd` reads shared memory directly from OS space without SQL connections or latches.

2. **What does `-repeat 5 4` do when passed to `db2pd`?**  
   *Answer:* It instructs `db2pd` to collect and print the requested shared-memory output every `5` seconds for `4` iterations, allowing you to see whether latches, locks, or transaction log LSNs are advancing or completely frozen.

3. **Why are `GET SNAPSHOT` and `SNAP_GET_*` deprecated in Db2 12.1?**  
   *Answer:* They rely on legacy monitor switches (`DFT_MON_*`) and serialize across global monitor latches, creating significant CPU overhead and latch contention under high concurrency. `MON_GET_*` table functions provide richer metrics with minimal overhead.

---

## 10. Look It Up Later

### `db2pd` & `MON_GET_*` Quick Reference:
- [ ] Hung DB triage: `db2pd -db <DB> -applications -transactions -locks -wlocks -latches -edus`.
- [ ] Repeating watch: `db2pd -db <DB> -wlocks -repeat 2 5`.
- [ ] All members (pureScale/DPF): Add `-allmembers` or `-alldbpartitionnums` to `db2pd`; use `-2` in `MON_GET_*`.
- [ ] Active SQL: `SELECT * FROM TABLE(MON_GET_ACTIVITY(NULL, -2))`.
- [ ] Active connections: `SELECT * FROM TABLE(MON_GET_CONNECTION(NULL, -2))`.
- [ ] Lock waits: `SELECT * FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))`.

### Related Lessons:
- [C-03: Db2 Catalogs, Admin Views, Monitor Functions, and Snapshots](../03-sql-catalogs-storage-utilities/C-03-catalogs-admin-views-mon-get-snapshots.md)
- [E-01: Incident Scope, Timeline, Baseline, and Evidence Quality](E-01-incident-scope-timeline-baseline-evidence.md)
- [E-04: Connections, Applications, Agents, and Long-Running Work](E-04-connections-applications-uow-long-running.md)

### Authoritative References:
- [IBM Documentation: db2pd — Monitor and troubleshoot Db2 database](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2pd-monitor-troubleshoot-database)
- [IBM Documentation: MON_GET_DATABASE table function](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
- [IBM Documentation: MON_LOCKWAITS administrative view / MON_GET_LOCKWAITS](https://www.ibm.com/docs/en/db2/12.1?topic=views-lockwaits)
