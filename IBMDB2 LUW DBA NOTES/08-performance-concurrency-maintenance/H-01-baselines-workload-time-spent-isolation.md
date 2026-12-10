# H-01: Baselines, Workload Measurement, Service Objectives, and Bottleneck Isolation

```
Lesson ID: H-01
Domain: 08-performance-concurrency-maintenance
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical Db2 Time-Spent Model across MON_GET_SERVICE_SUBCLASS, MON_GET_DATABASE, and MON_GET_PKG_CACHE_STMT.
  - DPF / pureScale: Query member `-2` to inspect cluster-wide time spent, and inspect per-member (`MEMBER`) breakdown to spot single-node bottlenecks or CF wait (`CF_WAIT_TIME`) in pureScale!
Required Authority: SYSMON or DATAACCESS to query `MON_GET_*` monitoring functions.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Isolate the #1 database bottleneck scientifically using Db2's **Time-Spent Breakdown Model** (`TOTAL_ACT_TIME` split into `TOTAL_CPU_TIME`, `LOCK_WAIT_TIME`, `POOL_READ_TIME`, `DIRECT_READ_TIME`, and `LOG_DISK_WAIT_TIME`) and rank Top-N expensive SQL statements in `MON_GET_PKG_CACHE_STMT` against steady-state baselines.

**When to use:** First step of any "database is slow" investigation—before changing configuration parameters, adding indexes, or touching bufferpools.

**Safest first step:** Execute the Time-Spent Breakdown query on `MON_GET_SERVICE_SUBCLASS` to see whether time is dominated by CPU, Locks, Bufferpool I/O, or Transaction Log waits!

---

## 2. Learn the Concept

### The Db2 Time-Spent Hierarchy

In Db2, every millisecond of `TOTAL_ACT_TIME` (or `TOTAL_RQST_TIME`) is accounted for in non-overlapping wait and processing buckets. Finding which bucket exceeds ~30–50% of total time tells you **immediately** which lesson/layer to tune!

```mermaid
flowchart TD
    Total["TOTAL_RQST_TIME / TOTAL_ACT_TIME (100% of DB Time)"]
    Total --> CPU["CPU Processing\n(TOTAL_CPU_TIME / 1000 ms)\n-> Tune SQL / Indexes (H-02..H-04)"]
    Total --> Lock["Lock Waits\n(LOCK_WAIT_TIME ms)\n-> Fix Contention / CUR_COMMIT (H-05)"]
    Total --> IO["Bufferpool & Direct I/O\n(POOL_READ_TIME + DIRECT_READ_TIME)\n-> Fix Bufferpools / Scans (H-04, H-06)"]
    Total --> Log["Transaction Log Flush Wait\n(LOG_DISK_WAIT_TIME ms)\n-> Fix /db2log SAN Latency / Batch Commits (A-04)"]
    Total --> Net["Client / Network / CF Wait\n(TCPIP_WAIT_TIME / CF_WAIT_TIME)"]
```

### Key Architectural Concepts:
1. **Why Time-Spent Beats Raw Counters:** Seeing `10,000,000` bufferpool reads sounds scary—until you see `POOL_READ_TIME` is only `2%` of total time while `LOCK_WAIT_TIME` is `78%`! Always tune the **largest time consumer** first.
2. **`TOTAL_CPU_TIME` Unit Trap:** Be careful! In `MON_GET_*`, wait times (`LOCK_WAIT_TIME`, `POOL_READ_TIME`, `TOTAL_ACT_TIME`) are in **milliseconds**, whereas `TOTAL_CPU_TIME` is in **microseconds** (`/ 1000.0` to convert to milliseconds!).
3. **Top-N SQL Ranking:** Once you know *what* time is spent on, rank `MON_GET_PKG_CACHE_STMT` by `TOTAL_ACT_TIME`, `TOTAL_CPU_TIME`, `LOCK_WAIT_TIME`, or `ROWS_READ` to find the exact 2–3 SQL statements responsible for 80% of the load.

---

## 3. Choose an Approach

| Dominant Wait Bucket | Likely Root Cause | Next Diagnostic Step |
|---|---|---|
| **CPU > 60% (`TOTAL_CPU_TIME / 1000`)** | Missing index, bad join order, excessive `SORT`, or unparameterized literal SQL compilation | Rank `MON_GET_PKG_CACHE_STMT` by `TOTAL_CPU_TIME` & `TOTAL_COMPILATIONS`; run `db2exfmt` (`H-02`) |
| **Lock Wait > 30% (`LOCK_WAIT_TIME`)** | Long uncommitted batch, lock escalation, missing `CUR_COMMIT`, or hot row | Query `MON_GET_LOCKWAITS` and `MON_GET_UNIT_OF_WORK` (`H-05`) |
| **Pool/Direct Read > 40% (`POOL_READ_TIME`)** | Huge `TBSCAN`s, undersized bufferpool, or slow `/db2data` SAN | Check `ROWS_READ / NULLIF(ROWS_RETURNED, 0)` in package cache + `iostat -xz` (`H-04`, `H-06`) |
| **Log Disk Wait > 20% (`LOG_DISK_WAIT_TIME`)** | High `COMMIT` frequency without batching or slow `/db2log` storage | Check `iostat -xz` `w_await` on `/db2log` (`A-04`) and `SYNC` HADR RTT (`G-02`) |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Steady-State Baseline Capture ]
   - Record normal peak-hour TPS, average response time, and Time-Spent % splits.
         │
         ▼
[ Phase 2: Incident Time-Spent Isolation ]
   - Run MON_GET_SERVICE_SUBCLASS delta/snapshot query.
   - Identify #1 dominant wait bucket (CPU vs Lock vs I/O vs Log).
         │
         ▼
[ Phase 3: Top-N SQL Extraction ]
   - Query MON_GET_PKG_CACHE_STMT ordered by the dominant metric (e.g. LOCK_WAIT_TIME or ROWS_READ).
   - Capture EXECUTABLE_ID for EXPLAIN_FROM_SECTION (H-02).
         │
         ▼
[ Phase 4: Targeted Fix & Before/After Verification ]
   - Apply targeted change -> Re-measure Time-Spent % & SLA latency against baseline.
```

---

## 5. Do the Work

### Branch 1: Run the Db2 Time-Spent Breakdown & Top-N SQL Isolation Queries
*Target:* Db2 CLP on `LABDB`  
*Identity:* `db2inst1`  
*Required Authority:* `SYSMON`

#### Step 1: Precheck Workload Service Classes
```bash
db2 "SELECT SERVICE_SUPERCLASS_NAME, SERVICE_SUBCLASS_NAME FROM SYSCAT.SERVICECLASSES"
```

#### Step 2: Scoped Execution — Measure Time-Spent Breakdown & Top-N SQL
```bash
# 1. Time-Spent Breakdown (Note: TOTAL_CPU_TIME is microseconds -> / 1000.0 for ms!)
db2 "SELECT SUM(TOTAL_ACT_TIME) AS ACT_MS, \
            DEC(SUM(TOTAL_CPU_TIME)/1000.0, 12, 1) AS CPU_MS, \
            SUM(LOCK_WAIT_TIME) AS LOCK_WAIT_MS, \
            SUM(POOL_READ_TIME) AS BP_IO_MS, \
            SUM(DIRECT_READ_TIME) AS DIRECT_IO_MS, \
            SUM(LOG_DISK_WAIT_TIME) AS LOG_WAIT_MS, \
            DEC(100.0 * SUM(LOCK_WAIT_TIME) / NULLIF(SUM(TOTAL_ACT_TIME), 0), 5, 2) AS LOCK_PCT, \
            DEC(100.0 * SUM(POOL_READ_TIME) / NULLIF(SUM(TOTAL_ACT_TIME), 0), 5, 2) AS BP_IO_PCT \
     FROM TABLE(MON_GET_SERVICE_SUBCLASS('', '', -2))"

# 2. Top 5 SQL Statements by Total Activity Time & Rows Read Efficiency
db2 "SELECT NUM_EXECUTIONS, \
            TOTAL_ACT_TIME / NULLIF(NUM_EXECUTIONS, 0) AS AVG_MS, \
            ROWS_READ / NULLIF(ROWS_RETURNED, 0) AS READ_TO_RET_RATIO, \
            LOCK_WAIT_TIME, \
            SUBSTR(STMT_TEXT, 1, 70) AS SQL_SNIPPET \
     FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL, NULL, NULL, -2)) \
     WHERE NUM_EXECUTIONS > 0 \
     ORDER BY TOTAL_ACT_TIME DESC \
     FETCH FIRST 5 ROWS ONLY"
```

#### Step 3: Expected Result
- Clean breakdown showing exact millisecond and percentage contribution of CPU, Locks, Bufferpool I/O, Direct I/O, and Log waits.
- Top 5 SQL statements reveal `AVG_MS` and `READ_TO_RET_RATIO` (ratios `> 100` for single-row lookups scream "missing index / `TBSCAN`!").

#### Step 4: Postcheck Verification
Cross-check `LOG_WAIT_MS` or `BP_IO_MS` spikes against Linux `iostat -xz 1 3` (`A-04`).

#### Step 5: Escalation / Stop Boundary
- Read-only diagnostic workflow; do not drop/create indexes or resize bufferpools before identifying the top time-spent bucket.
- **Stop & Escalate:** If `LOCK_WAIT_MS` or `LOG_WAIT_MS` exceeds `50%` of `TOTAL_ACT_TIME`, stop SQL/index tuning and escalate immediately to lock-chain triage (`MON_GET_LOCKWAITS`, `H-05`) or `/db2log` storage inspection (`iostat -xz`).

---

## 6. Worked Example

### Realistic Scenario: Isolating a "Slow Database" Ticket to `LOG_DISK_WAIT_TIME`
Developers complain checkout latency jumped from `12 ms` to `180 ms`. The DBA runs the Time-Spent Breakdown before touching any indexes.

```bash
[db2inst1@db2node01 ~]$ db2 "SELECT SUM(TOTAL_ACT_TIME) ACT_MS, DEC(SUM(TOTAL_CPU_TIME)/1000.0,12,1) CPU_MS, SUM(LOCK_WAIT_TIME) LOCK_MS, SUM(POOL_READ_TIME) IO_MS, SUM(LOG_DISK_WAIT_TIME) LOG_MS FROM TABLE(MON_GET_SERVICE_SUBCLASS('SYSDEFAULTUSERCLASS','',-2))"

ACT_MS               CPU_MS          LOCK_MS              IO_MS                LOG_MS
-------------------- --------------- -------------------- -------------------- --------------------
             1450200        198400.5                12400                45100              1120800

# LOG_MS = 1,120,800 ms out of 1,450,200 ms = 77.3% of ALL database time spent waiting on log disk flushes!
```

**Interpretation:**
- CPU (`13.7%`), Locks (`0.8%`), and Bufferpool I/O (`3.1%`) are all tiny!
- **77.3% of total workload time** was spent in `LOG_DISK_WAIT_TIME`.
- Checking `iostat -xz` on `/db2log` immediately confirmed storage cache battery failure (`w_await = 38 ms`). Without the Time-Spent query, days could have been wasted tuning SQL indexes!

---

## 7. Diagnose Problems

### Issue 1: Tuning Indexes While `LOCK_WAIT_TIME` or `LOG_DISK_WAIT_TIME` Dominates
- **Symptom:** Team adds 3 new indexes to `app.orders` to speed up slow response times, yet latency stays identical (or gets slightly worse!).
- **Evidence Collection:**
  ```bash
  db2 "SELECT SUM(TOTAL_ACT_TIME) ACT_MS, SUM(LOCK_WAIT_TIME) LOCK_MS, SUM(POOL_READ_TIME) IO_MS FROM TABLE(MON_GET_SERVICE_SUBCLASS('','',-2))"
  ```
- **Diagnostic Signature:** `LOCK_WAIT_TIME` accounts for >70% of `TOTAL_ACT_TIME`.
- **Root Cause:** Adding indexes cannot eliminate lock waits—in fact, extra indexes slightly increase write-lock duration on `INSERT`/`UPDATE`!
- **Safe Correction:** Target the #1 bucket in `MON_GET_SERVICE_SUBCLASS` first (`MON_GET_LOCKWAITS` for locks, `db2exfmt` for CPU/I/O, `iostat` for log wait).
- **Recheck:** Re-measure `TOTAL_ACT_TIME` and wait percentages after remediation.
- **Unsafe Fix to Avoid:** Never drop/add production indexes blindly without checking `MON_GET_SERVICE_SUBCLASS` and `MON_GET_PKG_CACHE_STMT` first.

### Issue 2: High `TOTAL_COMPILATIONS` / `PREP_TIME` Hidden Inside Package Cache
- **Symptom:** CPU spikes to 90%, yet individual SQL `EXECUTION` times look tiny (`< 1 ms`).
- **Evidence Collection:**
  ```bash
  db2 "SELECT SUM(TOTAL_COMPILATIONS) COMPS, SUM(TOTAL_COMPILE_TIME) COMP_MS, SUM(TOTAL_ACT_TIME) ACT_MS FROM TABLE(MON_GET_DATABASE(-2))"
  ```
- **Diagnostic Signature:** `TOTAL_COMPILE_TIME` is >30% of `TOTAL_ACT_TIME` and `NUM_EXECUTIONS = 1` across thousands of statements in `MON_GET_PKG_CACHE_STMT`.
- **Root Cause:** Application embeds literal constants (`WHERE order_id = 918231`) instead of parameter markers (`WHERE order_id = ?`), forcing full SQL compilation on every request and thrashing `PCKCACHESZ`!
- **Safe Correction:** Convert application SQL to parameterized prepared statements (`?`) or test `STMT_CONC = LITERALS` (`DB CFG`) only after testing for literal skew edge cases (`H-03`).
- **Recheck:** Watch `TOTAL_COMPILATIONS / TOTAL_APP_COMMITS` drop steeply.
- **Unsafe Fix to Avoid:** Never enable `STMT_CONC = LITERALS` blindly on a warehouse with heavy data skew without testing critical queries first.

---

## 8. Practice

### Guided Lab: Capture a Workload Time-Spent Profile & Top-N SQL Report

#### Lab Objectives:
1. Run the `MON_GET_SERVICE_SUBCLASS` time-spent breakdown query.
2. Inspect Top-N SQL efficiency (`ROWS_READ / ROWS_RETURNED`) in `MON_GET_PKG_CACHE_STMT`.
3. Verify unit conversion (`TOTAL_CPU_TIME / 1000.0`).

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB
db2 "CONNECT TO LABDB"

# 2. Run Time-Spent Breakdown
db2 "SELECT SERVICE_SUPERCLASS_NAME, \
            SUM(TOTAL_ACT_TIME) AS ACT_MS, \
            DEC(SUM(TOTAL_CPU_TIME)/1000.0, 12, 1) AS CPU_MS, \
            SUM(LOCK_WAIT_TIME) AS LOCK_MS, \
            SUM(POOL_READ_TIME) AS IO_MS, \
            SUM(LOG_DISK_WAIT_TIME) AS LOG_MS \
     FROM TABLE(MON_GET_SERVICE_SUBCLASS('', '', -2)) \
     GROUP BY SERVICE_SUPERCLASS_NAME"

# 3. Inspect Top-N Statements by Total Act Time
db2 "SELECT NUM_EXECUTIONS, TOTAL_ACT_TIME, ROWS_READ, ROWS_RETURNED, \
            SUBSTR(STMT_TEXT, 1, 60) AS SQL_TEXT \
     FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL, NULL, NULL, -2)) \
     ORDER BY TOTAL_ACT_TIME DESC FETCH FIRST 5 ROWS ONLY"
db2 "CONNECT RESET"
```

**Expected Result:** Clean time-spent summary per service superclass and top 5 statements in package cache.

#### Safe Failure Drill:
- Inspect why `NULLIF(..., 0)` is mandatory in the ratio expressions (`READ_TO_RET_RATIO`): on an idle database or zero-execution statement, omitting `NULLIF` triggers `SQL0801N` (division by zero) and aborts the monitoring query.

#### Cleanup / Reset:
- Read-only diagnostic lab; `db2 "CONNECT RESET"` closes the connection cleanly with no schema, config, or package cache changes.

#### Explanation:
- Measuring `TOTAL_ACT_TIME` splits (`CPU_MS`, `LOCK_MS`, `IO_MS`, `LOG_MS`) isolates the dominant bottleneck scientifically before touching indexes or memory parameters.

---

## 9. Check Understanding

1. **Why is converting `TOTAL_CPU_TIME` from microseconds to milliseconds (`/ 1000.0`) essential when comparing it to `LOCK_WAIT_TIME` and `TOTAL_ACT_TIME`?**  
   *Answer:* In `MON_GET_*` views, `TOTAL_CPU_TIME` is reported in **microseconds**, while `TOTAL_ACT_TIME`, `LOCK_WAIT_TIME`, and `POOL_READ_TIME` are reported in **milliseconds**. Failing to divide `TOTAL_CPU_TIME` by 1,000 makes CPU look 1,000x larger than actual elapsed wait times!

2. **What does a `ROWS_READ / ROWS_RETURNED` ratio of `500,000 : 1` in `MON_GET_PKG_CACHE_STMT` usually indicate?**  
   *Answer:* The database had to scan 500,000 rows (`TBSCAN` or unselective index scan) just to return 1 row to the client—a classic indicator of a missing index, non-sargable predicate, or stale statistics.

3. **If `LOG_DISK_WAIT_TIME` is 75% of `TOTAL_ACT_TIME`, will resizing the bufferpool help?**  
   *Answer:* No. Bufferpools cache data and index pages (`POOL_READ_TIME`), whereas `LOG_DISK_WAIT_TIME` measures synchronous transaction log flushes to `/db2log` on commit. You must investigate `/db2log` storage latency (`iostat -xz`), batch commit frequency, or HADR `SYNC` round-trip times.

---

## 10. Look It Up Later

### Time-Spent Isolation Quick Reference:
- [ ] Time-Spent query: `SELECT SUM(TOTAL_ACT_TIME), SUM(TOTAL_CPU_TIME)/1000.0, SUM(LOCK_WAIT_TIME), SUM(POOL_READ_TIME), SUM(LOG_DISK_WAIT_TIME) FROM TABLE(MON_GET_SERVICE_SUBCLASS('','',-2))`.
- [ ] Top SQL by elapsed/CPU/reads: `SELECT * FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-2)) ORDER BY TOTAL_ACT_TIME DESC`.
- [ ] Compile storm check: Compare `TOTAL_COMPILE_TIME` vs `TOTAL_ACT_TIME` in `MON_GET_DATABASE(-2)`.

### Related Lessons:
- [E-06: Db2/OS Observability, Metric Definitions, and Alerts](../05-monitoring-diagnostics/E-06-db2-os-observability-metrics-alerts.md)
- [H-02: Compilation, Access Plans, EXPLAIN, and `db2exfmt`](H-02-compilation-access-plans-explain-db2exfmt.md)
- [H-05: Locks, Deadlocks, Isolation, and Concurrency](H-05-locks-deadlocks-isolation-concurrency.md)

### Authoritative References:
- [IBM Documentation: MON_GET_DATABASE table function](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
- [IBM Documentation: EXPLAIN command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-explain)
