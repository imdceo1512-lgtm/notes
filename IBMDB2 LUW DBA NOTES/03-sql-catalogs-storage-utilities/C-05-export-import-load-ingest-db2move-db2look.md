# C-05: EXPORT, IMPORT, LOAD, INGEST, db2move, and db2look

```
Lesson ID: C-05
Domain: 03-sql-catalogs-storage-utilities
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: High-speed data movement utilities; IXF (Integrated Exchange Format) vs DEL (Delimited ASCII); LOAD copy locations.
  - AIX / Windows: Identical utility syntax and file format support; Windows pathing syntax for COPY YES locations.
  - DPF / pureScale: In DPF, LOAD executes in parallel across data partitions using partition dispatchers; INGEST pipelines multi-node streams.
Required Authority: SYSADM, DBADM, or explicit DATAACCESS / DATAINSERT / SELECT privileges on target objects.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Master the six core Db2 data movement and schema extraction tools (`EXPORT`, `IMPORT`, `LOAD`, `INGEST`, `db2move`, and `db2look`), select the correct utility based on logging, speed, and concurrency constraints, and recover from utility pending states (`Load Pending` and `Check Pending`).

**When to use:** Moving data between environments, performing bulk data loads, continuous real-time stream ingestion, migrating schemas, or extracting DDL definitions.

**Safest first step:** Choose `LOAD ... COPY YES` for bulk loading high-volume data into production archive-logged databases, or `INGEST` when concurrent client applications must insert/update tables simultaneously.

---

## 2. Learn the Concept

### Data Movement Utility Comparison & Workflow

Db2 provides multiple utilities for data movement, each engineered for distinct operational requirements:

```mermaid
flowchart TD
    subgraph InputData["Input Data Source (IXF / DEL / CSV File)"]
        Source["Bulk Data File"]
    end

    subgraph DecisionTree["Db2 Utility Selection"]
        Ut_IMPORT["IMPORT Utility (SQL Engine)"]
        Ut_LOAD["LOAD Utility (Direct-Page Engine)"]
        Ut_INGEST["INGEST Utility (Concurrent Parallel DML)"]
    end

    subgraph EngineImpact["Db2 Engine & Logging Impact"]
        Imp_Log["Full Transaction Logging\nTriggers Fire\nSlower Rate (~10k r/s)"]
        Load_NoLog["Bypasses Transaction Logging\nDirect Disk Page Writes\nTriggers Disabled\nFastest Rate (~500k r/s)"]
        Ing_Par["Parallel Stream Processing\nFine-Grained Commits\nZero Lock Interference\nActive Table Writes"]
    end

    Source --> DecisionTree
    DecisionTree -->|Low Volume / Triggers Needed| Ut_IMPORT
    DecisionTree -->|Bulk Volume / Speed Critical| Ut_LOAD
    DecisionTree -->|24/7 High Concurrency Stream| Ut_INGEST

    Ut_IMPORT --> Imp_Log
    Ut_LOAD --> Load_NoLog
    Ut_INGEST --> Ing_Par
```

### Core Utility Semantics:
1. **`EXPORT`:** Extracts table data or complex SQL query results into binary `IXF` or delimited ASCII `DEL` files.
2. **`IMPORT`:** Inserts data row-by-row through the standard SQL engine. Generates full transaction log records, fires triggers, enforces constraints, and supports `COMMITCOUNT`.
3. **`LOAD`:** High-speed bulk loader. Bypasses the SQL engine, formats raw 32K data pages in RAM, and writes them directly to disk containers. **Does not log individual row inserts.** Leaves tables in `Set Integrity Pending` and requires `COPY YES` in archive-logged databases to prevent `Backup Pending` states.
4. **`INGEST`:** Continuous, high-speed parallel streaming utility. Executes concurrent SQL DML (`INSERT`, `UPDATE`, `MERGE`, `DELETE`) without locking the table or interrupting active client applications.
5. **`db2move`:** Schema-level mass movement tool. Automates `EXPORT`, `IMPORT`, or `LOAD` across all tables in a schema.
6. **`db2look`:** DDL extraction utility. Generates complete SQL DDL scripts for tables, indexes, constraints, views, grants (`-x`), and optimizer statistics (`-m`).

---

## 3. Choose an Approach

| Utility | Primary Mechanism | Transaction Logging | Triggers Fire? | Concurrency Level | Best Suited For |
|---|---|---|---|---|---|
| **`IMPORT`** | SQL Engine (`INSERT`) | Full Logging | Yes | Row Locks | Small data files (<100k rows), where triggers/constraints must fire |
| **`LOAD`** | Direct-Page Formatting | Bypassed / Minimal | No | Exclusive Lock (`ALLOW READ`) | Initial bulk data loads (>1M rows) where speed is paramount |
| **`INGEST`** | Parallel DML Stream | Full Logging | Yes | Fine-grained Row Locks | 24/7 continuous stream ingestion into active production tables |
| **`db2move`** | Batch Shell Execution | Per Utility Used | Per Utility Used | Per Utility Used | Full database or multi-table schema migrations |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Pre-Load Space & Logging Check ]
   - Verify target tablespace capacity.
   - For LOAD: Ensure target database logging mode (LOGARCHMETH1) is known.
         │
         ▼
[ Phase 2: Execution (LOAD ... COPY YES) ]
   - Execute: LOAD FROM file.ixf OF IXF INSERT INTO app.orders COPY YES TO /db2bkp/load_copy.
   - Utility formats pages directly and writes backup copy of pages.
         │
         ▼
[ Phase 3: Integrity & Pending State Resolution ]
   - Table enters Set Integrity Pending (SYSCAT.TABLES.CONST_CHECKED).
   - Execute: SET INTEGRITY FOR app.orders IMMEDIATE CHECKED.
         │
         ▼
[ Phase 4: Post-Load Verification & Statistics ]
   - Validate row counts: SELECT COUNT(*) FROM app.orders.
   - Collect fresh statistics: RUNSTATS ON TABLE app.orders.
```

---

## 5. Do the Work

### Branch 1: Export Data, High-Speed LOAD with COPY YES, and Set Integrity
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `DATAACCESS` or `SELECT`/`INSERT` privileges on `app.orders`

#### Step 1: Precheck Data Source & Create Export Directory
```bash
# Create staging directory for data movement
mkdir -p /tmp/db2_stage

# Export table data to IXF format
db2 "EXPORT TO /tmp/db2_stage/orders.ixf OF IXF SELECT * FROM app.orders"
```

#### Step 2: Scoped Execution — Perform High-Speed LOAD with COPY YES
```bash
# Bulk load data into app.orders using COPY YES (required for archive logging; mutually exclusive with NONRECOVERABLE)
mkdir -p /tmp/db2_stage/load_copy
db2 "LOAD FROM /tmp/db2_stage/orders.ixf OF IXF \
     INSERT INTO app.orders \
     COPY YES TO /tmp/db2_stage/load_copy"
```
*(Note: Use `COPY YES TO <path>` in production archive-logged databases to support rollforward recovery; `NONRECOVERABLE` is only for scratch/rebuildable tables).*

#### Step 3: Expected Result
- `EXPORT` returns: `Number of rows exported: <N>`.
- `LOAD` returns: `Number of rows read = <N>`, `Number of rows loaded = <N>`, `Number of rows rejected = 0`.

#### Step 4: Postcheck Verification — Check Pending States & Validate
```bash
# Check if table is in Set Integrity Pending state
db2 "SELECT TABNAME, STATUS, CONST_CHECKED FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"

# Resolve Set Integrity Pending
db2 "SET INTEGRITY FOR app.orders IMMEDIATE CHECKED"

# Extract full schema DDL using db2look
db2look -d LABDB -e -z APP -o /tmp/db2_stage/app_schema.sql
```

#### Step 5: Rollback / Load Pending Recovery Boundary
If a `LOAD` crashes or is interrupted mid-execution, the table enters `Load Pending` state (`SQL0668N rc=3`). Recover by terminating the load:
```bash
db2 "LOAD FROM /dev/null OF DEL TERMINATE INTO app.orders"
```

---

## 6. Worked Example

### Realistic Scenario: Recovering from `SQL0668N rc=3` (Load Pending State)
A bulk `LOAD` operation was killed when the host lost power. Applications attempting to query `app.orders` fail with `SQL0668N rc=3`.

```bash
[db2inst1@db2node01 ~]$ db2 "SELECT * FROM app.orders"
SQL0668N  Operation not allowed for reason code "3" on table "APP.ORDERS".  SQLSTATE=57016

[db2inst1@db2node01 ~]$ db2 "LOAD QUERY TABLE app.orders"
SQL3515W  Utility concurrent execution status:
  Type: LOAD
  Status: LOAD PENDING

[db2inst1@db2node01 ~]$ db2 "LOAD FROM /dev/null OF DEL TERMINATE INTO app.orders"
DB20000I  The LOAD command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT COUNT(*) FROM app.orders"

1
--------------------
                   0

  1 record(s) selected.
```

**Interpretation:**
- Reason code `"3"` indicates `Load Pending` state resulting from an interrupted `LOAD`.
- `LOAD QUERY TABLE` confirmed the utility status.
- Running `LOAD FROM /dev/null OF DEL TERMINATE` cleared the pending flag, reset the table, and made it accessible again.

---

## 7. Diagnose Problems

### Issue 1: `SQL0668N rc=1` Table in Set Integrity Pending After `LOAD`
- **Symptom:** Querying a table following a successful `LOAD` fails with:
  `SQL0668N Operation not allowed for reason code "1" on table "<tablename>". SQLSTATE=57016`
- **Evidence Collection:**
  ```bash
  db2 "SELECT TABNAME, STATUS, CONST_CHECKED FROM SYSCAT.TABLES WHERE TABNAME = '<tablename>'"
  ```
- **Diagnostic Signature:** `CONST_CHECKED` shows `U` (Unchecked) for Foreign Keys or Check constraints.
- **Root Cause:** `LOAD` bypasses constraint validation for performance. Db2 marks the table in `Check Pending` to prevent invalid data from violating relational integrity.
- **Safe Correction:**
  1. Validate and enforce integrity:
     ```bash
     db2 "SET INTEGRITY FOR <schema>.<tablename> IMMEDIATE CHECKED"
     ```
  2. If foreign key violations exist, use an exception table:
     ```bash
     db2 "SET INTEGRITY FOR app.orders IMMEDIATE CHECKED FOR EXCEPTION IN app.orders USE app.orders_exceptions"
     ```
- **Recheck:** Verify table access succeeds.
- **Unsafe Fix to Avoid:** Do not run `SET INTEGRITY ... ALL IMMEDIATE UNCHECKED` unless you have independently verified 100% data integrity; bypassing validation introduces corrupt parent-child keys.

### Issue 2: `SQL2408N` Database Placed in Backup Pending After `LOAD`
- **Symptom:** Subsequent backup or rollforward operations fail after a `LOAD` utility run.
- **Evidence Collection:**
  ```bash
  db2 "GET DB CFG FOR LABDB" | grep -i BACKUP_PENDING
  ```
- **Diagnostic Signature:** `Database is in backup pending state` warning in `db2diag.log`.
- **Root Cause:** The `LOAD` command was executed with `NONRECOVERABLE` or without `COPY YES` in a database where archive logging (`LOGARCHMETH1`) is active.
- **Safe Correction:**
  1. Always specify `COPY YES TO <path>` during production `LOAD` operations:
     ```bash
     db2 "LOAD FROM data.ixf OF IXF INSERT INTO app.orders COPY YES TO /db2bkp/load_copies"
     ```
  2. If the database enters Backup Pending, take an immediate database or tablespace backup:
     ```bash
     db2 "BACKUP DATABASE LABDB TO /db2bkp"
     ```
- **Recheck:** Verify Backup Pending flag is cleared.
- **Unsafe Fix to Avoid:** Do not turn off archive logging (`LOGARCHMETH1=OFF`) to bypass load backup requirements in production.

---

## 8. Practice

### Guided Lab: Perform EXPORT, Bulk LOAD with COPY YES, and Extract DDL with db2look

#### Lab Objectives:
1. Export table data to an IXF file using `EXPORT`.
2. Bulk load data into a target table using `LOAD ... COPY YES`.
3. Resolve `Check Pending` state and extract schema DDL using `db2look`.

#### Step-by-Step Procedure:
```bash
# 1. Connect to database and create staging directory
db2 "CONNECT TO LABDB"
mkdir -p /tmp/lab_data

# 2. Export orders data
db2 "EXPORT TO /tmp/lab_data/orders_bak.ixf OF IXF SELECT * FROM app.orders"

# 3. Create target table structure
db2 "CREATE TABLE app.orders_stage LIKE app.orders"

# 4. Perform high-speed LOAD
db2 "LOAD FROM /tmp/lab_data/orders_bak.ixf OF IXF \
     INSERT INTO app.orders_stage \
     COPY YES TO /tmp/lab_data"

# 5. Safe Failure Drill: Attempt SELECT before SET INTEGRITY to observe SQL0668N rc=1 (Set Integrity Pending)
db2 "SELECT COUNT(*) FROM app.orders_stage" || echo "Expected SQL0668N rc=1 until SET INTEGRITY runs"
db2 "SELECT TABNAME, STATUS FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS_STAGE'"

# 6. Resolve Set Integrity Pending
db2 "SET INTEGRITY FOR app.orders_stage IMMEDIATE CHECKED"

# 7. Extract DDL using db2look
db2look -d LABDB -e -z APP -o /tmp/lab_data/app_ddl.sql
cat /tmp/lab_data/app_ddl.sql | head -n 20

# 8. Cleanup / Reset: Drop staging table, remove temp files, and terminate CLP
db2 "DROP TABLE app.orders_stage"
rm -rf /tmp/lab_data
db2 "TERMINATE"
```

**Expected Result:** Data is exported and loaded; querying before `SET INTEGRITY` fails cleanly with `SQL0668N rc=1` (`STATUS='C'`); `SET INTEGRITY` restores `STATUS='N'`; `db2look` extracts DDL; and cleanup removes staging artifacts.

**Explanation:** `LOAD` bypasses SQL row-by-row constraint checking for speed and therefore places the table in `Set Integrity Pending` (`STATUS='C'`) until `SET INTEGRITY` validates constraints; `COPY YES` ensures loaded pages are recoverable during rollforward.

---

## 9. Check Understanding

1. **Why does the `LOAD` utility bypass transaction logging, and what operational precaution must be taken in archive-logged databases?**  
   *Answer:* `LOAD` bypasses logging by formatting raw 32K pages directly in RAM and writing them straight to storage containers, achieving throughput exceeding 500,000 rows/second. In an archive-logged database (`LOGARCHMETH1` active), if `LOAD` runs without `COPY YES`, those unlogged page writes cannot be recreated during a rollforward recovery. Therefore, `LOAD` must specify `COPY YES TO <path>` (or `NONRECOVERABLE`), or an immediate database backup must be taken.

2. **How does `INGEST` differ from `LOAD` regarding concurrency and table locking?**  
   *Answer:* `LOAD` acquires an exclusive table-level lock (`ALLOW READ` or `ALLOW NO ACCESS`), disables triggers, and leaves the table in pending states. `INGEST` executes parallel SQL DML streams (`INSERT`, `UPDATE`, `MERGE`), acquires fine-grained row locks, respects triggers/constraints, and runs 24/7 without locking out concurrent client applications.

3. **What is the purpose of `LOAD TERMINATE`?**  
   *Answer:* If a `LOAD` operation is interrupted mid-execution (due to host crash, disk full, or syntax error), Db2 leaves the table in `Load Pending` state (`SQL0668N rc=3`) to prevent inconsistent reads. Executing `LOAD FROM /dev/null OF DEL TERMINATE INTO <table>` clears the pending flag, releases utility locks, and returns the table to normal operational status.

---

## 10. Look It Up Later

### Data Movement Utilities Quick Reference:
- [ ] Export IXF: `EXPORT TO <file.ixf> OF IXF SELECT * FROM <table>`.
- [ ] Import SQL: `IMPORT FROM <file.ixf> OF IXF COMMITCOUNT 5000 INSERT INTO <table>`.
- [ ] Load High-Speed: `LOAD FROM <file.ixf> OF IXF INSERT INTO <table> COPY YES TO <path>`.
- [ ] Resolve Load Pending: `LOAD FROM /dev/null OF DEL TERMINATE INTO <table>`.
- [ ] Resolve Check Pending: `SET INTEGRITY FOR <table> IMMEDIATE CHECKED`.
- [ ] Mass Move: `db2move <dbname> EXPORT -sn <schema>`.
- [ ] Extract DDL: `db2look -d <dbname> -e -z <schema> -o <script.sql>`.

### Related Lessons:
- [C-02: Schemas, Tables, Types, Indexes, and Constraints](C-02-schemas-tables-types-indexes-constraints.md)
- [C-07: Integrity, Pending States, Exception Tables, and Packages](C-07-integrity-pending-states-exceptions-packages.md)
- [I-04: Cross-Platform Migration and Logical Data Movement](../09-change-upgrades-migration-architecture/I-04-cross-platform-migration-endianness-reconciliation.md)

### Authoritative References:
- [IBM Documentation: EXPORT command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-export)
- [IBM Documentation: IMPORT command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-import)
- [IBM Documentation: LOAD command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-load)
- [IBM Documentation: INGEST command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-ingest)
- [IBM Documentation: db2move command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2move)
- [IBM Documentation: db2look command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2look)
- [IBM Documentation: SET INTEGRITY statement](https://www.ibm.com/docs/en/db2/12.1?topic=statements-set-integrity)
