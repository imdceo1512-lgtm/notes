# B-05: Agents, EDUs, Units of Work, and Db2 Memory Areas

```
Lesson ID: B-05
Domain: 02-db2-foundations-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: INSTANCE_MEMORY managed via cgroups/sysv shared memory; STMM dynamic balancing across pools.
  - AIX: Shared memory segments via AIX VMM; Large Page pinning for buffer pools.
  - Windows: Single process memory space (db2sysc.exe); VirtualLock API for buffer pools.
  - DPF / pureScale: In DPF, FCM (Fast Communication Manager) memory buffers inter-partition communication; in pureScale, Cluster Caching Facility (CF) maintains Group Buffer Pool (GBP).
Required Authority: db2inst1 for db2mtrk, db2pd, and MON_GET_MEMORY_POOL; SYSADM for memory CFG updates.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Master the internal Db2 memory hierarchy (`INSTANCE_MEMORY` → `DATABASE_MEMORY` → Individual Pools), system Engine Dispatchable Units (EDUs), and Self-Tuning Memory Manager (STMM) dynamic balancing to prevent out-of-memory heap allocations (`SQL0973N`) and optimize bufferpool hit ratios.

**When to use:** Sizing database RAM during initial setup, troubleshooting out-of-memory errors (`SQL0973N`), resolving sort overflows or lock escalations, or configuring memory bounds for multi-tenant database hosts.

**Safest first step:** Inspect live memory allocations across pools using non-destructive monitoring commands (`db2pd -mempools` and `SELECT * FROM TABLE(MON_GET_MEMORY_POOL(NULL, -2))`) before modifying static configuration parameters.

---

## 2. Learn the Concept

### Db2 Memory Hierarchy & System EDUs

Db2 structures memory into a strict hierarchical tree. At the root, `INSTANCE_MEMORY` sets the ceiling for all RAM consumed by the `db2sysc` process across instance-level shared memory, database shared memory, and application agent private memory.

```mermaid
flowchart TD
    subgraph HostRAM["Host Physical Memory (e.g. 64 GB)"]
        IM["INSTANCE_MEMORY (e.g. 48 GB / AUTOMATIC)"]
    end

    subgraph InstanceShared["Instance Shared Memory (db2sysc)"]
        MON["Monitor Heap (MON_HEAP_SZ)"]
        FCM["FCM Buffers (DPF Interconnect)"]
        Audit["Audit Buffer (AUDIT_BUF_SZ)"]
    end

    subgraph DBShared["Database Shared Memory (DATABASE_MEMORY)"]
        BP["Buffer Pools (IBMDEFAULTBP - 32K/8K/4K)"]
        LockList["Lock List (LOCKLIST / MAXLOCKS)"]
        PackageCache["Package Cache (PCKCACHESZ)"]
        DbHeap["Database Heap (DBHEAP)"]
        SharedSort["Shared Sort Heap (SHEAPTHRES_SHR / SORTHEAP)"]
    end

    subgraph AppPrivate["Agent Private / Application Memory"]
        AgentHeap["Agent Control Heap (APP_CTL_HEAP_SZ)"]
        PrivSort["Private Sort Heap"]
    end

    HostRAM --> IM
    IM --> InstanceShared
    IM --> DBShared
    IM --> AppPrivate
    DBShared --> BP
    DBShared --> LockList
    DBShared --> PackageCache
    DBShared --> SharedSort
```

### Core System EDUs:
- **`db2loggw` (Log Writer):** Flushes transaction log records from the Log Buffer in RAM to disk during commits.
- **`db2loggr` (Log Reader):** Reads archive or active log files during transaction rollbacks, crash recovery, or HADR log shipping.
- **`db2pclnr` (Page Cleaner):** Asynchronously flushes modified "dirty" pages from bufferpools to disk before clean pages are exhausted.
- **`db2pfchr` (Prefetcher):** Asynchronously pre-reads data and index pages from disk into bufferpools ahead of query execution.
- **`db2dlock` (Deadlock Detector):** Scans the lock graph periodically to identify and break cyclic lock deadlocks.

---

## 3. Choose an Approach

| Memory Pool | Recommended Setting | Fixed Alternative | Operational Benefit of Recommended |
|---|---|---|---|
| **`INSTANCE_MEMORY`** | `AUTOMATIC` (80% Host RAM) | Fixed Memory Size (e.g. 16 GB) | Prevents host OOM-killer while allowing STMM to shrink/grow based on OS pressure |
| **`DATABASE_MEMORY`** | `AUTOMATIC` | Fixed Static Limit | Allows dynamic memory transfer between buffer pools, sort heap, and package cache |
| **Buffer Pools** | `AUTOMATIC` (STMM Enabled) | Fixed Page Count | STMM dynamically resizes bufferpools to match OLTP read patterns |
| **`SORTHEAP` & `SHEAPTHRES_SHR`** | `AUTOMATIC` | Fixed Static Size | Prevents memory allocation crashes (`SQL0973N`) by capping total concurrent sort memory |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Instance Startup (db2start) ]
   - INSTANCE_MEMORY ceiling allocated.
   - Instance Shared Memory (MON_HEAP_SZ, Audit, FCM) initialized.
         │
         ▼
[ Phase 2: Database Activation (ACTIVATE DATABASE) ]
   - DATABASE_MEMORY segment allocated.
   - Buffer pools, Lock List, Package Cache, DBHEAP initialized.
   - System EDUs spawned (db2loggw, db2pclnr, db2pfchr, db2dlock).
         │
         ▼
[ Phase 3: Transaction Execution & STMM Tuning ]
   - db2agent processes SQL, acquiring locks and pinning bufferpool pages.
   - STMM evaluates pool hit ratios and dynamically transfers RAM.
         │
         ▼
[ Phase 4: Database Deactivation & Release ]
   - DEACTIVATE DATABASE deallocates DATABASE_MEMORY back to INSTANCE_MEMORY pool.
```

---

## 5. Do the Work

### Branch 1: Inspect Live Memory Pools and Troubleshoot Heap Allocation
*Target:* Db2 CLP on Linux host  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `SYSMON`

#### Step 1: Precheck Active Memory Parameters
```bash
# View DBM Instance Memory setting
db2 "GET DBM CFG" | grep -i INSTANCE_MEMORY

# View Database Memory settings for LABDB
db2 "GET DB CFG FOR LABDB" | grep -E "DATABASE_MEMORY|SELF_TUNING_MEM|SORTHEAP"
```

#### Step 2: Scoped Execution — Query Live Shared Memory Pools
```bash
# Query memory pool allocation via MON_GET_MEMORY_POOL table function
db2 "SELECT MEMORY_SET_TYPE, MEMORY_POOL_TYPE, MEMORY_POOL_USED, MEMORY_POOL_HWM \
     FROM TABLE(MON_GET_MEMORY_POOL(NULL, -2)) \
     ORDER BY MEMORY_POOL_USED DESC"
```

#### Step 3: Expected Result
- Query displays active pools (`BUFFERPOOL`, `LOCKLIST`, `PACKAGE_CACHE`, `DATABASE`) with `MEMORY_POOL_USED` values below `MEMORY_POOL_HWM` (High Water Mark).

#### Step 4: Postcheck Verification — Latch & Thread Memory
```bash
# Run latch-free memory pool dump via db2pd
db2pd -db LABDB -mempools
```

#### Step 5: Rollback / Escalation Boundary
If a heap pool (e.g., `PCKCACHESZ` or `DBHEAP`) is exhausting space, switch it to `AUTOMATIC` dynamically (and capture the prior static value first if rollback is needed):
```bash
# Dynamically set pool to AUTOMATIC to allow STMM management
db2 "UPDATE DB CFG FOR LABDB USING PCKCACHESZ AUTOMATIC IMMEDIATE"
```
**Escalation Boundary:** If setting child heaps to `AUTOMATIC` still yields `SQL0973N` because `DATABASE_MEMORY` or `INSTANCE_MEMORY` is capped, or if host `vmstat` shows swapping (`so > 0`), stop raising Db2 memory limits and escalate to capacity planning/OS engineering before exceeding physical RAM.

---

## 6. Worked Example

### Realistic Scenario: Diagnosing `SQL0973N` Out-Of-Memory Heap Failure
A complex reporting batch query fails with `SQL0973N Not enough storage is available in heap`.

```bash
[db2inst1@db2node01 ~]$ db2 "SELECT * FROM app.complex_report_view"
SQL0973N  Not enough storage is available in "APPLICATION_CONTROL_HEAP" heap to process the statement.  SQLSTATE=57011

[db2inst1@db2node01 ~]$ db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -i APP_CTL_HEAP_SZ
 Application control heap size (4KB)   (APP_CTL_HEAP_SZ) = 128                128

[db2inst1@db2node01 ~]$ db2 "UPDATE DB CFG FOR LABDB USING APP_CTL_HEAP_SZ 1024 IMMEDIATE"
DB20000I  The UPDATE DATABASE CONFIGURATION command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT COUNT(*) FROM app.complex_report_view"

1
--------------------
               45820
```

**Interpretation:**
- `SQL0973N` identified `APPLICATION_CONTROL_HEAP` (`APP_CTL_HEAP_SZ`) as the specific failing memory area.
- `GET DB CFG` showed a tiny fixed limit of 128 pages (512 KB).
- `UPDATE DB CFG ... IMMEDIATE` dynamically expanded the heap to 1024 pages (4 MB) without database reactivation, resolving the query failure.

---

## 7. Diagnose Problems

### Issue 1: `SQL0973N` Out of Storage in Database Heap (`DBHEAP`)
- **Symptom:** Database utility (such as `BACKUP` or `RESTORE`) fails with:
  `SQL0973N Not enough storage is available in "DATABASE_HEAP" heap to process the statement. SQLSTATE=57011`
- **Evidence Collection:**
  ```bash
  db2pd -db LABDB -mempools | grep -i dbh
  ```
- **Diagnostic Signature:** `DBHEAP` memory pool usage equals configured size limit.
- **Root Cause:** `DBHEAP` stores log control structures, container lists, and lock graph metadata. Heavy parallel utilities exhausted the static heap allocation.
- **Safe Correction:**
  1. Set `DBHEAP` to `AUTOMATIC` so STMM manages allocation dynamically:
     ```bash
     db2 "UPDATE DB CFG FOR LABDB USING DBHEAP AUTOMATIC IMMEDIATE"
     ```
- **Recheck:** Re-run utility and monitor `db2pd -mempools`.
- **Unsafe Fix to Avoid:** Do not manually increase `INSTANCE_MEMORY` to extreme values without setting child heaps like `DBHEAP` to `AUTOMATIC`.

### Issue 2: Memory Contention Caused by Oversized Static Bufferpool
- **Symptom:** System begins swapping heavily (`si`/`so` in `vmstat`), and queries suffer severe latency degradation.
- **Evidence Collection:**
  ```bash
  free -m
  db2 "SELECT BP_NAME, NPAGES, PAGESIZE FROM SYSCAT.BUFFERPOOLS"
  ```
- **Diagnostic Signature:** Sum of bufferpool memory exceeds available host physical RAM.
- **Root Cause:** A DBA manually set a fixed bufferpool size larger than physical host RAM, forcing Linux to page bufferpool memory to disk swap space.
- **Safe Correction:**
  1. Reduce fixed bufferpool size or enable `AUTOMATIC`:
     ```bash
     db2 "ALTER BUFFERPOOL IBMDEFAULTBP SIZE AUTOMATIC"
     ```
  2. Verify STMM is active: `db2 "UPDATE DB CFG FOR LABDB USING SELF_TUNING_MEM ON IMMEDIATE"`.
- **Recheck:** Run `vmstat 1 5` and confirm `so` drops to `0`.
- **Unsafe Fix to Avoid:** Never disable STMM (`SELF_TUNING_MEM=OFF`) when using `AUTOMATIC` bufferpool sizes.

---

## 8. Practice

### Guided Lab: Inspect Memory Pools & Monitor Dynamic STMM Balancing

#### Lab Objectives:
1. Inspect DBM and DB memory configurations.
2. Query live memory pool allocations using `MON_GET_MEMORY_POOL`.
3. Test dynamic modification of heap sizes (`APP_CTL_HEAP_SZ`).

#### Step-by-Step Procedure:
```bash
# 1. Source instance profile
. ~/sqllib/db2profile

# 2. Connect and capture baseline APP_CTL_HEAP_SZ
db2 "CONNECT TO LABDB"
OLD_APP_CTL=$(db2 -x "SELECT VALUE FROM SYSIBMADM.DBCFG WHERE NAME='app_ctl_heap_sz'")

# 3. Check DBM Instance Memory setting
db2 "GET DBM CFG" | grep -i INSTANCE_MEMORY

# 4. Query active database memory pools
db2 "SELECT MEMORY_POOL_TYPE, MEMORY_POOL_USED, MEMORY_POOL_HWM \
     FROM TABLE(MON_GET_MEMORY_POOL('DATABASE', -2))"

# 5. Increase APP_CTL_HEAP_SZ dynamically and verify in SHOW DETAIL
db2 "UPDATE DB CFG FOR LABDB USING APP_CTL_HEAP_SZ 2048 IMMEDIATE"
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep APP_CTL_HEAP_SZ

# 6. Safe Failure Drill: Attempt out-of-range value to observe SQL5130N boundary check
db2 "UPDATE DB CFG FOR LABDB USING APP_CTL_HEAP_SZ 0 IMMEDIATE" || echo "Expected SQL5130N out-of-range guard"

# 7. Cleanup / Reset: Restore original APP_CTL_HEAP_SZ, disconnect, and unset temp variable
db2 "UPDATE DB CFG FOR LABDB USING APP_CTL_HEAP_SZ ${OLD_APP_CTL} IMMEDIATE"
db2 "TERMINATE"
unset OLD_APP_CTL
```

**Expected Result:** `MON_GET_MEMORY_POOL` outputs active pools, `APP_CTL_HEAP_SZ` updates immediately without reactivation, the invalid `0` drill is safely rejected (`SQL5130N`), and cleanup restores the baseline setting.

**Explanation:** `MON_GET_MEMORY_POOL` reads live shared-memory consumption without snapshot locks, while Db2 validates heap bounds before applying `IMMEDIATE` updates to prevent misconfiguration from destabilizing `DATABASE_MEMORY`.

---

## 9. Check Understanding

1. **What is the operational function of the `db2pclnr` (Page Cleaner) system EDU?**  
   *Answer:* `db2pclnr` is a background system thread that asynchronously writes modified ("dirty") data and index pages from bufferpools to disk storage before clean pages are depleted. This ensures that client worker agents (`db2agent`) reading new data from disk always find clean bufferpool pages available without having to execute synchronous disk flushes themselves.

2. **How does setting `INSTANCE_MEMORY` to `AUTOMATIC` protect the host operating system?**  
   *Answer:* Setting `INSTANCE_MEMORY` to `AUTOMATIC` instructs Db2 to compute a memory ceiling dynamically (typically 75–80% of physical host RAM), reserving sufficient memory for the Linux kernel and OS services. If OS memory pressure increases, STMM shrinks Db2 memory pools to prevent host swapping and avoid triggering the Linux OOM-killer.

3. **What is the exact cause of error `SQL0973N`?**  
   *Answer:* `SQL0973N` occurs when an internal memory heap (such as `APPLICATION_CONTROL_HEAP`, `DATABASE_HEAP`, or `PACKAGE_CACHE`) reaches its configured maximum static page limit. Setting the specific failing heap parameter to `AUTOMATIC` allows STMM to dynamically allocate pages from `DATABASE_MEMORY` as needed.

---

## 10. Look It Up Later

### Memory Management Quick Reference:
- [ ] DBM Memory Ceiling: `GET DBM CFG` -> `INSTANCE_MEMORY`.
- [ ] DB Memory Allocation: `GET DB CFG` -> `DATABASE_MEMORY`.
- [ ] Query live memory pools: `SELECT * FROM TABLE(MON_GET_MEMORY_POOL(NULL, -2))`.
- [ ] Dump memory pools via CLI: `db2pd -mempools`.
- [ ] Enable STMM: `UPDATE DB CFG FOR <db> USING SELF_TUNING_MEM ON IMMEDIATE`.
- [ ] Set dynamic heap: `UPDATE DB CFG FOR <db> USING <heap_param> AUTOMATIC IMMEDIATE`.

### Related Lessons:
- [A-03: CPU, Memory, Paging, and Db2 EDU Diagnosis](../01-host-linux-readiness/A-03-cpu-memory-paging-edu-diagnosis.md)
- [B-01: Instances, Databases, Members, and Request Path](B-01-instances-databases-members-request-path.md)
- [H-06: Bufferpools, Sort, Package Cache, and Memory Pressure](../08-performance-concurrency-maintenance/H-06-bufferpools-sort-pckcache-memory-pressure.md)

### Authoritative References:
- [IBM Documentation: Configuration parameters summary](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-configuration-summary)
- [IBM Documentation: MON_GET_DATABASE table function](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
