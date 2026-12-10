# H-06: Bufferpools, Sort, Package Cache, Memory Pressure, and Competing Consumers

```
Lesson ID: H-06
Domain: 08-performance-concurrency-maintenance
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical bufferpools (`IBMDEFAULTBP` / custom pagesizes), `SORTHEAP`/`SHEAPTHRES_SHR`, `PCKCACHESZ`, `UTIL_HEAP_SZ`, and STMM tuning (`stmm.log`).
  - DPF / pureScale: In DPF, bufferpool sizes apply per partition; in pureScale, each member has a Local Buffer Pool (LBP) backed by the shared Group Buffer Pool (GBP) in the CF!
Required Authority: DBADM or SYSADM (`ALTER BUFFERPOOL`, `UPDATE DB CFG`, `STMM`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Tune Db2's competing internal memory consumers—**Bufferpools** (data/index page caching), **Shared Sort Heap (`SORTHEAP` / `SHEAPTHRES_SHR`)**, **Package Cache (`PCKCACHESZ`)**, and **Utility Heap (`UTIL_HEAP_SZ`)**—diagnosing **sort spills (`SORT_OVERFLOWS`)**, package cache thrashing, and **STMM (`SELF_TUNING_MEM`)** oscillation, and isolating workloads into dedicated bufferpools when needed.

**When to use:** Bufferpool hit ratios drop below 95% (OLTP), `SORT_OVERFLOWS` spike into `TEMPSPACE1`, `PCKCACHESZ` causes `SQL0973N` or excessive recompilations, or batch analytics evict hot OLTP pages.

**Safest first step:** Inspect current pool allocations, hit ratios, and sort overflows via `MON_GET_MEMORY_POOL`, `MON_GET_BUFFERPOOL`, and `MON_GET_DATABASE(-2)` before manually overriding STMM!

---

## 2. Learn the Concept

### Memory Competition Inside `DATABASE_MEMORY` & The STMM Feedback Loop

Inside a single database (`DATABASE_MEMORY`), four major memory consumers compete for finite RAM:

```mermaid
flowchart TD
    DBMEM["DATABASE_MEMORY (Fixed or AUTOMATIC)"]
    STMM["STMM Tuner (Every ~180s)\nEvaluates marginal benefit per MB"]
    
    BP1["Bufferpool: BP_OLTP (32K)\nCaches hot customer/order pages"]
    BP2["Bufferpool: BP_BATCH (32K)\nIsolates sequential analytics scans"]
    SORT["Sort Memory (SHEAPTHRES_SHR / SORTHEAP)\nPrevents TEMPSPACE disk spills!"]
    PCK["Package Cache (PCKCACHESZ)\nCaches compiled SQL plans"]

    DBMEM --> STMM
    STMM <-->|"Rebalances Pages"| BP1
    STMM <-->|"Rebalances Pages"| BP2
    STMM <-->|"Rebalances Pages"| SORT
    STMM <-->|"Rebalances Pages"| PCK
```

### Critical Performance Concepts:
1. **Bufferpool Isolation (Why One Giant `IBMDEFAULTBP` Can Hurt):**
   - If OLTP tables and massive nightly reporting tables share a single `IBMDEFAULTBP`, a single 50 GB `TBSCAN` at 02:00 AM flushes **every hot OLTP index page** out of RAM!
   - **Solution:** Separate hot OLTP tablespaces and archive/analytics tablespaces into distinct bufferpools (or configure **Block-Based Bufferpool Area** `NUMBLOCKPAGES` for sequential prefetching without polluting random OLTP pages!).
2. **Sort Overflows (`SORTHEAP` & `SHEAPTHRES_SHR`):**
   - Hash joins (`HSJOIN`), `ORDER BY`, `GROUP BY`, and index builds allocate memory from `SORTHEAP` (capped globally across all concurrent sorts by `SHEAPTHRES_SHR`).
   - When a sort exceeds `SORTHEAP`, it **spills to `TEMPSPACE1` disk (`SORT_OVERFLOWS`)**, turning sub-millisecond RAM sorts into slow disk I/O!
3. **Package Cache (`PCKCACHESZ`) Thrashing:**
   - Compiled dynamic and static SQL sections live in `PCKCACHESZ`. If apps use unparameterized literal SQL (`WHERE id = 12345`), millions of single-use statements evict reusable plans (`PKG_CACHE_INSERTS ≈ PKG_CACHE_LOOKUPS`), forcing constant CPU recompilation!
4. **STMM (`SELF_TUNING_MEM = ON`):**
   - STMM dynamically shifts RAM between bufferpools, `LOCKLIST`, `PCKCACHESZ`, and `SORTHEAP`/`SHEAPTHRES_SHR` based on real marginal benefit, logging every resize in `~/sqllib/db2dump/stmm.log`.
   - **STMM Rule:** If you manually fix `SORTHEAP` or `IBMDEFAULTBP` to a non-`AUTOMATIC` value, STMM can no longer resize that pool!

---

## 3. Choose an Approach

| Memory Symptom | Likely Cause | Recommended Action | Avoid |
|---|---|---|---|
| **Sort Overflows > 5%** | `SORTHEAP` or `SHEAPTHRES_SHR` too small | Set `SHEAPTHRES_SHR AUTOMATIC` + `SORTHEAP AUTOMATIC` (with `STMM=ON`), or raise floor | Ignoring `SORT_OVERFLOWS` while resizing bufferpools |
| **OLTP hit ratio drops during batch scan** | Batch `TBSCAN` polluting shared `IBMDEFAULTBP` | Create separate `BP_BATCH` (or enable `NUMBLOCKPAGES` block area) | Giving `BP_BATCH` 80% of RAM permanently |
| **`PCKCACHESZ` thrashing / high compile CPU** | Literal SQL without `?` markers | Parameterize app SQL (`?`); set `PCKCACHESZ AUTOMATIC` | Setting `PCKCACHESZ` to 10 GB to cache millions of 1-time literal strings |
| **STMM oscillating wildly** | Competing DBs on same host fighting for RAM | Cap each DB's `DATABASE_MEMORY` or set floor sizes on critical bufferpools | Disabling `SELF_TUNING_MEM` on everything without manual capacity tuning |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Measure Pool Health & Overflows ]
   - Query MON_GET_BUFFERPOOL('', -2) for hit ratios & direct/sync reads.
   - Query MON_GET_DATABASE(-2) for SORT_OVERFLOWS / TOTAL_SORTS & PKG_CACHE_INSERTS.
         │
         ▼
[ Phase 2: Inspect STMM & Current Pool Sizes ]
   - Query MON_GET_MEMORY_POOL(NULL, -2) for USED vs HWM.
   - Check ~/sqllib/db2dump/stmm.log for recent STMM resize decisions.
         │
         ▼
[ Phase 3: Apply Targeted Tuning ]
   - Create isolated BP if batch scans evict OLTP pages.
   - Ensure SORTHEAP / SHEAPTHRES_SHR / PCKCACHESZ are AUTOMATIC (or sized above peak).
         │
         ▼
[ Phase 4: Verify Stability ]
   - Confirm Hit Ratio > 95% (OLTP), Sort Overflows < 3-5%, zero SQL0973N, and vmstat so=0.
```

---

## 5. Do the Work

### Branch 1: Audit Memory Consumers, Isolate Bufferpools, and Fix Sort Overflows
*Target:* Db2 CLP on `LABDB`  
*Identity:* `db2inst1`  
*Required Authority:* `DBADM` or `SYSADM`

#### Step 1: Precheck Current Memory Pools, Hit Ratios & Sort Overflows
```bash
# 1. Check STMM and sort/package cache configuration
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -iE "SELF_TUNING_MEM|DATABASE_MEMORY|SORTHEAP|SHEAPTHRES_SHR|PCKCACHESZ"

# 2. Check existing bufferpools and sizes
db2 "SELECT BPNAME, NPAGES, PAGESIZE, NUMBLOCKPAGES, BLOCKSIZE FROM SYSCAT.BUFFERPOOLS"

# 3. Check Sort Overflow % and Package Cache Hit Ratio
db2 "SELECT TOTAL_SORTS, SORT_OVERFLOWS, \
            COALESCE(DEC(100.0 * SORT_OVERFLOWS / NULLIF(TOTAL_SORTS, 0), 5, 2), 0.0) AS SORT_OVF_PCT, \
            PKG_CACHE_LOOKUPS, PKG_CACHE_INSERTS, \
            COALESCE(DEC(100.0 * (1 - FLOAT(PKG_CACHE_INSERTS) / NULLIF(PKG_CACHE_LOOKUPS, 0)), 5, 2), 0.0) AS PCK_HIT_PCT \
     FROM TABLE(MON_GET_DATABASE(-2))"
```

#### Step 2: Scoped Execution — Tune STMM Pools & Create Dedicated Bufferpool
```bash
# 1. Ensure STMM governs shared sort, package cache, and locklist cleanly
db2 "UPDATE DB CFG FOR LABDB USING \
     SELF_TUNING_MEM ON \
     SHEAPTHRES_SHR AUTOMATIC \
     SORTHEAP AUTOMATIC \
     PCKCACHESZ AUTOMATIC IMMEDIATE"

# 2. Create a dedicated 32K bufferpool with Block Area for sequential scans (optional isolation)
db2 "CREATE BUFFERPOOL bp_batch IMMEDIATE SIZE AUTOMATIC PAGESIZE 32768 NUMBLOCKPAGES 1024 BLOCKSIZE 32"
```

#### Step 3: Postcheck Verification
```bash
# Verify memory pools and STMM log activity
db2 "SELECT MEMORY_POOL_TYPE, MEMORY_POOL_USED/1024 AS USED_MB, MEMORY_POOL_HWM/1024 AS HWM_MB \
     FROM TABLE(MON_GET_MEMORY_POOL('DATABASE', -2))"
tail -n 20 ~/sqllib/db2dump/stmm.log 2>/dev/null || echo "stmm.log not yet created"
```

#### Step 4: Rollback / Escalation Boundary
```bash
# Drop custom bufferpool only after reassigning any tablespaces back to IBMDEFAULTBP:
db2 "DROP BUFFERPOOL bp_batch"
# Revert DB CFG parameters if needed using precheck values from Step 1 (IMMEDIATE)
```
- **Escalation Boundary:** If STMM oscillation or OS paging (`vmstat` `so > 0`) appears after memory changes, verify `INSTANCE_MEMORY` leaves `>= 20%` RAM for Linux and escalate to cap per-database `DATABASE_MEMORY` before OOM-killer risk occurs.

---

## 6. Worked Example

### Realistic Scenario: Eliminating 28% Sort Overflows (`POST_SHRTHRESHOLD_SORTS`)
Batch reporting queries slowed 5x; `MON_GET_DATABASE` revealed heavy disk sort spilling.

```bash
[db2inst1@db2node01 ~]$ db2 "SELECT TOTAL_SORTS, SORT_OVERFLOWS, POST_THRESHOLD_SORTS, POST_SHRTHRESHOLD_SORTS FROM TABLE(MON_GET_DATABASE(-2))"

TOTAL_SORTS          SORT_OVERFLOWS       POST_THRESHOLD_SORTS POST_SHRTHRESHOLD_SORTS
-------------------- -------------------- -------------------- -----------------------
               84200                23800                    0                   19400

[db2inst1@db2node01 ~]$ db2 "GET DB CFG FOR LABDB" | grep -iE "SORTHEAP|SHEAPTHRES_SHR|SELF_TUNING_MEM"
 Self tuning memory                    (SELF_TUNING_MEM) = ON
 Sort list heap (4KB)                         (SORTHEAP) = 1024  (Fixed 4 MB!)
 Sort heap threshold for shared sorts   (SHEAPTHRES_SHR) = 5000  (Fixed 20 MB!)

# Fix: Switch both to AUTOMATIC so STMM allocates adequate sort memory!
[db2inst1@db2node01 ~]$ db2 "UPDATE DB CFG FOR LABDB USING SHEAPTHRES_SHR AUTOMATIC SORTHEAP AUTOMATIC IMMEDIATE"
DB20000I  The UPDATE DATABASE CONFIGURATION command completed successfully.
```

**Interpretation:**
- `POST_SHRTHRESHOLD_SORTS = 19,400` showed concurrent queries hit the tiny 20 MB fixed `SHEAPTHRES_SHR` ceiling and were forced to spill to `TEMPSPACE1`!
- Switching `SHEAPTHRES_SHR` and `SORTHEAP` to `AUTOMATIC` allowed STMM to expand sort memory during batch bursts and shrink it back to bufferpools during steady OLTP hours.

---

## 7. Diagnose Problems

### Issue 1: Two Active Databases on One Host Starve Each Other Under STMM
- **Symptom:** `LABDB` and `RPTDB` run in the same instance (`INSTANCE_MEMORY = 32 GB`); every hour `stmm.log` shows wild swings shrinking `LABDB`'s bufferpool to 500 MB while growing `RPTDB`, then flipping back!
- **Evidence Collection:**
  ```bash
  db2 "SELECT DB_NAME, MEMORY_POOL_USED/1024 AS USED_MB FROM TABLE(MON_GET_MEMORY_POOL('DATABASE', -2))"
  grep -i "Resizing" ~/sqllib/db2dump/stmm.log | tail -n 20
  ```
- **Diagnostic Signature:** Multiple active databases have `DATABASE_MEMORY = AUTOMATIC` with `SELF_TUNING_MEM = ON` competing inside one shared `INSTANCE_MEMORY`.
- **Root Cause:** STMM tunes inside a single database well, but two independent STMM instances on one host can oscillate when workloads alternate peaks.
- **Safe Correction:**
  1. Set explicit `DATABASE_MEMORY` ceilings per database (or keep `SELF_TUNING_MEM = ON` on the primary OLTP database and fixed bufferpool/memory sizing on secondary databases) so `LABDB` and `RPTDB` each have guaranteed RAM slices (e.g., `20 GB` and `10 GB`).
  2. Verify `DB2_USE_ALTERNATE_PAGE_CLEANING` (enabled by default in Db2 12.1 for proactive background page cleaning, superseding manual `CHNGPGS_THRESH` tuning unless explicitly disabled).
- **Recheck:** Inspect `stmm.log` and confirm stable bufferpool residency.
- **Unsafe Fix to Avoid:** Never set `DATABASE_MEMORY` sums above `INSTANCE_MEMORY` or physical RAM (`A-03` OOM killer risk!).

### Issue 2: `SQL0973N` in `PCKCACHESZ` Due to Unparameterized SQL Storm
- **Symptom:** Application bursts fail with `SQL0973N Not enough storage is available in "PCKCACHESZ"` even with 8 GB free RAM!
- **Evidence Collection:**
  ```bash
  db2 "GET DB CFG FOR LABDB" | grep -i PCKCACHESZ
  db2 "SELECT PKG_CACHE_LOOKUPS, PKG_CACHE_INSERTS FROM TABLE(MON_GET_DATABASE(-2))"
  ```
- **Diagnostic Signature:** `PCKCACHESZ` is fixed (not `AUTOMATIC`), and `PKG_CACHE_INSERTS` nearly equals `PKG_CACHE_LOOKUPS` (near-0% cache hit ratio!).
- **Root Cause:** Application builds dynamic SQL strings with hardcoded literals (`WHERE id = 10001`, `10002`, ...) flooding `PCKCACHESZ` with millions of single-use compiled entries.
- **Safe Correction:**
  1. Immediately set `PCKCACHESZ AUTOMATIC` (`IMMEDIATE`) so STMM relieves the `SQL0973N` outage.
  2. Work with developers to convert dynamic SQL to parameterized prepared statements (`WHERE id = ?`).
- **Recheck:** Verify `PKG_CACHE_INSERTS / PKG_CACHE_LOOKUPS` drops below `5%`.
- **Unsafe Fix to Avoid:** Never ignore `PKG_CACHE_INSERTS ≈ PKG_CACHE_LOOKUPS`; compiling every query wastes massive CPU even when `PCKCACHESZ` doesn't throw `SQL0973N`.

### Issue 3: User Jobs Fail with `SQL1218N` (Bufferpool Full) or `SQL0955C` (Sort Memory Exhausted)
- **Symptom:** Concurrent batch/reporting jobs fail with `SQL1218N` ("There are no pages currently available in buffer pool") or `SQL0955C` ("Sort memory cannot be allocated to process the statement").
- **Evidence Collection:**
  ```bash
  db2 "SELECT BP_NAME, NPAGES, PAGESIZE FROM SYSCAT.BUFFERPOOLS"
  db2 "SELECT MEMORY_POOL_TYPE, MEMORY_POOL_USED/1024 AS USED_MB, MEMORY_POOL_HWM/1024 AS HWM_MB FROM TABLE(MON_GET_MEMORY_POOL('DATABASE', -2))"
  db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -iE "SORTHEAP|SHEAPTHRES_SHR|SELF_TUNING_MEM"
  ```
- **Diagnostic Signature:** Bufferpool is fixed at a tiny page count (e.g. `NPAGES = 250`) under high concurrent pinned pages (`SQL1218N`), OR `SORTHEAP` / `SHEAPTHRES_SHR` / `INSTANCE_MEMORY` cannot satisfy a large sort/hash join (`SQL0955C`).
- **Safe Correction:**
  1. For `SQL1218N`, expand the affected bufferpool (`db2 "ALTER BUFFERPOOL <bp> IMMEDIATE SIZE AUTOMATIC"` or raise `NPAGES`) while keeping total `DATABASE_MEMORY` within `INSTANCE_MEMORY`.
  2. For `SQL0955C`, switch `SORTHEAP` / `SHEAPTHRES_SHR` to `AUTOMATIC` under `SELF_TUNING_MEM=ON` (or raise fixed `SHEAPTHRES_SHR` if using `WLM_ADMISSION_CTRL`), and throttle concurrent heavy queries with WLM (`H-07`).
- **Recheck:** Re-run the failing user job and verify zero `SQL1218N`/`SQL0955C` entries in `db2diag.log`.
- **Unsafe Fix to Avoid:** Never set `ALTER BUFFERPOOL` larger than available RAM—always confirm `free -m` and `INSTANCE_MEMORY` headroom first (`A-03`).

---

## 8. Practice

### Guided Lab: Inspect Memory Consumers, Monitor Sort Overflows, and Test Bufferpool Creation

#### Lab Objectives:
1. Query `MON_GET_BUFFERPOOL`, `MON_GET_DATABASE`, and `MON_GET_MEMORY_POOL` for memory health.
2. Verify `SELF_TUNING_MEM`, `SORTHEAP`, `SHEAPTHRES_SHR`, and `PCKCACHESZ` settings.
3. Create and cleanly drop an isolated `BP_TEST` bufferpool.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB
db2 "CONNECT TO LABDB"

# 2. Inspect bufferpools and sort/package cache metrics
db2 "SELECT BP_NAME, POOL_DATA_L_READS, POOL_DATA_P_READS FROM TABLE(MON_GET_BUFFERPOOL('', -2))"
db2 "SELECT TOTAL_SORTS, SORT_OVERFLOWS, PKG_CACHE_LOOKUPS, PKG_CACHE_INSERTS FROM TABLE(MON_GET_DATABASE(-2))"

# 3. Create an isolated 32K bufferpool and verify in SYSCAT.BUFFERPOOLS
db2 "CREATE BUFFERPOOL bp_lab_iso IMMEDIATE SIZE 2000 PAGESIZE 32768"
db2 "SELECT BPNAME, NPAGES, PAGESIZE FROM SYSCAT.BUFFERPOOLS"

# 4. Cleanup
db2 "DROP BUFFERPOOL bp_lab_iso"
db2 "CONNECT RESET"
```

**Expected Result:** Memory metrics report cleanly, `bp_lab_iso` allocates online (`IMMEDIATE`) without reactivation, and drops cleanly.

#### Safe Failure Drill:
- Attempt to drop the system default bufferpool (`db2 "DROP BUFFERPOOL IBMDEFAULTBP"`) and confirm Db2 safely rejects the operation rather than removing default page caching—and verify in `SYSCAT.BUFFERPOOLS` that `IBMDEFAULTBP` remains intact.

#### Cleanup / Reset:
- Confirm `bp_lab_iso` is dropped (`db2 "DROP BUFFERPOOL bp_lab_iso"`), verify `SYSCAT.BUFFERPOOLS` shows only the original pools, and run `db2 "CONNECT RESET"`.

#### Explanation:
- Inspecting `MON_GET_BUFFERPOOL`, `MON_GET_DATABASE` (`SORT_OVERFLOWS`, `PKG_CACHE_*`), and `MON_GET_MEMORY_POOL` exposes memory bottlenecks objectively, while `CREATE BUFFERPOOL ... IMMEDIATE` enables online workload isolation without database reactivation.

---

## 9. Check Understanding

1. **Why can placing both OLTP tables and massive sequential analytical tables into the same `IBMDEFAULTBP` degrade OLTP performance?**  
   *Answer:* A large sequential `TBSCAN` on an analytical table reads millions of pages into the shared bufferpool, evicting hot OLTP index and lookup pages. Isolating analytical tablespaces into a separate bufferpool (or using a Block-Based Area `NUMBLOCKPAGES`) protects OLTP cache residency.

2. **What happens to query execution when `SORTHEAP` or `SHEAPTHRES_SHR` is exhausted?**  
   *Answer:* The sort **overflows (`SORT_OVERFLOWS`)** onto temporary tablespace disk (`TEMPSPACE1`), converting fast RAM operations into high-latency disk writes and reads.

3. **What metric in `MON_GET_DATABASE(-2)` proves your application is suffering from unparameterized literal SQL thrashing the package cache?**  
   *Answer:* Compare `PKG_CACHE_INSERTS` to `PKG_CACHE_LOOKUPS`. If inserts nearly equal lookups (very low cache hit ratio) alongside high `TOTAL_COMPILATIONS`, queries are missing the cache and recompiling constantly.

---

## 10. Look It Up Later

### Memory & Bufferpool Quick Reference:
- [ ] Enable STMM auto pools: `UPDATE DB CFG FOR <DB> USING SELF_TUNING_MEM ON SHEAPTHRES_SHR AUTOMATIC SORTHEAP AUTOMATIC PCKCACHESZ AUTOMATIC IMMEDIATE`.
- [ ] Inspect bufferpools: `SELECT BPNAME, NPAGES, PAGESIZE FROM SYSCAT.BUFFERPOOLS`.
- [ ] Check sort overflows & cache hits: `SELECT TOTAL_SORTS, SORT_OVERFLOWS, PKG_CACHE_LOOKUPS, PKG_CACHE_INSERTS FROM TABLE(MON_GET_DATABASE(-2))`.
- [ ] Create online BP: `CREATE BUFFERPOOL <name> IMMEDIATE SIZE AUTOMATIC PAGESIZE 32768`.
- [ ] Check STMM log: `tail -n 30 ~/sqllib/db2dump/stmm.log`.

### Related Lessons:
- [B-05: Agents, EDUs, Units of Work, and Memory Areas](../02-db2-foundations-architecture/B-05-agents-edus-uow-memory-areas.md)
- [E-06: Db2/OS Observability, Metric Definitions, and Alerts](../05-monitoring-diagnostics/E-06-db2-os-observability-metrics-alerts.md)
- [H-01: Baselines, Workload Measurement, and Time-Spent Model](H-01-baselines-workload-time-spent-isolation.md)

### Authoritative References:
- [IBM Documentation: Modifying buffer pools](https://www.ibm.com/docs/en/db2/12.1?topic=pools-modifying-buffer)
- [IBM Documentation: MON_GET_DATABASE table function](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
