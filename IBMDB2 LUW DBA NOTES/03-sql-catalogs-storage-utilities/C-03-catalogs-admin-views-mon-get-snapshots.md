# C-03: Db2 Catalogs, Administrative Views, Monitor Functions, and Snapshots

```
Lesson ID: C-03
Domain: 03-sql-catalogs-storage-utilities
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Read-only SYSCAT.* views; SYSIBMADM.* administrative views; MON_GET_* table functions with member aggregation (-2 for all members).
  - AIX / Windows: Identical catalog view definitions, SQL table functions, and administrative interfaces.
  - DPF / pureScale: Member parameter -1 returns metrics for current member; -2 aggregates metrics across all partitions or pureScale members.
Required Authority: SELECT privilege on SYSCAT views; DATAACCESS or explicit SELECT ON SYSIBMADM / MON_GET_* functions.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Master Db2 system catalog introspection (`SYSCAT.*` vs `SYSIBM.*`), administrative system views (`SYSIBMADM.*`), and modern SQL-based monitoring functions (`MON_GET_*`), while phasing out legacy snapshot monitor switches.

**When to use:** Auditing database object metadata, inspecting active database memory/CPU/lock metrics, writing automated monitoring dashboards, or diagnosing stale statistics (`CARD = -1`).

**Safest first step:** Use `SYSCAT.*` views for static object metadata queries and `MON_GET_*` table functions with member parameter `-2` for real-time transactional runtime metrics.

---

## 2. Learn the Concept

### Db2 Introspection & Monitoring API Architecture

Db2 provides three distinct layers for database introspection: System Catalog Views, Administrative Views, and Table Monitoring Functions.

```mermaid
flowchart TD
    subgraph CatalogLayer["System Catalog Layer (Metadata)"]
        SYSIBM["SYSIBM.* Base Tables (Engine Internal)"]
        SYSCAT["SYSCAT.* Read-Only Views (Public Metadata: TABLES, INDEXES, COLUMNS)"]
        SYSIBM --> SYSCAT
    end

    subgraph AdminLayer["Administrative View Layer (Combined Metrics)"]
        SYSIBMADM["SYSIBMADM.* Admin Views (e.g. MON_LOCKWAITS, TOP_DYNAMIC_SQL)"]
    end

    subgraph MonLayer["Lightweight Memory Monitoring Layer (Runtime)"]
        MON_GET["MON_GET_* Table Functions (Real-Time Memory Inspection)"]
        MON_GET -->|"Member Scope: -1 (Local) / -2 (All Members)"| AggMetrics["Aggregated OLTP Metrics"]
    end

    subgraph LegacyLayer["Deprecated Legacy Monitoring (Avoid)"]
        SNAP["GET SNAPSHOT / SNAP_GET_* (High Overhead Latch Switches)"]
    end
```

### Key Introspection APIs:
1. **System Catalog Views (`SYSCAT.*`):** Read-only views exposing database structural metadata (tables, columns, indexes, constraints, statistics). Base catalog tables (`SYSIBM.*`) should never be queried directly.
2. **Monitor Table Functions (`MON_GET_*`):** Lightweight, latch-optimized SQL table functions reading live engine metrics directly from shared memory memory pools. Passing `-1` returns data for the local member; passing `-2` aggregates metrics across all partitions or pureScale members.
3. **Legacy Snapshots (`GET SNAPSHOT` / `SNAP_GET_*`):** **Deprecated in Db2 12.1.** Required manual monitor switches (`dft_mon_bufpool`, etc.) and acquired heavy SQL engine latches, causing performance stalls under load.

---

## 3. Choose an Approach

| Target Information | Recommended API | Legacy / Antipattern API | Operational Rationale |
|---|---|---|---|
| **Table & Index Metadata** | `SYSCAT.TABLES`, `SYSCAT.INDEXES` | `SYSIBM.SYSTABLES` | `SYSCAT` views provide stable, documented, release-compatible column definitions |
| **Real-Time Bufferpool Metrics** | `TABLE(MON_GET_BUFFERPOOL('', -2))` | `GET SNAPSHOT FOR BUFFERPOOLS` | `MON_GET_*` is latch-free, active by default, and incurs zero monitor switch overhead |
| **Lock Wait Diagnosis** | `TABLE(MON_GET_LOCKWAITS(NULL, -2))` | `SYSIBMADM.LOCKWAITS` | `MON_GET_LOCKWAITS` returns precise application handles, lock modes, and TIDs |
| **Dynamic SQL Cache** | `TABLE(MON_GET_PKG_CACHE_STMT(..., -2))` | `SYSIBMADM.TOP_DYNAMIC_SQL` | `MON_GET_PKG_CACHE_STMT` provides actual compilation and execution time metrics |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Metadata Exploration ]
   - Query SYSCAT.TABLES for object existence, CARD (cardinality), and STATS_TIME.
   - Query SYSCAT.INDEXES for index clustering and uniqueness.
         │
         ▼
[ Phase 2: Real-Time Performance Sampling ]
   - Query MON_GET_DATABASE('', -2) to capture transaction rates.
   - Query MON_GET_BUFFERPOOL('', -2) to compute bufferpool hit ratios.
         │
         ▼
[ Phase 3: Bottleneck Isolation ]
   - If lock waits occur: Query MON_GET_LOCKWAITS(NULL, -2).
   - If CPU is high: Query MON_GET_PKG_CACHE_STMT ordered by TOTAL_ACT_TIME.
         │
         ▼
[ Phase 4: Automated Metric Export ]
   - Embed MON_GET_* queries in automated Prometheus / JSON monitoring agents.
```

---

## 5. Do the Work

### Branch 1: Query Metadata, Compute Bufferpool Hit Ratio, and Inspect Package Cache
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SELECT` on `SYSCAT` views and `MON_GET_*` functions

#### Step 1: Precheck Catalog Metadata State
```bash
# Check table cardinality and statistics timestamp for app.orders
db2 "SELECT TABNAME, CARD, STATS_TIME \
     FROM SYSCAT.TABLES \
     WHERE TABSCHEMA = 'APP' AND TABNAME = 'ORDERS'"
```

#### Step 2: Scoped Execution — Compute Real-Time Bufferpool Hit Ratio
```bash
# Query MON_GET_BUFFERPOOL across all members (-2) and calculate hit ratio
db2 "SELECT BP_NAME, \
            POOL_DATA_L_READS, \
            POOL_DATA_P_READS, \
            DEC(100.0 * (1 - (FLOAT(POOL_DATA_P_READS) / NULLIF(POOL_DATA_L_READS, 0))), 5, 2) AS DATA_HIT_RATIO \
     FROM TABLE(MON_GET_BUFFERPOOL('', -2))"
```

#### Step 3: Expected Result
- `SYSCAT.TABLES` displays row count (`CARD`) and statistics timestamp (`STATS_TIME`).
- `MON_GET_BUFFERPOOL` returns logical reads, physical reads, and calculated percentage `DATA_HIT_RATIO` (e.g. `98.50%`).

#### Step 4: Postcheck Verification — Inspect Top 3 SQL Statements in Package Cache
```bash
# Query package cache for top SQL by total elapsed time
db2 "SELECT STMT_TEXT, NUM_EXEC_WITH_METRICS, TOTAL_ACT_TIME \
     FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL, NULL, NULL, -2)) \
     ORDER BY TOTAL_ACT_TIME DESC FETCH FIRST 3 ROWS ONLY"
```

#### Step 5: Escalation / Stop Boundary
This procedure is strictly read-only. If `CARD = -1` appears for active tables, stop diagnostic guessing and run `RUNSTATS` (`C-06`) before analyzing query plans; if `MON_GET_*` fails with `SQL0440N` or `SQL0551N`, verify function arguments and `DATAACCESS` / `EXECUTE` grants rather than querying internal `SYSIBM.*` base tables directly.

---

## 6. Worked Example

### Realistic Scenario: Identifying Stale Statistics (`CARD = -1`)
A query against `app.customers` experiences a slow table scan because optimizer statistics have never been collected since table creation.

```bash
[db2inst1@db2node01 ~]$ db2 "SELECT TABNAME, CARD, STATS_TIME FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='CUSTOMERS'"

TABNAME              CARD                 STATS_TIME
-------------------- -------------------- -------------------
CUSTOMERS                              -1 -                   <-- CARD = -1 (UNSTATS!)

[db2inst1@db2node01 ~]$ db2 "RUNSTATS ON TABLE app.customers WITH DISTRIBUTION AND SAMPLED DETAILED INDEXES ALL"
DB20000I  The RUNSTATS command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT TABNAME, CARD, STATS_TIME FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='CUSTOMERS'"

TABNAME              CARD                 STATS_TIME
-------------------- -------------------- -------------------
CUSTOMERS                          105420 2026-12-10-15.10.22 <-- CARD = 105,420!
```

**Interpretation:**
- `CARD = -1` indicates that statistics were never gathered (`STATS_TIME` is null).
- The Db2 query optimizer was forced to use default cardinality guesses, picking suboptimal plans.
- Executing `RUNSTATS` updated `SYSCAT.TABLES` with actual cardinality (`105,420`), enabling optimal optimizer plan generation.

---

## 7. Diagnose Problems

### Issue 1: `SQL0440N Routine not found` When Calling `MON_GET_*` Function
- **Symptom:** Executing a monitoring query fails with:
  `SQL0440N No authorized routine named "MON_GET_BUFFERPOOL" of type "FUNCTION" having compatible arguments was found. SQLSTATE=42884`
- **Evidence Collection:**
  Check function signature in `SYSCAT.ROUTINES`.
- **Diagnostic Signature:** `SQLSTATE 42884` returned on function call.
- **Root Cause:** Incorrect argument count or invalid parameter type passed to the table function (e.g., omitting required string argument or member ID).
- **Safe Correction:**
  1. Verify required function arguments: `MON_GET_BUFFERPOOL(bp_name, member)`.
  2. Pass empty string for all bufferpools and `-2` for all members:
     ```bash
     db2 "SELECT * FROM TABLE(MON_GET_BUFFERPOOL('', -2))"
     ```
- **Recheck:** Confirm monitoring query returns rows.
- **Unsafe Fix to Avoid:** Do not attempt to drop or re-create system routines in schema `SYSPROC`.

### Issue 2: Bufferpool Hit Ratio Calculation Division-by-Zero Error
- **Symptom:** Monitoring script fails with:
  `SQL0801N Division by zero was attempted. SQLSTATE=22012`
- **Evidence Collection:**
  Check logical read counts in `MON_GET_BUFFERPOOL`.
- **Diagnostic Signature:** `POOL_DATA_L_READS = 0` on a newly created bufferpool.
- **Root Cause:** A newly created or recently reset bufferpool has zero logical reads, causing `1 / POOL_DATA_L_READS` to fail with division by zero.
- **Safe Correction:**
  1. Wrap denominator in `NULLIF(POOL_DATA_L_READS, 0)`:
     ```sql
     SELECT DEC(100.0 * (1 - (FLOAT(POOL_DATA_P_READS) / NULLIF(POOL_DATA_L_READS, 0))), 5, 2)
     FROM TABLE(MON_GET_BUFFERPOOL('', -2))
     ```
- **Recheck:** Re-run query; returns NULL for unused bufferpools without crashing.
- **Unsafe Fix to Avoid:** Do not omit NULLIF checks in automated dashboard queries.

---

## 8. Practice

### Guided Lab: Query Catalog Metadata and Monitor Real-Time Database Metrics

#### Lab Objectives:
1. Inspect catalog metadata in `SYSCAT.TABLES` and `SYSCAT.INDEXES`.
2. Compute database bufferpool hit ratios using `MON_GET_BUFFERPOOL`.
3. Locate active SQL statements in package cache using `MON_GET_PKG_CACHE_STMT`.

#### Step-by-Step Procedure:
```bash
# 1. Connect to database
db2 "CONNECT TO LABDB"

# 2. Query catalog for object statistics
db2 "SELECT TABSCHEMA, TABNAME, CARD, STATS_TIME FROM SYSCAT.TABLES WHERE TABSCHEMA = 'APP'"

# 3. Compute bufferpool hit ratio
db2 "SELECT BP_NAME, \
            POOL_DATA_L_READS, \
            POOL_DATA_P_READS, \
            DEC(100.0 * (1 - (FLOAT(POOL_DATA_P_READS) / NULLIF(POOL_DATA_L_READS, 0))), 5, 2) AS HIT_RATIO \
     FROM TABLE(MON_GET_BUFFERPOOL('', -2))"

# 4. Extract top CPU statement from package cache
db2 "SELECT STMT_TEXT, TOTAL_CPU_TIME FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL, NULL, NULL, -2)) FETCH FIRST 1 ROWS ONLY"

# 5. Safe Failure Drill: Test zero-read / division-by-zero handling and bad routine signature
db2 "VALUES (1 / 0)" || echo "Expected SQL0801N when NULLIF is omitted"
db2 "SELECT * FROM TABLE(MON_GET_BUFFERPOOL('NONEXISTENT_BP', -2))"

# 6. Cleanup / Reset: Read-only lab; disconnect CLP backend
db2 "TERMINATE"
```

**Expected Result:** Catalog metadata and real-time monitoring metrics return cleanly without snapshot switches; the division-by-zero drill safely raises `SQL0801N` without modifying database state.

**Explanation:** `MON_GET_*` functions read directly from shared memory without acquiring legacy snapshot monitor switches, while wrapping denominators in `NULLIF(..., 0)` prevents monitoring dashboards from crashing on idle bufferpools.

---

## 9. Check Understanding

1. **Why are modern `MON_GET_*` table functions preferred over legacy snapshot monitor switches (`GET SNAPSHOT`)?**  
   *Answer:* `MON_GET_*` table functions read directly from lightweight shared-memory pools without requiring manual monitor switches (`dft_mon_bufpool`, etc.) or acquiring heavy SQL engine latches. They incur virtually zero CPU overhead, are active by default, support member aggregation (`-2`), and return standard SQL result sets easily consumable by administrative queries.

2. **What does `CARD = -1` in `SYSCAT.TABLES` indicate to the query optimizer?**  
   *Answer:* `CARD = -1` indicates that optimizer statistics have never been gathered for that table since creation. The Db2 query optimizer is forced to use default hardcoded cardinality assumptions, frequently resulting in inefficient access plans (such as table scans instead of index scans).

3. **What is the difference between member parameter `-1` and `-2` in `MON_GET_*` functions?**  
   *Answer:* Parameter `-1` returns metrics exclusively for the current local database partition or pureScale member. Parameter `-2` automatically aggregates and sums metrics across **all** active partitions or pureScale members in the cluster.

---

## 10. Look It Up Later

### Catalogs & Monitoring Quick Reference:
- [ ] Table metadata: `SELECT TABNAME, CARD, STATS_TIME FROM SYSCAT.TABLES WHERE TABSCHEMA='<schema>'`.
- [ ] Index metadata: `SELECT INDNAME, TABNAME, UNIQUENESS FROM SYSCAT.INDEXES WHERE TABSCHEMA='<schema>'`.
- [ ] Bufferpool hit ratio: `SELECT * FROM TABLE(MON_GET_BUFFERPOOL('', -2))`.
- [ ] Lock waits: `SELECT * FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))`.
- [ ] Top SQL: `SELECT * FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL, NULL, NULL, -2))`.
- [ ] Database metrics: `SELECT * FROM TABLE(MON_GET_DATABASE('', -2))`.

### Related Lessons:
- [C-02: Schemas, Tables, Types, Indexes, and Constraints](C-02-schemas-tables-types-indexes-constraints.md)
- [E-03: db2pd, Monitor Table Functions, and Snapshots](../05-monitoring-diagnostics/E-03-db2pd-mon-get-snapshots.md)
- [H-01: Baselines, Workload Measurement, and Time-Spent Model](../08-performance-concurrency-maintenance/H-01-baselines-workload-time-spent-isolation.md)

### Authoritative References:
- [IBM Documentation: SYSCAT.COLUMNS catalog view](https://www.ibm.com/docs/en/db2/12.1?topic=views-syscatcolumns)
- [IBM Documentation: MON_GET_DATABASE table function](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
- [IBM Documentation: MON_GET_TABLESPACE table function](https://www.ibm.com/docs/en/db2/12.1?topic=functions-mon-get-tablespace)
