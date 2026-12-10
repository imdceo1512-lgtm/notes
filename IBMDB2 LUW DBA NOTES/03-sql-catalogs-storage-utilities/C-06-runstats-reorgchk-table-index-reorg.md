# C-06: RUNSTATS, REORGCHK, Table REORG, Index REORG, Types, Phases, and Monitoring

```
Lesson ID: C-06
Domain: 03-sql-catalogs-storage-utilities
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Classic (shadow-copy) vs In-place (online) table REORG; column-organized RECLAIM EXTENTS; index REBUILD vs CLEANUP ONLY.
  - AIX / Windows: Identical REORG and RUNSTATS syntax; tempspace allocation for shadow copy.
  - DPF / pureScale: In DPF, REORG executes across partitions; in pureScale, INPLACE REORG allows active concurrent cluster member read/write access.
Required Authority: SYSADM, SYSCTRL, SYSMAINT, or DBADM for REORG and RUNSTATS; CONTROL privilege on target table.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Evaluate table and index fragmentation using `REORGCHK` formulas (`F1`–`F8`), execute Classic/Offline vs In-Place/Online table reorganizations (`REORG TABLE INPLACE`), manage online reorganization state transitions (`PAUSE`, `RESUME`, `STOP`), clean index pseudo-deleted keys, and collect distribution statistics using `RUNSTATS`.

**When to use:** Table row overflows increase I/O reads, index clustering degrades, storage extents need consolidation, or post-bulk `LOAD` data maintenance is required to refresh optimizer catalog statistics.

**Safest first step:** Evaluate fragmentation with `db2 "REORGCHK CURRENT SCHEMA"` and use `INPLACE ALLOW WRITE ACCESS` for 24/7 online tables or Classic `REORG TABLE ... USE <tempspace>` during maintenance windows.

---

## 2. Learn the Concept

### Reorganization Mechanisms & Phases

Over time, frequent `UPDATE` and `DELETE` operations fragment table storage, creating overflow pointer records and pseudo-deleted index keys. Db2 provides two distinct table reorganization algorithms:

```mermaid
flowchart TD
    subgraph ClassicREORG["Classic / Offline REORG (Shadow Copy)"]
        C_Start["Precheck Space (~2x Table Size)"]
        C_Sort["1. SORT Phase: Sort Rows by Index Order (if INDEX specified)"]
        C_Build["2. BUILD Phase: Build Shadow Copy in Table/Tempspace"]
        C_Replace["3. REPLACE Phase: Swap Shadow Copy & Acquire Brief Z Lock"]
        C_IxRebuild["4. INDEX REBUILD Phase: Reconstruct All Indexes"]
    end

    subgraph InplaceREORG["In-Place / Online REORG (INPLACE ALLOW WRITE ACCESS)"]
        I_Start["Precheck Log Space & Latch Limits"]
        I_Fill["1. FILLING Phase: Move Rows Bottom-to-Top Online"]
        I_Control["State Control: PAUSE / RESUME / STOP"]
        I_Trunc["2. TRUNCATE Phase: Reclaim Empty Extents (unless NOTRUNCATE)"]
    end

    C_Start --> C_Sort --> C_Build --> C_Replace --> C_IxRebuild
    I_Start --> I_Fill --> I_Control --> I_Trunc
```

### Critical Reorganization Nuances:
1. **Why REORG?:** Frequent `INSERT`, `UPDATE`, and `DELETE` operations fragment pages (`F1` low page density), create variable-length row overflow pointers (`F2` forcing 2 physical I/Os per row read!), degrade index cluster ratio (`F3`), leave empty leaf pages and pseudo-deleted index keys (`F4`–`F8`), and fail to shrink old compression dictionaries (`COMPRESS YES`).
2. **Classic / Offline Table REORG (`SORT` -> `BUILD` -> `REPLACE` -> `INDEX REBUILD`):**
   - **Mechanism:** Sorts rows (if `INDEX <idx>` given), builds a clean shadow copy using `USE <tempspace>` (or inside the same tablespace if omitted), swaps pointers in `REPLACE` (requires brief Super-Exclusive `Z` lock!), and rebuilds all indexes.
   - **Concurrency:** `ALLOW NO ACCESS` (default when `USE` / `ALLOW READ` not changed) or `ALLOW READ ACCESS`.
   - **LOBs & Compression:** Add **`LONGLOBDATA`** to reorganize LOB/LONG columns too; add **`RESETDICTIONARY`** to build a fresh optimal compression dictionary (or `KEEPDICTIONARY` for speed). For range-partitioned tables, scope to one partition via **`ON DATA PARTITION <part>`**!
   - **Resource Needs:** Requires **~2x table storage space** (`USE <tempspace>` or tablespace). Very fast, minimal transaction logging.
3. **In-Place / Online Table REORG (`INPLACE ALLOW WRITE ACCESS`):**
   - **Mechanism:** Phases **`FILLING`** (moves rows directly inside existing pages bottom-to-top) -> **`TRUNCATE`** (returns tail empty extents to tablespace unless `NOTRUNCATE` is passed).
   - **Concurrency:** Fully online (`ALLOW WRITE ACCESS`). Note: `INPLACE` does **not** support `USE <tempspace>`, `RESETDICTIONARY`, or `LONGLOBDATA`!
   - **Control:** Can be paused (`INPLACE PAUSE`), resumed (`INPLACE RESUME`), or stopped (`INPLACE STOP`). Requires extensive transaction log space.
4. **Index Reorganization Options (`REORG INDEXES ALL FOR TABLE ...`):**
   - **`REBUILD`:** Full index B-tree reconstruction from table data (`ALLOW READ ACCESS` / `ALLOW NO ACCESS` / `ALLOW WRITE ACCESS`).
   - **`CLEANUP ONLY ALL` / `PAGES`:** Fast online cleanup removing pseudo-deleted index keys (`ALL`) or completely empty leaf pages (`PAGES`) without rebuilding the entire tree.

---

## 3. Choose an Approach

| Maintenance Action | Primary Command | Concurrency Level | Logging Impact | Best Suited For |
|---|---|---|---|---|
| **Classic Table REORG** | `REORG TABLE t USE tempspace1` | Read-Only or Restricted | Minimal Logging | Batch maintenance windows with >30% fragmentation and spare temp storage |
| **In-Place Table REORG** | `REORG TABLE t INPLACE ALLOW WRITE` | Full Online Read/Write | Heavy Logging | 24/7 production systems requiring zero downtime |
| **Index Cleanup** | `REORG INDEXES ALL FOR TABLE t CLEANUP ONLY ALL` | Full Online Read/Write | Minimal Logging | High-frequency `DELETE` workloads with accumulated pseudo-deleted keys |
| **Column-Organized Reclaim** | `REORG TABLE t RECLAIM EXTENTS` | Full Online Read/Write | Minimal Logging | Column-organized (BLU) tables requiring online extent consolidation |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Fragmentation Analysis (REORGCHK) ]
   - Execute db2 REORGCHK CURRENT SCHEMA.
   - Evaluate flags F1-F3 (Table fragmentation) and F4-F8 (Index fragmentation).
   - Asterisk (*) in flag column indicates reorganization recommended.
         │
         ▼
[ Phase 2: Execution (In-Place or Classic) ]
   - In-Place: db2 REORG TABLE app.orders INPLACE ALLOW WRITE ACCESS.
   - Monitor progress: SELECT * FROM TABLE(MON_GET_REORG_STATUS(-2)).
         │
         ▼
[ Phase 3: Pause / Resume Control (If Needed) ]
   - If log utilization spikes: db2 REORG TABLE app.orders INPLACE PAUSE.
   - Resume when batch completes: db2 REORG TABLE app.orders INPLACE RESUME.
         │
         ▼
[ Phase 4: Optimizer Statistics Update (RUNSTATS) ]
   - Collect fresh statistics: db2 RUNSTATS ON TABLE app.orders WITH DISTRIBUTION AND DETAILED INDEXES ALL.
```

---

## 5. Do the Work

### Branch 1: REORGCHK Analysis, In-Place Table REORG, Index Cleanup, and RUNSTATS
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM`, `DBADM`, or `CONTROL` on `app.orders`

#### Step 1: Precheck Fragmentation with REORGCHK
```bash
# Evaluate table and index fragmentation
db2 "REORGCHK ON TABLE app.orders"
```

#### Step 2: Scoped Execution — Execute In-Place REORG, Index Cleanup & RUNSTATS
```bash
# 1. Start In-Place Online Table REORG
db2 "REORG TABLE app.orders INPLACE ALLOW WRITE ACCESS NOTRUNCATE"

# 1b. Classic Table REORG with Tempspace, Clustering Index, LOBs & Compression Dictionary Rebuild:
# db2 "REORG TABLE app.orders INDEX app.ix_ord_cust_dt ALLOW READ ACCESS USE TEMPSPACE1 LONGLOBDATA RESETDICTIONARY"
# (For range-partitioned tables, scope cleanly: REORG TABLE app.orders_hist ON DATA PARTITION p202601 ALLOW NO ACCESS)

# 2. Reorganize Indexes (Online Cleanup vs Full Rebuild)
db2 "REORG INDEXES ALL FOR TABLE app.orders ALLOW WRITE ACCESS CLEANUP ONLY ALL"

# 3. Collect Fresh Optimizer Statistics
db2 "RUNSTATS ON TABLE app.orders \
     WITH DISTRIBUTION \
     AND SAMPLED DETAILED INDEXES ALL \
     ALLOW WRITE ACCESS"
```

#### Step 3: Expected Result
- `REORG TABLE INPLACE` initiates asynchronously (`DB20000I`).
- `REORG INDEXES` cleans pseudo-deleted keys (`DB20000I`).
- `RUNSTATS` updates catalog statistics (`DB20000I`).

#### Step 4: Postcheck Verification — Monitor REORG Progress
```bash
# Query MON_GET_REORG_STATUS for active reorganization state
db2 "SELECT TABNAME, REORG_TYPE, REORG_PHASE, REORG_STATUS, REORG_COMPLETION \
     FROM TABLE(MON_GET_REORG_STATUS(-2)) \
     WHERE TABSCHEMA = 'APP'"
```

#### Step 5: Rollback / Escalation Boundary
- **In-Place REORG (`INPLACE`):** Fully logged and safely controllable across phases. If transaction log utilization spikes or an OLTP peak begins, suspend or abort safely:
  ```bash
  # Pause active in-place REORG (can resume later with INPLACE RESUME)
  db2 "REORG TABLE app.orders INPLACE PAUSE"

  # Stop active in-place REORG cleanly (leaves table online and consistent)
  db2 "REORG TABLE app.orders INPLACE STOP"
  ```
- **Classic / Offline REORG:** Cannot be paused or rolled back mid-`REPLACE` once pointer swapping begins. If interrupted during `SORT` or `BUILD`, the original table remains intact; if a failure or corruption occurs during `REPLACE` or `TEMPSPACE` exhaustion strikes, **escalate immediately** to `db2diag.log` analysis and database/tablespace backup restore—never delete or alter container files at the OS level. If `ALLOW READ ACCESS` stalls at `REPLACE` waiting for a `Z` lock, force only the blocking `IS` reader (`FORCE APPLICATION (<reader_handle>)`) rather than killing `db2sysc`.
- **`RUNSTATS`:** Updating statistics does not alter table data, though refreshed cardinalities can shift optimizer access plans. If a plan regresses after `RUNSTATS`, escalate by capturing/restoring prior stats (`db2look -m`) or re-running `RUNSTATS` with `WITH DISTRIBUTION` and appropriate sampling.

---

## 6. Worked Example

### Realistic Scenario: Monitoring and Controlling In-Place Table REORG
We initiate an online reorganization on `app.orders` and monitor its progress via `MON_GET_REORG_STATUS`.

```bash
[db2inst1@db2node01 ~]$ db2 "REORG TABLE app.orders INPLACE ALLOW WRITE ACCESS"
DB20000I  The REORG command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT TABNAME, REORG_TYPE, REORG_PHASE, REORG_STATUS FROM TABLE(MON_GET_REORG_STATUS(-2))"

TABNAME              REORG_TYPE           REORG_PHASE          REORG_STATUS
-------------------- -------------------- -------------------- --------------------
ORDERS               INPLACE              FILLING              STARTED

# Pause REORG during peak OLTP window:
[db2inst1@db2node01 ~]$ db2 "REORG TABLE app.orders INPLACE PAUSE"
DB20000I  The REORG command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT TABNAME, REORG_TYPE, REORG_PHASE, REORG_STATUS FROM TABLE(MON_GET_REORG_STATUS(-2))"

TABNAME              REORG_TYPE           REORG_PHASE          REORG_STATUS
-------------------- -------------------- -------------------- --------------------
ORDERS               INPLACE              FILLING              PAUSED

# Resume REORG after window:
[db2inst1@db2node01 ~]$ db2 "REORG TABLE app.orders INPLACE RESUME"
DB20000I  The REORG command completed successfully.
```

**Interpretation:**
- `MON_GET_REORG_STATUS` confirms the `INPLACE` reorganization entered `FILLING` phase in `STARTED` status.
- `INPLACE PAUSE` safely suspended row movements during peak business hours.
- `INPLACE RESUME` continued the reorganization from its checkpointed location.

---

## 7. Diagnose Problems

### Issue 1: `SQL2219N` Invalid State for REORG PAUSE/RESUME/STOP
- **Symptom:** Executing `REORG TABLE app.orders INPLACE PAUSE` fails with:
  `SQL2219N An operation was requested on a table that is in an invalid state for that operation. Reason code "1". SQLSTATE=55032`
- **Evidence Collection:**
  ```bash
  db2 "SELECT TABNAME, REORG_TYPE, REORG_STATUS FROM TABLE(MON_GET_REORG_STATUS(-2))"
  ```
- **Diagnostic Signature:** `MON_GET_REORG_STATUS` returns zero rows (REORG completed), or `REORG_TYPE` is `CLASSIC`.
- **Root Cause:** Attempted to execute an `INPLACE` pause/resume command on a Classic offline REORG or a completed reorganization.
- **Safe Correction:**
  1. Inspect `MON_GET_REORG_STATUS` to verify active in-place reorganizations.
  2. If reorganization is completed, no control action is required.
- **Recheck:** Confirm status via `MON_GET_REORG_STATUS`.
- **Unsafe Fix to Avoid:** Do not issue `db2stop force` to kill an in-place reorganization.

### Issue 2: Transaction Log Full (`SQL0964C`) During In-Place REORG
- **Symptom:** In-place table reorganization causes transaction log utilization to hit 100%, failing with `SQL0964C Transaction log full`.
- **Evidence Collection:**
  ```bash
  db2 "SELECT TOTAL_LOG_USED, TOTAL_LOG_AVAILABLE FROM TABLE(MON_GET_TRANSACTION_LOG(-2))"
  ```
- **Diagnostic Signature:** `TOTAL_LOG_AVAILABLE` drops to 0 during `INPLACE REORG`.
- **Root Cause:** In-place reorganization logs every individual row movement, generating massive transaction log volume.
- **Safe Correction:**
  1. Immediately pause the in-place REORG:
     ```bash
     db2 "REORG TABLE app.orders INPLACE PAUSE"
     ```
  2. Archive active logs or force long-running uncommitted transactions.
  3. Resume REORG after log space is freed: `db2 "REORG TABLE app.orders INPLACE RESUME"`.
- **Recheck:** Confirm log utilization drops below 50%.
- **Unsafe Fix to Avoid:** Do not use `INPLACE REORG` on tables larger than 100 GB if transaction log file sizes (`LOGFILSIZ` / `LOGPRIMARY`) are small; use Classic offline REORG instead.

### Issue 3: Classic `ALLOW READ ACCESS` REORG Hangs at `REPLACE` Phase (`Z` Lock Wait) or Fails (`SQL2216N` / `TEMPSPACE` Full)
- **Symptom:** A Classic `REORG TABLE ... ALLOW READ ACCESS USE TEMPSPACE1` finishes `BUILD` smoothly, then hangs indefinitely at `REPLACE`, blocking all new readers—or fails mid-run with `SQL2216N` / `SQL0289N` in `TEMPSPACE1`.
- **Evidence Collection:**
  ```bash
  db2 "SELECT TABNAME, REORG_PHASE, REORG_STATUS FROM TABLE(MON_GET_REORG_STATUS(-2))"
  db2 "SELECT HLD_APPLICATION_HANDLE, REQ_APPLICATION_HANDLE, LOCK_MODE_REQUESTED FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))"
  ```
- **Diagnostic Signature:** `REORG` is in `REPLACE` phase waiting for a Super-Exclusive (`Z`) table lock behind an open `SELECT` cursor (`IS` lock), OR `TEMPSPACE1` hit 100%.
- **Root Cause:** `ALLOW READ ACCESS` permits readers during `SORT`/`BUILD`, but **must** acquire a brief `Z` lock during `REPLACE` to swap pointers; one long-running uncommitted report stalls the `REPLACE` swap and queues every subsequent query behind the `Z` lock request!
- **Safe Correction:**
  1. Identify the old reader holding `IS` via `MON_GET_LOCKWAITS` and commit or `FORCE APPLICATION (<reader_handle>)` so `REPLACE` completes immediately.
  2. For `SQL0289N` in `TEMPSPACE1`, ensure `TEMPSPACE` has `>= 1.5x` table size before Classic REORG (`I-06`).
- **Recheck:** Verify `MON_GET_REORG_STATUS` shows `COMPLETED` and `SYSCAT.TABLES.STATUS = 'N'`.
- **Unsafe Fix to Avoid:** Never run `kill -9` on `db2sysc` when `REORG` waits at `REPLACE`—clearing the single blocking `IS` reader lets `REPLACE` finish in milliseconds!

---

## 8. Practice

### Guided Lab: Execute In-Place Table REORG, Monitor Progress, and Collect RUNSTATS

#### Lab Objectives:
1. Run `REORGCHK` to evaluate table fragmentation.
2. Initiate an online `INPLACE` table reorganization and monitor state transitions.
3. Collect distribution statistics using `RUNSTATS`.

#### Step-by-Step Procedure:
```bash
# 1. Connect to database
db2 "CONNECT TO LABDB"

# 2. Check fragmentation
db2 "REORGCHK ON TABLE app.orders"

# 3. Start In-Place REORG
db2 "REORG TABLE app.orders INPLACE ALLOW WRITE ACCESS"

# 4. Monitor REORG status
db2 "SELECT TABNAME, REORG_TYPE, REORG_PHASE, REORG_STATUS FROM TABLE(MON_GET_REORG_STATUS(-2))"

# 5. Safe Failure Drill: Issue INPLACE PAUSE when no REORG is active to observe SQL2219N rc=1
db2 "REORG TABLE app.orders INPLACE PAUSE" || echo "Expected SQL2219N rc=1 when no INPLACE REORG is active"

# 6. Execute online index cleanup
db2 "REORG INDEXES ALL FOR TABLE app.orders ALLOW WRITE ACCESS CLEANUP ONLY ALL"

# 7. Refresh statistics
db2 "RUNSTATS ON TABLE app.orders WITH DISTRIBUTION AND SAMPLED DETAILED INDEXES ALL ALLOW WRITE ACCESS"

# 8. Check updated catalog statistics timestamp
db2 "SELECT TABNAME, STATS_TIME FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"

# 9. Cleanup / Reset: Confirm no REORG remains paused/active and terminate CLP
db2 "SELECT TABNAME, REORG_STATUS FROM TABLE(MON_GET_REORG_STATUS(-2)) WHERE TABSCHEMA='APP'"
db2 "TERMINATE"
```

**Expected Result:** In-place REORG completes cleanly, issuing `INPLACE PAUSE` after completion safely reports `SQL2219N rc=1`, index cleanup runs online, and `SYSCAT.TABLES.STATS_TIME` updates.

**Explanation:** `INPLACE` REORG allows non-blocking `PAUSE`/`RESUME`/`STOP` lifecycle control and logs row moves, whereas `RUNSTATS` updates `SYSCAT` statistics afterward so the optimizer accurately prices access paths against the compacted table and indexes.

---

## 9. Check Understanding

1. **What is the operational difference between Classic (Offline) REORG and In-Place (Online) REORG regarding resource requirements?**  
   *Answer:* Classic REORG builds a complete shadow copy of the table in temporary tablespace (`USE tempspace1`), requiring **~2x table storage space** but minimal transaction logging. In-Place REORG moves rows directly within existing pages without needing extra temporary disk space, but generates **heavy transaction logging** for every individual row movement.

2. **What do flags `F1`–`F3` in `REORGCHK` represent?**  
   *Answer:* `F1` evaluates Table Page Utilization Percentage (rows vs empty page space); `F2` evaluates Data Row Overflow Percentage (pointer records caused by expanding `VARCHAR` updates); `F3` evaluates Page Space Percentage. An asterisk (`*`) in any formula column indicates that table reorganization is recommended.

3. **Why must `RUNSTATS` be executed immediately after completing a table or index reorganization?**  
   *Answer:* Reorganization alters physical page clustering, row locations, and index leaf page counts. If `RUNSTATS` is not executed, the Db2 query optimizer continues using stale pre-reorganization statistics, potentially picking suboptimal access plans.

---

## 10. Look It Up Later

### REORG & RUNSTATS Quick Reference:
- [ ] Evaluate fragmentation: `REORGCHK ON TABLE <schema>.<table>`.
- [ ] Classic REORG: `REORG TABLE <schema>.<table> USE <tempspace> ALLOW READ ACCESS`.
- [ ] In-Place REORG: `REORG TABLE <schema>.<table> INPLACE ALLOW WRITE ACCESS`.
- [ ] Pause In-Place: `REORG TABLE <schema>.<table> INPLACE PAUSE`.
- [ ] Resume In-Place: `REORG TABLE <schema>.<table> INPLACE RESUME`.
- [ ] Index Cleanup: `REORG INDEXES ALL FOR TABLE <schema>.<table> ALLOW WRITE ACCESS CLEANUP ONLY ALL`.
- [ ] Monitor REORG: `SELECT * FROM TABLE(MON_GET_REORG_STATUS(-2))`.
- [ ] Collect Stats: `RUNSTATS ON TABLE <schema>.<table> WITH DISTRIBUTION AND SAMPLED DETAILED INDEXES ALL ALLOW WRITE ACCESS`.

### Related Lessons:
- [C-02: Schemas, Tables, Types, Indexes, and Constraints](C-02-schemas-tables-types-indexes-constraints.md)
- [C-04: Tablespaces, Storage Groups, and Space Reclamation](C-04-tablespaces-stogroups-autoresize-reclaim.md)
- [H-03: Statistics, Cardinality, Skew, and Optimizer Rebind](../08-performance-concurrency-maintenance/H-03-statistics-cardinality-skew-reopt-rebind.md)

### Authoritative References:
- [IBM Documentation: REORG TABLE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-reorg-table)
- [IBM Documentation: REORG INDEX/INDEXES command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-reorg-index-indexes)
- [IBM Documentation: Collecting catalog statistics (RUNSTATS)](https://www.ibm.com/docs/en/db2/12.1?topic=statistics-collecting-catalog)
- [IBM Documentation: Monitoring table reorganization (MON_GET_REORG_STATUS)](https://www.ibm.com/docs/en/db2/12.1?topic=tables-monitoring-table-reorganization)
