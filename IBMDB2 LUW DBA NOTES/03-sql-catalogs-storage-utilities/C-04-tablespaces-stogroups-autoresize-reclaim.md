# C-04: Tablespaces, Storage Groups, Containers, AUTORESIZE, and Space Reclamation

```
Lesson ID: C-04
Domain: 03-sql-catalogs-storage-utilities
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Automatic Storage managed paths on XFS/ext4; AUTORESIZE with dynamic extent allocation.
  - AIX: Automatic Storage on JFS2 mounts; container balancing across hdisks.
  - Windows: Drive-letter storage paths (e.g. D:\db2data, E:\db2data).
  - DPF / pureScale: In DPF, tablespaces are assigned to Database Partition Groups (DBPG); containers scale across storage paths on each partition. In pureScale, tablespaces reside on shared GPFS storage.
Required Authority: SYSADM or SYSCTRL for CREATE/ALTER STOGROUP; DBADM for CREATE/ALTER TABLESPACE.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Manage physical database storage using Automatic Storage Groups (`STOGROUP`), configure tablespace container auto-extension (`AUTORESIZE YES`), monitor extent allocation, and reclaim unallocated filesystem space by lowering the High Water Mark (`LOWER HIGH WATER MARK` + `REDUCE MAX`).

**When to use:** Adding storage capacity to a database, resolving tablespace full errors (`SQL0289N`), shrinking tablespaces after bulk data deletes, or converting legacy DMS containers to Automatic Storage.

**Safest first step:** Inspect current tablespace utilization, container paths, and high water mark state using `db2 "LIST TABLESPACES SHOW DETAIL"` or `SELECT * FROM TABLE(MON_GET_TABLESPACE('', -2))`.

---

## 2. Learn the Concept

### Automatic Storage Architecture & Extent Reclamation

In Db2 12.1, **Storage Groups (`STOGROUP`)** manage physical storage paths. **Tablespaces** allocated within a storage group automatically create container files across all defined paths, growing dynamically via `AUTORESIZE`.

```mermaid
flowchart TD
    subgraph StorageGroup["Storage Group (sg_data)"]
        Path1["/fs1/data (500 GB)"]
        Path2["/fs2/data (500 GB)"]
    end

    subgraph Tablespace["Tablespace (USERSPACE1) - Pagesize 32K"]
        Container1["Container 0 (/fs1/data/.../C0000000.TMP)"]
        Container2["Container 1 (/fs2/data/.../C0000001.TMP)"]
    end

    subgraph ExtentMap["Extent Map & High Water Mark (HWM)"]
        Allocated["Allocated Extents (Pages 0 - 50,000)"]
        HWM["High Water Mark (HWM Page 50,000)"]
        Freed["Deleted Data Extents (Pages 10,000 - 30,000)"]
        FreeEnd["Free Space Above HWM (Pages 50,001 - 100,000)"]
    end

    StorageGroup --> Path1
    StorageGroup --> Path2
    Path1 --> Container1
    Path2 --> Container2
    Tablespace --> ExtentMap
```

### Critical Storage Mechanisms:
1. **Extent Size, Prefetch & Caching (`EXTENTSIZE`, `PREFETCHSIZE`, `NO FILE SYSTEM CACHING`):** A **Page** (`4K`, `8K`, `16K`, or `32K`) is the unit of I/O. **`EXTENTSIZE`** (e.g., `32` pages) controls how many pages are written to one container before striping to the next (`EXTENTSIZE` should match underlying RAID stripe size). **`PREFETCHSIZE AUTOMATIC`** scales read-ahead dynamically across storage paths (`db2pfchr` EDUs). On Linux XFS/SANs, **`NO FILE SYSTEM CACHING`** (Direct I/O, default for SMS/DMS/Automatic Storage data tablespaces) prevents OS double-buffering; only enable `FILE SYSTEM CACHING` on `TEMPSPACE` if explicitly benchmarked.
2. **Multi-Tier Storage Groups (`DATA TAG`):** Enterprises separate hot NVMe storage (`CREATE STOGROUP sg_nvme ON '/nvme1' DATA TAG 1`) from cold SAS/archive storage (`CREATE STOGROUP sg_cold ON '/sas1' DATA TAG 3`) and bind hot vs cold tablespaces (`USING STOGROUP sg_nvme`) so WLM and architects can govern tier placement cleanly!
3. **High Water Mark (HWM):** The highest page number ever allocated in a tablespace. Even if 80% of rows in a table are deleted, disk space **cannot be returned to the OS** if a single active extent resides at the HWM!
4. **Extent Reclamation Workflow:**
   - **Step 1:** Reorganize or move tables/indexes holding extents at the top of the tablespace.
   - **Step 2:** Lower High Water Mark: `ALTER TABLESPACE <ts> LOWER HIGH WATER MARK`.
   - **Step 3:** Release free extents back to the OS: `ALTER TABLESPACE <ts> REDUCE MAX`.

---

## 3. Choose an Approach

| Management Type | Recommended Choice | Obsolete Choice | Why Choose Recommended |
|---|---|---|---|
| **Storage Management** | **Automatic Storage** (`MANAGED BY AUTOMATIC STORAGE`) | DMS (`MANAGED BY DATABASE`) / SMS | Db2 automatically balances containers, manages extension, and handles path additions |
| **Tablespace Type** | **LARGE Tablespace** | REGULAR Tablespace | LARGE tablespaces support up to 16,384 million pages (~512 TB) per tablespace and row-level locks |
| **Auto-Extension** | `AUTORESIZE YES MAXSIZE NONE` | `AUTORESIZE NO` | Prevents transaction failures when data loads spike unpredictably |
| **Space Reclamation** | `LOWER HIGH WATER MARK` + `REDUCE MAX` | Drop & Re-create | Reclaims OS disk space online without table downtime or application interruption |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Storage Group & Tablespace Provisioning ]
   - Create Storage Group: CREATE STOGROUP sg_app ON '/db2data1', '/db2data2'.
   - Create Tablespace: CREATE TABLESPACE ts_app IN sg_app PAGESIZE 32K AUTORESIZE YES.
         │
         ▼
[ Phase 2: Monitoring Space & Extension ]
   - Monitor TBSP_UTILIZATION via MON_GET_TABLESPACE.
   - Db2 automatically extends containers when free space drops below threshold.
         │
         ▼
[ Phase 3: Bulk Purge & HWM Analysis ]
   - Bulk data deletion leaves empty extents below HWM.
   - Inspect HWM: MON_GET_TABLESPACE reports TBSP_FREE_PAGES and TBSP_USING_PAGES.
         │
         ▼
[ Phase 4: Online Space Reclamation ]
   - Lower High Water Mark: ALTER TABLESPACE ts_app LOWER HIGH WATER MARK.
   - Truncate containers: ALTER TABLESPACE ts_app REDUCE MAX.
   - Verify OS filesystem space returned via df -h.
```

---

## 5. Do the Work

### Branch 1: Storage Group Creation, Tablespace Provisioning, and Extent Reclamation
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `DBADM`

#### Step 1: Precheck Active Storage Groups and Filesystem Capacity
```bash
# Check existing storage groups
db2 "SELECT STOGROUPNAME, SGID FROM SYSCAT.STOGROUPS"

# Check free space on storage paths
df -h /db2data
```

#### Step 2: Scoped Execution — Create STOGROUP, Tablespace & Perform Reclamation
```bash
# 1. Create a new Storage Group
db2 "CREATE STOGROUP sg_fast ON '/db2data'"

# 2. Create a LARGE Automatic Storage Tablespace
db2 "CREATE LARGE TABLESPACE ts_sales \
     PAGESIZE 32K \
     MANAGED BY AUTOMATIC STORAGE \
     USING STOGROUP sg_fast \
     INITIALSIZE 100M \
     INCREASESIZE 50M \
     AUTORESIZE YES \
     MAXSIZE NONE"

# 3. Lower High Water Mark for extent movement
db2 "ALTER TABLESPACE ts_sales LOWER HIGH WATER MARK"

# 4. Truncate containers to return free space to Linux filesystem
db2 "ALTER TABLESPACE ts_sales REDUCE MAX"
```

#### Step 3: Expected Result
- Storage group and tablespace created cleanly (`DB20000I`).
- Extent movement lowers HWM, and `REDUCE MAX` returns unallocated pages to the OS.

#### Step 4: Postcheck Verification — Inspect Container Utilization
```bash
# Query MON_GET_TABLESPACE for metrics
db2 "SELECT TBSP_NAME, TBSP_TOTAL_PAGES, TBSP_USED_PAGES, TBSP_FREE_PAGES \
     FROM TABLE(MON_GET_TABLESPACE('TS_SALES', -2))"
```

#### Step 5: Rollback / Escalation Boundary & Online Table Relocation (`SYSPROC.ADMIN_MOVE_TABLE`)
To move a live OLTP table cleanly from `USERSPACE1` to `ts_sales` (or convert to `COMPRESS YES ADAPTIVE` / range-partitioned) **with zero downtime**, use **`SYSPROC.ADMIN_MOVE_TABLE`** (`INIT` -> `COPY` -> `REPLAY` -> `SWAP`):
```bash
# Move app.orders online into ts_sales (or use 'MOVE' for automated 4-phase execution)
db2 "CALL SYSPROC.ADMIN_MOVE_TABLE('APP', 'ORDERS', 'TS_SALES', 'TS_SALES', 'TS_SALES', '', '', '', '', '', 'MOVE')"

# Inspect move status in SYSTOOLS.ADMIN_MOVE_TABLE
db2 "SELECT KEY, VALUE FROM SYSTOOLS.ADMIN_MOVE_TABLE WHERE TABNAME='ORDERS'"
```
If the scratch tablespace itself must be removed:
```bash
db2 "DROP TABLESPACE ts_sales"
db2 "DROP STOGROUP sg_fast"
```

**Rollback / Escalation Boundary:**
- **`LOWER HIGH WATER MARK` / `REDUCE MAX`:** Container truncation via `REDUCE MAX` physically returns extents to the OS immediately (reversing it requires `AUTORESIZE` growth or `ALTER TABLESPACE ... EXTEND`). If `REDUCE MAX` fails with `SQL1544N` because an extent is pinned at the HWM, do **not** truncate container files at the OS level; escalate to `db2pd -tablespaces -hwm` and `REORG TABLE` / `REORG INDEXES` on the blocking object.
- **`DROP TABLESPACE` / `DROP STOGROUP`:** `DROP TABLESPACE` is **irreversible** without a database/tablespace backup restore and fails (`SQL0282N`) if dependent tables remain inside it. Never drop `SYSCATSPACE` or the sole temporary tablespace, and verify backups before dropping any non-scratch tablespace.
- **`ADMIN_MOVE_TABLE`:** If a move stalls before `SWAP`, run `'CANCEL'` safely to clean up staging objects; once `'SWAP'` completes, the swap is permanent.

---

## 6. Worked Example

### Realistic Scenario: Resolving High Water Mark Barrier to Shrink Tablespace
After purging 5 million historical log records from `app.audit_log`, filesystem space remains 90% full because an index extent resides at the top of tablespace `USERSPACE1`.

```bash
[db2inst1@db2node01 ~]$ db2 "SELECT TBSP_NAME, TBSP_TOTAL_PAGES, TBSP_USED_PAGES, TBSP_PAGE_TOP FROM TABLE(MON_GET_TABLESPACE('USERSPACE1', -2))"

TBSP_NAME            TBSP_TOTAL_PAGES     TBSP_USED_PAGES      TBSP_PAGE_TOP
-------------------- -------------------- -------------------- --------------------
USERSPACE1                         100000                20000                98500

# (Used pages = 20,000 (~80% free!), but HWM (TBSP_PAGE_TOP) = 98,500!)

[db2inst1@db2node01 ~]$ db2 "ALTER TABLESPACE USERSPACE1 LOWER HIGH WATER MARK"
DB20000I  The ALTER TABLESPACE command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT TBSP_NAME, TBSP_TOTAL_PAGES, TBSP_USED_PAGES, TBSP_PAGE_TOP FROM TABLE(MON_GET_TABLESPACE('USERSPACE1', -2))"

TBSP_NAME            TBSP_TOTAL_PAGES     TBSP_USED_PAGES      TBSP_PAGE_TOP
-------------------- -------------------- -------------------- --------------------
USERSPACE1                         100000                20000                20050  <-- HWM Lowered!

[db2inst1@db2node01 ~]$ db2 "ALTER TABLESPACE USERSPACE1 REDUCE MAX"
DB20000I  The ALTER TABLESPACE command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT TBSP_NAME, TBSP_TOTAL_PAGES, TBSP_USED_PAGES, TBSP_PAGE_TOP FROM TABLE(MON_GET_TABLESPACE('USERSPACE1', -2))"

TBSP_NAME            TBSP_TOTAL_PAGES     TBSP_USED_PAGES      TBSP_PAGE_TOP
-------------------- -------------------- -------------------- --------------------
USERSPACE1                          20100                20000                20050  <-- 79,900 pages returned to OS!
```

**Interpretation:**
- `TBSP_USED_PAGES` was 20,000, but `TBSP_PAGE_TOP` (HWM) was locked at 98,500.
- Running `LOWER HIGH WATER MARK` moved extents at the top of the tablespace into lower empty pages, shifting HWM down to 20,050.
- Running `REDUCE MAX` truncated the underlying container files, returning ~2.5 GB of storage to the Linux filesystem.

---

## 7. Diagnose Problems

### Issue 1: `SQL0289N` Unable to Allocate New Pages in Tablespace
- **Symptom:** Application inserts fail with:
  `SQL0289N Unable to allocate new pages in table space "USERSPACE1". SQLSTATE=57011`
- **Evidence Collection:**
  ```bash
  df -h /db2data
  db2 "SELECT TBSP_NAME, TBSP_TOTAL_PAGES, TBSP_MAX_SIZE, TBSP_AUTO_RESIZE_ENABLED FROM TABLE(MON_GET_TABLESPACE('USERSPACE1', -2))"
  ```
- **Diagnostic Signature:** `TBSP_TOTAL_PAGES` equals `TBSP_MAX_SIZE`, or the underlying OS filesystem is 100% full.
- **Root Cause:** The tablespace hit its configured `MAXSIZE` cap, or the underlying OS disk volume exhausted available space.
- **Safe Correction:**
  1. If filesystem is full: Extend Linux LVM logical volume (`lvextend -L +50G` and `xfs_growfs`).
  2. If `MAXSIZE` capped: Set `MAXSIZE NONE` to allow unlimited auto-extension:
     ```bash
     db2 "ALTER TABLESPACE USERSPACE1 MAXSIZE NONE"
     ```
  3. Add a new storage path to the storage group if current disk is full:
     ```bash
     db2 "ALTER STOGROUP IBMSTOGROUP ADD '/db2data2'"
     db2 "ALTER TABLESPACE USERSPACE1 REBALANCE"
     ```
- **Recheck:** Confirm inserts complete cleanly.
- **Unsafe Fix to Avoid:** Do not attempt `DROP TABLESPACE` while applications are active.

### Issue 2: `SQL1544N` Cannot Reduce Tablespace Container Size
- **Symptom:** Executing `ALTER TABLESPACE ... REDUCE` fails with:
  `SQL1544N The table space "USERSPACE1" cannot be reduced because the high water mark cannot be lowered. SQLSTATE=55039`
- **Evidence Collection:**
  ```bash
  db2 "SELECT TBSP_NAME, TBSP_USING_PAGES, TBSP_PAGE_TOP FROM TABLE(MON_GET_TABLESPACE('USERSPACE1', -2))"
  ```
- **Diagnostic Signature:** `TBSP_PAGE_TOP` (HWM) is equal to `TBSP_TOTAL_PAGES`.
- **Root Cause:** A table, index, or LOB extent is locked at the very top of the tablespace container, blocking reduction.
- **Safe Correction:**
  1. Execute explicit HWM lowering:
     ```bash
     db2 "ALTER TABLESPACE USERSPACE1 LOWER HIGH WATER MARK"
     ```
  2. If HWM fails to move, identify the table owning the top extent using `db2pd -tablespaces -hwm` and execute `REORG TABLE <table>` or `REORG INDEXES ALL FOR TABLE <table>`.
  3. Re-issue `ALTER TABLESPACE USERSPACE1 REDUCE MAX`.
- **Recheck:** Verify container reduction in `MON_GET_TABLESPACE`.
- **Unsafe Fix to Avoid:** Do not attempt to manually edit or truncate container files at the OS level.

---

## 8. Practice

### Guided Lab: Build Storage Group, Create Tablespace, and Execute Extent Reclamation

#### Lab Objectives:
1. Create a custom storage group and automatic storage tablespace.
2. Populate data, perform bulk purge, and observe High Water Mark behavior.
3. Lower HWM and reclaim filesystem space using `REDUCE MAX`.

#### Step-by-Step Procedure:
```bash
# 1. Connect to database
db2 "CONNECT TO LABDB"

# 2. Create Storage Group & Tablespace
db2 "CREATE STOGROUP sg_lab ON '/db2data'"
db2 "CREATE LARGE TABLESPACE ts_lab IN sg_lab PAGESIZE 32K AUTORESIZE YES"

# 3. Create test table and insert data
db2 "CREATE TABLE app.lab_data (id INT, data CHAR(250)) IN ts_lab"
db2 +c "INSERT INTO app.lab_data WITH temp(n) AS (VALUES(1) UNION ALL SELECT n+1 FROM temp WHERE n<10000) SELECT n, 'test' FROM temp"
db2 "COMMIT"

# 4. Check initial HWM
db2 "SELECT TBSP_NAME, TBSP_TOTAL_PAGES, TBSP_PAGE_TOP FROM TABLE(MON_GET_TABLESPACE('TS_LAB', -2))"

# 5. Safe Failure Drill: Delete rows and attempt REDUCE MAX before lowering HWM
db2 "DELETE FROM app.lab_data"
db2 "COMMIT"
db2 "ALTER TABLESPACE ts_lab REDUCE MAX" || echo "Observe zero reduction or SQL1544N while HWM remains high"

# 6. Lower HWM and reclaim space with REDUCE MAX
db2 "ALTER TABLESPACE ts_lab LOWER HIGH WATER MARK"
db2 "ALTER TABLESPACE ts_lab REDUCE MAX"

# 7. Verify reclaimed pages
db2 "SELECT TBSP_NAME, TBSP_TOTAL_PAGES, TBSP_PAGE_TOP FROM TABLE(MON_GET_TABLESPACE('TS_LAB', -2))"

# 8. Cleanup / Reset: Drop lab table, tablespace, and storage group
db2 "DROP TABLE app.lab_data"
db2 "DROP TABLESPACE ts_lab"
db2 "DROP STOGROUP sg_lab"
db2 "TERMINATE"
```

**Expected Result:** Running `REDUCE MAX` before lowering HWM cannot reclaim pages locked below `TBSP_PAGE_TOP`; `LOWER HIGH WATER MARK` followed by `REDUCE MAX` shrinks `TBSP_TOTAL_PAGES`, and cleanup removes all lab storage objects.

**Explanation:** `DELETE` frees pages inside extents without lowering the High Water Mark (`TBSP_PAGE_TOP`). `LOWER HIGH WATER MARK` compacts upper extents downward so `REDUCE MAX` can safely truncate the physical container files.

---

## 9. Check Understanding

1. **What is the structural relationship between a Storage Group (`STOGROUP`) and a Tablespace in Db2 Automatic Storage?**  
   *Answer:* A Storage Group defines one or more physical storage paths (directory mounts). A Tablespace assigned to that Storage Group automatically allocates container files across **all** defined paths, balancing extents evenly across storage devices and auto-extending container files via `AUTORESIZE`.

2. **Why does deleting 90% of rows from a table fail to return disk space to the Linux filesystem automatically?**  
   *Answer:* Row deletion frees individual data pages within extents, but the overall container file size on disk remains fixed at the High Water Mark (HWM). To return disk space to the OS, extents allocated at the top of the tablespace must be relocated downward (`LOWER HIGH WATER MARK`), followed by explicit container truncation (`REDUCE MAX`).

3. **What is the difference between `AUTORESIZE YES INCREASESIZE 50M` and `MAXSIZE NONE`?**  
   *Answer:* `INCREASESIZE 50M` specifies the delta size added to container files each time the tablespace requires additional space. `MAXSIZE NONE` specifies that there is no artificial upper limit on tablespace growth, allowing the tablespace to grow dynamically until the underlying OS filesystem is full.

---

## 10. Look It Up Later

### Tablespace & Reclamation Quick Reference:
- [ ] Create stogroup: `CREATE STOGROUP <sg_name> ON '<path1>', '<path2>'`.
- [ ] Create tablespace: `CREATE LARGE TABLESPACE <ts_name> IN <sg_name> PAGESIZE 32K AUTORESIZE YES`.
- [ ] Add path to stogroup: `ALTER STOGROUP <sg_name> ADD '<path3>'`.
- [ ] Rebalance containers: `ALTER TABLESPACE <ts_name> REBALANCE`.
- [ ] Check HWM: `SELECT TBSP_NAME, TBSP_PAGE_TOP FROM TABLE(MON_GET_TABLESPACE('<name>', -2))`.
- [ ] Lower HWM: `ALTER TABLESPACE <ts_name> LOWER HIGH WATER MARK`.
- [ ] Reduce containers: `ALTER TABLESPACE <ts_name> REDUCE MAX`.

### Related Lessons:
- [A-04: Storage, Filesystems, and I/O Diagnosis](../01-host-linux-readiness/A-04-storage-filesystems-multipath-io.md)
- [C-02: Schemas, Tables, Types, Indexes, and Constraints](C-02-schemas-tables-types-indexes-constraints.md)
- [C-06: RUNSTATS, REORGCHK, Table and Index REORG](C-06-runstats-reorgchk-table-index-reorg.md)

### Authoritative References:
- [IBM Documentation: CREATE TABLESPACE statement](https://www.ibm.com/docs/en/db2/12.1?topic=statements-create-tablespace)
- [IBM Documentation: MON_GET_TABLESPACE table function](https://www.ibm.com/docs/en/db2/12.1?topic=functions-mon-get-tablespace)
