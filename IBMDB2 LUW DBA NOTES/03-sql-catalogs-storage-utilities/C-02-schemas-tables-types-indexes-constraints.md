# C-02: Schemas, Tables, Data Types, Indexes, Constraints, and Dependencies

```
Lesson ID: C-02
Domain: 03-sql-catalogs-storage-utilities
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Row-organized (OLTP) vs Column-organized (BLU Acceleration / Analytics) tables; automatic index allocation.
  - AIX / Windows: Identical DDL syntax, data type support, and constraint semantics.
  - DPF / pureScale: In DPF, tables require DISTRIBUTE BY HASH (<cols>); in pureScale, page-level lock contention requires careful IDENTITY sequence cache sizing (CACHE 50+).
Required Authority: DBADM or CREATETAB privilege on database; CREATEIN on schema.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Architect and deploy relational Db2 database schemas, row-organized vs column-organized tables (`ORGANIZE BY COLUMN`), auto-incrementing identity columns, index structures (selective composite, covering `INCLUDE` indexes, expression-based indexes), primary/foreign key constraints, and analyze dependency trees in `SYSCAT.TABDEP`.

**When to use:** Designing new application database schemas, tuning query performance using index-only scans, enforcing declarative data integrity, or executing schema refactoring (`ALTER TABLE`).

**Safest first step:** Inspect table definitions, primary keys, and constraint dependencies using `db2 "DESCRIBE TABLE <tablename>"` and query `SYSCAT.TABLES` before applying structural `ALTER` modifications.

---

## 2. Learn the Concept

### Db2 Object Hierarchy & Physical Storage Types

Db2 organizes physical database objects in a hierarchical container structure:

```mermaid
erDiagram
    SCHEMA ||--o{ TABLE : contains
    TABLE ||--o{ INDEX : has
    TABLE ||--o{ CONSTRAINT : enforces
    TABLE ||--o{ TRIGGER : fires
    TABLE ||--o{ VIEW : exposes
    TABLE ||--o{ MQT : materializes

    TABLE {
        string tabschema PK
        string tabname PK
        string tableorg "ROW vs COLUMN"
        timestamp stats_time
    }
    INDEX {
        string indname PK
        string indschema PK
        string colnames "e.g. CUST_ID, ORDER_DT INCLUDE (TOTAL_AMT)"
    }
    CONSTRAINT {
        string constname PK
        string type "PK / FK / CHECK / UNIQUE"
    }
```

### Critical Architectural Concepts:
1. **Row-Organized vs. Column-Organized (`BLU Acceleration`):**
   - **Row-Organized (`ORGANIZE BY ROW`):** Default OLTP storage layout. Entire rows are stored contiguously on 4K–32K pages. Optimized for single-row lookups, transactional inserts, and small `UPDATE` operations. Supports **Adaptive Row Compression (`COMPRESS YES ADAPTIVE`)** (page-level + table-level dictionary, cutting storage 50–75%!) vs **Static Compression (`COMPRESS YES STATIC`)**.
   - **Column-Organized (`ORGANIZE BY COLUMN`):** Optimized for analytical queries (OLAP/EDW). Each column is stored separately in compressed vector blocks. Scanning 3 columns out of a 100-column table skips 97% of disk I/O!
2. **Range-Partitioned Tables (`PARTITION BY RANGE`):**
   - Large multi-terabyte tables (e.g., 7-year ledger/orders) should be partitioned by date (`PARTITION BY RANGE (order_dt) (STARTING '2025-01-01' ENDING '2026-12-31' EVERY 1 MONTH)`).
   - Enables instant **partition roll-in (`ALTER TABLE ... ATTACH PARTITION`)** and **instant zero-logging roll-out (`ALTER TABLE ... DETACH PARTITION`)** instead of slow multi-hour `DELETE` purges, plus single-partition `REORG ... ON DATA PARTITION`!
3. **Covering Indexes (`INCLUDE` Columns):** Adding non-key columns to an index via `INCLUDE (col3, col4)` stores those data values directly in the leaf pages of the index tree. Queries selecting `col1, col2, col3` execute via an **Index-Only Scan (`IXSCAN`)**, bypassing table page fetches entirely!
4. **Identity Columns, Sequence Cache & Inline LOBs (`INLINE LENGTH`):** `GENERATED ALWAYS AS IDENTITY (START WITH 1 INCREMENT BY 1 CACHE 50)` generates sequential primary keys. In high-concurrency or pureScale environments, `CACHE 20` (default) creates catalog latch contention; setting `CACHE 100` or higher reduces catalog updates by 80%. For small JSON/XML/LOB columns (`CLOB`/`BLOB`), specifying **`INLINE LENGTH <bytes>`** stores payloads that fit directly inside the base row page (avoiding a separate `LONG_TBSPACE` I/O hop!).

---

## 3. Choose an Approach

| Feature / Object Type | Recommended Option | Alternative | When to Use Recommended |
|---|---|---|---|
| **Table Organization** | **Row-Organized** | Column-Organized | High-concurrency OLTP applications (frequent `INSERT`/`UPDATE` on single rows) |
| **Index Design** | **Covering Index** (`INCLUDE`) | Standard Index | Frequent queries selecting selective key columns plus 1–2 payload columns |
| **Constraint Enforcement** | **Declarative Constraints** (`FK`/`CHECK`) | Application / Trigger Logic | Guarantees data integrity at the database engine layer regardless of client driver |
| **Key Generation** | **Identity Column** (`CACHE 100`) | Manual `MAX(id) + 1` | `MAX(id)+1` causes race conditions and severe lock waits; Identity is atomic |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Schema & Parent Table Creation ]
   - Create schema: CREATE SCHEMA app AUTHORIZATION db2inst1.
   - Create parent table with Primary Key (PK).
         │
         ▼
[ Phase 2: Child Table, Foreign Key & Index Deployment ]
   - Create child table referencing parent PK (ON DELETE CASCADE / RESTRICT).
   - Create selective composite & INCLUDE covering indexes.
         │
         ▼
[ Phase 3: Structural Alteration & Pending State Management ]
   - Execute ALTER TABLE app.orders ADD COLUMN status CHAR(1).
   - Check if table enters Reorg Pending state (SYSCAT.TABLES.STATUS).
   - Run REORG TABLE if required.
         │
         ▼
[ Phase 4: Dependency Tracking & Cleanup ]
   - Query SYSCAT.TABDEP and SYSCAT.CONSTDEP before dropping objects.
   - Drop child tables before parent tables (or use CASCADE).
```

---

## 5. Do the Work

### Branch 1: Schema, Table, Constraint, and Covering Index Creation
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `DBADM` or `CREATEIN` on schema `app`

#### Step 1: Precheck Active Schema Objects
```bash
# Verify schema availability
db2 "SELECT SCHEMANAME FROM SYSCAT.SCHEMATA WHERE SCHEMANAME = 'APP'"
```

#### Step 2: Scoped Execution — Create Schema, Tables, Constraints & Index
```bash
# 1. Create Application Schema
db2 "CREATE SCHEMA app"

# 2. Create Parent Customers Table
db2 "CREATE TABLE app.customers ( \
        cust_id INT NOT NULL GENERATED ALWAYS AS IDENTITY (START WITH 1000 INCREMENT BY 1 CACHE 100), \
        cust_name VARCHAR(100) NOT NULL, \
        email VARCHAR(150) NOT NULL, \
        CONSTRAINT pk_cust PRIMARY KEY (cust_id), \
        CONSTRAINT unq_email UNIQUE (email) \
     )"

# 3. Create Child Orders Table with Foreign Key & Check Constraint
db2 "CREATE TABLE app.orders ( \
        order_id BIGINT NOT NULL, \
        cust_id INT NOT NULL, \
        order_dt DATE NOT NULL, \
        status CHAR(1) NOT NULL DEFAULT 'P', \
        total_amt DECIMAL(10,2) NOT NULL, \
        CONSTRAINT pk_ord PRIMARY KEY (order_id), \
        CONSTRAINT fk_ord_cust FOREIGN KEY (cust_id) REFERENCES app.customers (cust_id) ON DELETE RESTRICT, \
        CONSTRAINT chk_status CHECK (status IN ('P', 'C', 'S', 'X')) \
     )"

# 4. Create Covering Index (INCLUDE total_amt for Index-Only Scan)
db2 "CREATE INDEX app.ix_ord_cust_dt ON app.orders (cust_id, order_dt DESC) INCLUDE (total_amt)"

# 5. Range Partitioning + Adaptive Compression Example (for high-volume time-series tables)
db2 "CREATE TABLE app.orders_hist ( \
        order_id BIGINT NOT NULL, \
        order_dt DATE NOT NULL, \
        total_amt DECIMAL(10,2) \
     ) COMPRESS YES ADAPTIVE \
     PARTITION BY RANGE (order_dt) ( \
        PART p202601 STARTING '2026-01-01' ENDING '2026-01-31', \
        PART p202602 STARTING '2026-02-01' ENDING '2026-02-28' \
     )"

# Roll-in / Roll-out Partition Lifecycle (followed by SET INTEGRITY after ATTACH!):
# db2 "ALTER TABLE app.orders_hist ATTACH PARTITION p202603 STARTING '2026-03-01' ENDING '2026-03-31' FROM TABLE app.orders_stage"
# db2 "SET INTEGRITY FOR app.orders_hist IMMEDIATE CHECKED"
# db2 "ALTER TABLE app.orders_hist DETACH PARTITION p202601 INTO TABLE app.orders_p202601_drop"

# 6. Materialized Query Table (MQT), MDC, Global Temp Table (DGTT), and Non-Logged Warning:
# MQT (Pre-aggregated summary table refreshed incrementally or deferred):
db2 "CREATE SUMMARY TABLE app.mqt_daily_sales AS \
     (SELECT order_dt, COUNT(*) AS ord_cnt, SUM(total_amt) AS rev FROM app.orders GROUP BY order_dt) \
     DATA INITIALLY DEFERRED REFRESH DEFERRED"
# db2 "REFRESH TABLE app.mqt_daily_sales"

# Multidimensional Clustering (MDC) table (clusters physically on multiple dimensions simultaneously):
# CREATE TABLE app.sales_mdc (...) ORGANIZE BY DIMENSIONS (order_dt, region_id)

# Session-private Declared Global Temporary Table (DGTT - requires USER TEMPORARY TABLESPACE):
# DECLARE GLOBAL TEMPORARY TABLE SESSION.tmp_ids (id INT) ON COMMIT PRESERVE ROWS NOT LOGGED

# Note on NOT LOGGED INITIALLY (NLI): Never use ALTER TABLE ... ACTIVATE NOT LOGGED INITIALLY in HADR/Prod!
# Always enforce UPDATE DB CFG FOR LABDB USING BLOCKNONLOGGED YES to block unrecoverable table states!
```

#### Step 3: Expected Result
- Schema, parent table, child table, PK/FK/Check constraints, and covering index created cleanly (`DB20000I`).

#### Step 4: Postcheck Verification — Inspect Constraints and Dependencies
```bash
# Inspect catalog constraints for orders table
db2 "SELECT CONSTNAME, TYPE FROM SYSCAT.TABCONST WHERE TABSCHEMA = 'APP' AND TABNAME = 'ORDERS'"

# Inspect table dependencies
db2 "SELECT TABNAME, BTYPE, BNAME FROM SYSCAT.TABDEP WHERE TABSCHEMA = 'APP' AND TABNAME = 'ORDERS'"
```
*Expected Output:* Displays constraints `PK_ORD`, `FK_ORD_CUST`, `CHK_STATUS` and dependency on `APP.CUSTOMERS`.

#### Step 5: Rollback / Cleanup Boundary
If schema creation needs to be undone:
```bash
db2 "DROP TABLE app.orders"
db2 "DROP TABLE app.customers"
db2 "DROP SCHEMA app RESTRICT"
```

---

## 6. Worked Example

### Realistic Scenario: Refactoring Table via `ALTER TABLE` and Resolving Reorg Pending State
We add a mandatory column `discount_amt` to `app.orders`. Multiple `ALTER TABLE` operations on an existing table can place the table into **Reorg Pending** state (`SQL0668N rc=1`).

```bash
[db2inst1@db2node01 ~]$ db2 "ALTER TABLE app.orders ADD COLUMN discount_amt DECIMAL(5,2) NOT NULL DEFAULT 0.00"
DB20000I  The ALTER TABLE command completed successfully.

[db2inst1@db2node01 ~]$ db2 "ALTER TABLE app.orders ALTER COLUMN status SET DATA TYPE VARCHAR(10)"
DB20000I  The ALTER TABLE command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT * FROM app.orders"
SQL0668N  Operation not allowed for reason code "1" on table "APP.ORDERS".  SQLSTATE=57016

[db2inst1@db2node01 ~]$ db2 "SELECT TABNAME, STATUS FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"

TABNAME              STATUS
-------------------- ------
ORDERS               R      <-- 'R' = REORG PENDING!

[db2inst1@db2node01 ~]$ db2 "REORG TABLE app.orders"
DB20000I  The REORG command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT TABNAME, STATUS FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"

TABNAME              STATUS
-------------------- ------
ORDERS               N      <-- 'N' = NORMAL!
```

**Interpretation:**
- Modifying column data types structural definitions placed `app.orders` into `Reorg Pending` (`STATUS='R'`).
- Queries against the table failed with `SQL0668N rc=1`.
- Executing `REORG TABLE app.orders` restructured the physical page layout, restoring `STATUS='N'` (Normal).

---

## 7. Diagnose Problems

### Issue 1: `SQL0530N` Foreign Key Constraint Violation
- **Symptom:** Application insert into `app.orders` fails with:
  `SQL0530N The insert or update value of foreign key "APP.ORDERS.FK_ORD_CUST" is not equal to any parent key value of the parent table. SQLSTATE=23503`
- **Evidence Collection:**
  ```bash
  db2 "SELECT CONSTNAME, TABNAME, REFTABNAME FROM SYSCAT.REFERENCES WHERE CONSTNAME = 'FK_ORD_CUST'"
  ```
- **Diagnostic Signature:** `SQLSTATE 23503` returned on `INSERT` or `UPDATE`.
- **Root Cause:** The `cust_id` value specified in the orders record does not exist in `app.customers`.
- **Safe Correction:**
  1. Insert parent customer record into `app.customers` first, or verify `cust_id`.
  2. Re-run order insert.
- **Recheck:** Confirm foreign key insert succeeds.
- **Unsafe Fix to Avoid:** Do not drop or disable foreign key constraints to bypass application data entry errors.

### Issue 2: `SQL0668N rc=1` Table Access Blocked After Structural `ALTER`
- **Symptom:** Querying or updating a table fails immediately with:
  `SQL0668N Operation not allowed for reason code "1" on table "<tablename>". SQLSTATE=57016`
- **Evidence Collection:**
  ```bash
  db2 "SELECT TABSCHEMA, TABNAME, STATUS FROM SYSCAT.TABLES WHERE STATUS != 'N'"
  ```
- **Diagnostic Signature:** `SYSCAT.TABLES.STATUS` displays `R` (Reorg Pending) or `C` (Check Pending).
- **Root Cause:** Multiple structural `ALTER TABLE` statements (e.g. dropping columns, altering data types) altered page formats without reorganizing physical row layouts.
- **Safe Correction:**
  1. Execute classic table reorganization:
     ```bash
     db2 "REORG TABLE <schema>.<tablename>"
     ```
  2. Verify table status returns to `N`.
- **Recheck:** Re-run `SELECT COUNT(*)` on table.
- **Unsafe Fix to Avoid:** Do not attempt `DROP TABLE` and re-creation without backing up table data first.

---

## 8. Practice

### Guided Lab: Create Schema, Build Parent-Child FK Constraints, and Test REORG Pending

#### Lab Objectives:
1. Deploy schema `app` with identity columns and foreign keys.
2. Trigger `Reorg Pending` state (`STATUS='R'`) using `ALTER TABLE`.
3. Resolve pending state using `REORG TABLE` and verify object status in `SYSCAT.TABLES`.

#### Step-by-Step Procedure:
```bash
# 1. Connect to database
db2 "CONNECT TO LABDB"

# 2. Create schema and parent table
db2 "CREATE SCHEMA app"
db2 "CREATE TABLE app.parent (p_id INT NOT NULL PRIMARY KEY, p_name VARCHAR(50))"

# 3. Create child table with Foreign Key
db2 "CREATE TABLE app.child (c_id INT NOT NULL PRIMARY KEY, p_id INT REFERENCES app.parent(p_id))"

# 4. Trigger Reorg Pending state via structural ALTER
db2 "ALTER TABLE app.parent ALTER COLUMN p_name SET DATA TYPE VARCHAR(100)"
db2 "ALTER TABLE app.parent ALTER COLUMN p_name SET DATA TYPE VARCHAR(80)"

# 5. Safe Failure Drill: Observe SQL0668N rc=1 while table is in STATUS='R' and test FK violation
db2 "SELECT * FROM app.parent" || echo "Expected SQL0668N rc=1 (Reorg Pending)"
db2 "SELECT TABNAME, STATUS FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME IN ('PARENT','CHILD')"

# 6. Execute REORG to restore normal state
db2 "REORG TABLE app.parent"
db2 "SELECT TABNAME, STATUS FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME IN ('PARENT','CHILD')"

# 7. Cleanup / Reset: Drop lab tables (and schema if created solely for lab) and terminate
db2 "DROP TABLE app.child"
db2 "DROP TABLE app.parent"
db2 "DROP SCHEMA app RESTRICT" 2>/dev/null || true
db2 "TERMINATE"
```

**Expected Result:** Structural column-length reduction places `app.parent` in `STATUS='R'` (`SQL0668N rc=1`), `REORG TABLE` restores `STATUS='N'`, and cleanup removes the lab objects.

**Explanation:** Certain structural `ALTER TABLE` operations defer physical row reformatting until `REORG TABLE` rewrites the data pages, blocking DML (`SQL0668N rc=1`) until the physical page layout matches the updated catalog metadata.

---

## 9. Check Understanding

1. **How does an `INCLUDE` column in an index enable an Index-Only Scan (`IXSCAN`)?**  
   *Answer:* Key columns in an index define the B-tree ordering. Adding non-key columns via `INCLUDE (col3, col4)` stores those data values directly inside the B-tree leaf nodes without affecting B-tree sorting. When a query selects key columns plus `col3, col4`, the Db2 optimizer retrieves all required data directly from the index leaf pages, eliminating physical table page reads (`FETCH`).

2. **Why should the `CACHE` option on an `IDENTITY` column be increased from `20` to `100` or higher in pureScale or high-concurrency OLTP databases?**  
   *Answer:* Every time an identity sequence exhausts its cached numbers, the engine must acquire an exclusive lock on the catalog table `SYSCAT.SEQUENCES` to update the next value range on disk. In high-concurrency or multi-member pureScale environments, `CACHE 20` causes severe catalog lock contention. Increasing `CACHE 100` reduces catalog update operations by 80%.

3. **What is indicated by `STATUS = 'R'` in `SYSCAT.TABLES`?**  
   *Answer:* `STATUS = 'R'` indicates that the table is in **Reorg Pending** state. This occurs after structural `ALTER TABLE` operations (such as dropping a column or altering data types). The table is locked against DML operations until an explicit `REORG TABLE` is executed to align the physical page layout with the new catalog definition.

---

## 10. Look It Up Later

### Objects & Constraints Quick Reference:
- [ ] Create schema: `CREATE SCHEMA <name>`.
- [ ] Primary key: `CONSTRAINT pk_name PRIMARY KEY (<cols>)`.
- [ ] Foreign key: `CONSTRAINT fk_name FOREIGN KEY (<cols>) REFERENCES <parent>(<cols>) ON DELETE RESTRICT`.
- [ ] Covering index: `CREATE INDEX <ixname> ON <table> (<sort_cols>) INCLUDE (<payload_cols>)`.
- [ ] Identity column: `col INT GENERATED ALWAYS AS IDENTITY (START WITH 1 CACHE 100)`.
- [ ] Check table status: `SELECT TABNAME, STATUS FROM SYSCAT.TABLES WHERE TABSCHEMA='<schema>'`.
- [ ] Resolve Reorg Pending: `REORG TABLE <schema>.<table>`.

### Related Lessons:
- [C-01: SQL, Transactions, Isolation, and Error Handling](C-01-sql-transactions-isolation-sqlcode-sqlstate.md)
- [C-06: RUNSTATS, REORGCHK, Table and Index REORG](C-06-runstats-reorgchk-table-index-reorg.md)
- [C-07: Integrity, Pending States, and Package Maintenance](C-07-integrity-pending-states-exceptions-packages.md)

### Authoritative References:
- [IBM Documentation: SYSCAT.COLUMNS catalog view](https://www.ibm.com/docs/en/db2/12.1?topic=views-syscatcolumns)
- [IBM Documentation: REORG TABLE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-reorg-table)
- [IBM Documentation: SET INTEGRITY statement](https://www.ibm.com/docs/en/db2/12.1?topic=statements-set-integrity)
