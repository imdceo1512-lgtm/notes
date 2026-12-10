# C-07: Integrity, Pending States, Exception Tables, Dependencies, and Package Maintenance

```
Lesson ID: C-07
Domain: 03-sql-catalogs-storage-utilities
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: SET INTEGRITY table state transitions; SYSCAT.TABLES.STATUS/CONST_CHECKED; db2rbind for static SQL packages.
  - AIX / Windows: Identical SET INTEGRITY syntax, exception table semantics, and package validation behavior.
  - DPF / pureScale: In DPF, SET INTEGRITY executes across all partitions; exception tables must use the same distribution key or be non-partitioned.
Required Authority: DBADM or CONTROL/ALTER+SELECT+DELETE on target table and INSERT on exception table; BINDADD/BIND for db2rbind.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Diagnose and resolve table pending states (`Set Integrity Pending`, `Load Pending`, `Reorg Pending`, `Unavailable`), isolate constraint-violating rows safely using exception tables (`FOR EXCEPTION IN ... USE ...`), revalidate dependent views/MQTs (`SYSCAT.INVALIDOBJECTS`), and rebind invalidated static packages (`db2rbind`).

**When to use:** After bulk `LOAD` operations, after `ALTER TABLE` constraint/column modifications, after tablespace/database recovery, or after fix pack upgrades (`db2updv121`) that invalidate database packages.

**Safest first step:** Query `SYSCAT.TABLES` for non-normal table states (`STATUS != 'N'`) and `SYSCAT.PACKAGES` for invalid packages (`VALID != 'Y'`) before forcing any unchecked state clear.

---

## 2. Learn the Concept

### Pending States, Exception Tables, and Package Validity

Db2 protects relational consistency by placing tables and dependent objects into restrictive states whenever a structural change or bulk load bypasses normal row-by-row constraint checking.

```mermaid
stateDiagram-v2
    [*] --> Normal: Table Created (STATUS = N)
    Normal --> SetIntegrityPending: LOAD INSERT or ALTER ADD CONSTRAINT (STATUS = C)
    Normal --> LoadPending: Interrupted LOAD (SQL0668N rc=3)
    Normal --> ReorgPending: Multiple Structural ALTERs (STATUS = R)
    Normal --> Unavailable: Nonrecoverable LOAD Rollforward (STATUS = X)

    LoadPending --> SetIntegrityPending: LOAD TERMINATE / RESTART
    ReorgPending --> Normal: REORG TABLE
    SetIntegrityPending --> Normal: SET INTEGRITY ... IMMEDIATE CHECKED
    SetIntegrityPending --> SetIntegrityPending: Constraint Violation (SQL3603N) -> Use Exception Table
    Unavailable --> [*]: DROP TABLE or Restore Prior Backup
```

### Critical Architectural Nuances:
1. **`SYSCAT.TABLES.STATUS` Codes:**
   - **`N`:** Normal (fully accessible).
   - **`C`:** Set Integrity Pending (`SQL0668N rc=1`). Table data is unreadable/unwritable until constraints or materialized query tables (MQTs) are verified.
   - **`R`:** Reorg Pending (`SQL0668N rc=1` or `rc=7`). Table rows must be physically rewritten via `REORG TABLE`.
   - **`X`:** Unavailable (`SQL1477N`). Usually caused by rolling forward through a `LOAD ... NONRECOVERABLE`; the table cannot be repaired and must be dropped or restored from before the load.
2. **Exception Tables (`FOR EXCEPTION IN ... USE ...`):** When `SET INTEGRITY IMMEDIATE CHECKED` detects bad rows (duplicate PK, missing FK parent, failed `CHECK` constraint), the statement fails by default. Attaching an **exception table** moves all offending rows out of the target table into the exception table while bringing the target table back to `STATUS='N'`!
3. **Invalid Objects & Packages (`SYSCAT.INVALIDOBJECTS` & `SYSCAT.PACKAGES`):** Dropping or altering a table invalidates dependent views, triggers, SQL functions, and compiled static SQL packages (`VALID='N'` or `'X'`). Db2 auto-revalidates many objects on next access (`AUTO_REVAL`), or the DBA explicitly rebinds packages with `db2rbind`.

---

## 3. Choose an Approach

| Resolution Mechanism | When to Choose | Risk Profile | Operational Notes |
|---|---|---|---|
| **`SET INTEGRITY ... IMMEDIATE CHECKED`** | Standard post-`LOAD` validation where input data is clean | Zero integrity risk | Fails (`SQL3603N`) if any single row violates a constraint |
| **`SET INTEGRITY ... FOR EXCEPTION IN ... USE ...`** | Large batch `LOAD` where bad rows must be quarantined without failing the whole batch | Low; bad rows preserved for audit | Exception table must match target columns plus optional timestamp/message columns |
| **`SET INTEGRITY ... IMMEDIATE UNCHECKED`** | Only when data was exported from an already validated identical constraint source | **High** (can leave orphan FKs) | Sets `CONST_CHECKED` to `'U'` (user-verified) in `SYSCAT.TABLES` |
| **`db2rbind <db> -l <log> all`** | After fix pack updates, major upgrades, or bulk `RUNSTATS` | Safe online operation | Revalidates all static SQL packages with current optimizer statistics |

---

## 4. Understand the Lifecycle

```
[ Phase 1: State & Dependency Discovery ]
   - Query SYSCAT.TABLES WHERE STATUS != 'N' OR CONST_CHECKED LIKE '%U%'.
   - Query SYSCAT.INVALIDOBJECTS and SYSCAT.PACKAGES WHERE VALID != 'Y'.
         │
         ▼
[ Phase 2: Exception Table Preparation (If Violations Possible) ]
   - CREATE TABLE app.orders_exc LIKE app.orders.
   - Append audit columns (EXC_TS TIMESTAMP, EXC_MSG CLOB(32K)).
         │
         ▼
[ Phase 3: Topological Integrity Checking ]
   - Check parent tables BEFORE child tables (avoid SQL3608N).
   - Run SET INTEGRITY FOR parent, child IMMEDIATE CHECKED FOR EXCEPTION ...
         │
         ▼
[ Phase 4: Revalidation & Package Rebind ]
   - Inspect exception table rows and notify data owners.
   - Run db2rbind LABDB -l /tmp/rbind.log all.
   - Confirm STATUS = 'N' and 0 invalid packages.
```

---

## 5. Do the Work

### Branch 1: Resolving Set Integrity Pending with an Exception Table
*Target:* Db2 CLP on Linux host  
*Identity:* `db2inst1`  
*Required Authority:* `DBADM` or `ALTER`/`SELECT`/`DELETE` on target + `INSERT` on exception table

#### Step 1: Precheck Pending Tables and Dependencies
```bash
# Find all tables not in Normal state
db2 "SELECT TABSCHEMA, TABNAME, STATUS, CONST_CHECKED \
     FROM SYSCAT.TABLES \
     WHERE TABSCHEMA = 'APP' AND (STATUS != 'N' OR SUBSTR(CONST_CHECKED, 1, 2) != 'YY')"
```

#### Step 2: Scoped Execution — Create Exception Table and Run SET INTEGRITY
```bash
# 1. Create exception table matching target columns plus timestamp and reason CLOB
db2 "CREATE TABLE app.orders_exc LIKE app.orders"
db2 "ALTER TABLE app.orders_exc ADD COLUMN exc_ts TIMESTAMP ADD COLUMN exc_msg CLOB(32K)"

# 2. Check integrity and quarantine invalid rows into app.orders_exc
db2 "SET INTEGRITY FOR app.orders IMMEDIATE CHECKED \
     FOR EXCEPTION IN app.orders USE app.orders_exc"
```

#### Step 3: Expected Result
- Valid rows remain in `app.orders`; `app.orders` transitions to `STATUS = 'N'`.
- If bad rows existed, `SQL3602W` warning is returned and violating rows are moved into `app.orders_exc`.

#### Step 4: Postcheck Verification
```bash
# Verify target table is Normal and inspect any quarantined rows
db2 "SELECT TABNAME, STATUS, CONST_CHECKED FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"
db2 "SELECT order_id, exc_ts, SUBSTR(exc_msg, 1, 120) AS reason FROM app.orders_exc"
```

---

### Branch 2: Invalid Objects & Static Package Rebind (`db2rbind`)
*Target:* Operating System Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `DBADM` or `BINDADD` / `BIND`

#### Step 1: Precheck Invalid Objects and Packages
```bash
# Inspect invalid objects (views, routines, triggers)
db2 "SELECT OBJECTSCHEMA, OBJECTNAME, OBJECTTYPE, INVALIDTIME \
     FROM SYSCAT.INVALIDOBJECTS"

# Inspect invalid or inoperative static SQL packages
db2 "SELECT PKGSCHEMA, PKGNAME, VALID FROM SYSCAT.PACKAGES WHERE VALID != 'Y'"
```

#### Step 2: Scoped Execution — Rebind All Packages
```bash
# Rebind all packages in LABDB and write detailed status log
db2rbind LABDB -l /tmp/labdb_rbind.log all
```

#### Step 3: Postcheck Verification
```bash
# Check summary of rbind log and verify zero invalid packages remain
tail -n 15 /tmp/labdb_rbind.log
db2 "SELECT COUNT(*) AS INVALID_PKGS FROM SYSCAT.PACKAGES WHERE VALID != 'Y'"
```

#### Step 4: Rollback / Escalation Boundary
- Moving rows via `FOR EXCEPTION` deletes them from the target table; always inspect `app.orders_exc` before truncating it so bad rows can be fixed and re-inserted.
- If `db2rbind` reports a package failure, inspect `/tmp/labdb_rbind.log` for the exact `SQLCODE` (often a dropped table or missing column referenced by an obsolete static program).

---

## 6. Worked Example

### Realistic Scenario: Resolving `SQL3608N` Parent-Child Check Pending Chain
A DBA loaded `app.customers` (parent) and `app.orders` (child) and tried checking `app.orders` first.

```bash
[db2inst1@db2node01 ~]$ db2 "SET INTEGRITY FOR app.orders IMMEDIATE CHECKED"
SQL3608N  Cannot check a dependent table "APP.ORDERS" using the SET INTEGRITY statement while the parent table or underlying table "APP.CUSTOMERS" is in the Set Integrity Pending state or if it will be put into the Set Integrity Pending state by the SET INTEGRITY statement.  SQLSTATE=428A8

[db2inst1@db2node01 ~]$ db2 "SET INTEGRITY FOR app.customers, app.orders IMMEDIATE CHECKED FOR EXCEPTION IN app.customers USE app.customers_exc, IN app.orders USE app.orders_exc"
SQL3602W  Check data processing found constraint violations and moved them to exception tables.  SQLSTATE=01603

[db2inst1@db2node01 ~]$ db2 "SELECT COUNT(*) FROM app.orders_exc"

1
--------------------
                   2

[db2inst1@db2node01 ~]$ db2 "SELECT TABNAME, STATUS FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME IN ('CUSTOMERS','ORDERS')"

TABNAME              STATUS
-------------------- ------
CUSTOMERS            N
ORDERS               N
```

**Interpretation:**
- `SQL3608N` blocked checking the child table while the parent table was still in `C` state.
- Listing both tables in a single `SET INTEGRITY` statement (or checking `app.customers` first) resolved the dependency chain.
- Two bad rows were quarantined into `app.orders_exc` (`SQL3602W`), and both production tables returned cleanly to `STATUS = 'N'`.

---

## 7. Diagnose Problems

### Issue 1: `SQL1477N` Table Marked Unavailable (`STATUS='X'`) After Recovery
- **Symptom:** Querying `app.staging_load` returns:
  `SQL1477N For table "APP.STAGING_LOAD" an object "4" in table space "2" cannot be accessed. SQLSTATE=55019`
- **Evidence Collection:**
  ```bash
  db2 "SELECT TABNAME, STATUS FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='STAGING_LOAD'"
  db2diag -g "NONRECOVERABLE" -H 24h
  ```
- **Diagnostic Signature:** `STATUS = 'X'` in `SYSCAT.TABLES`, and `db2diag.log` shows rollforward encountered a `NONRECOVERABLE` load record.
- **Root Cause:** A prior `LOAD ... NONRECOVERABLE` was executed on the table, and the database or tablespace was subsequently restored and rolled forward through that point in time. Because pages were not logged or backed up (`COPY YES`), Db2 marked the table physically incomplete/unavailable.
- **Safe Correction:**
  1. Drop the damaged table (`DROP TABLE app.staging_load`) and recreate/reload it from source, OR
  2. Restore from an image taken *after* the `LOAD` (if one exists) or reload from original input files.
- **Recheck:** Verify new table reports `STATUS = 'N'` and row count matches source.
- **Unsafe Fix to Avoid:** Never run `db2dart` `/MI` or unsupported internal flags to clear `STATUS='X'`; the table contains uninitialized/missing data pages.

### Issue 2: `SQL0805N` Package Not Found or `SQL0518N` Invalid Package After DDL Change
- **Symptom:** Application fails with `SQL0805N Package "APP.PKG_BATCH 0X..." was not found` or `SQL0904N` / invalid package errors after altering a base table or applying a fix pack.
- **Evidence Collection:**
  ```bash
  db2 "SELECT PKGSCHEMA, PKGNAME, VALID, LAST_BIND_TIME FROM SYSCAT.PACKAGES WHERE VALID != 'Y'"
  ```
- **Diagnostic Signature:** `VALID = 'N'` (inoperative/invalid) or `'X'` (inoperative).
- **Root Cause:** A referenced table/index was dropped/recreated or `db2updv121` invalidated system/application packages, and the application attempted execution without rebinding.
- **Safe Correction:**
  1. Run `db2rbind LABDB -l /tmp/rbind.log all`.
  2. For packages marked `VALID = 'X'` (inoperative), `db2rbind` cannot rebind them directly; re-run `db2 BIND <pkg>.bnd` from the original bind file.
- **Recheck:** Verify `SYSCAT.PACKAGES.VALID = 'Y'` and test the application call.
- **Unsafe Fix to Avoid:** Do not delete rows manually from `SYSIBM.SYSPLAN` or `SYSCAT.PACKAGES`.

---

## 8. Practice

### Guided Lab: Trigger Check Pending via LOAD and Quarantine Bad Rows with Exception Table

#### Lab Objectives:
1. Load valid and constraint-violating rows into a parent/child table pair.
2. Observe `SQL3608N` parent-child check ordering.
3. Quarantine bad rows into an exception table and verify `STATUS = 'N'`.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB and prepare test tables
db2 "CONNECT TO LABDB"
db2 "CREATE TABLE app.p_lab (id INT NOT NULL PRIMARY KEY)"
db2 "INSERT INTO app.p_lab VALUES (1), (2)"
db2 "CREATE TABLE app.c_lab (cid INT NOT NULL PRIMARY KEY, pid INT NOT NULL REFERENCES app.p_lab(id))"

# 2. Create exception table with audit columns
db2 "CREATE TABLE app.c_lab_exc LIKE app.c_lab"
db2 "ALTER TABLE app.c_lab_exc ADD COLUMN exc_ts TIMESTAMP ADD COLUMN exc_msg CLOB(32K)"

# 3. Create CSV with 1 valid row (pid=1) and 1 orphan row (pid=99)
printf "10,1\n20,99\n" > /tmp/c_lab.del

# 4. LOAD into child table (puts c_lab into Check Pending)
db2 "LOAD FROM /tmp/c_lab.del OF DEL INSERT INTO app.c_lab NONRECOVERABLE"
db2 "SELECT TABNAME, STATUS FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='C_LAB'"

# 5. Safe Failure Drill: Run SET INTEGRITY without an exception table to observe SQL3603N rejection
db2 "SELECT COUNT(*) FROM app.c_lab" || echo "Expected SQL0668N rc=1 (Set Integrity Pending)"
db2 "SET INTEGRITY FOR app.c_lab IMMEDIATE CHECKED" || echo "Expected SQL3603N on orphan row (20,99)"

# 6. Run SET INTEGRITY with exception table to quarantine bad rows
db2 "SET INTEGRITY FOR app.c_lab IMMEDIATE CHECKED FOR EXCEPTION IN app.c_lab USE app.c_lab_exc"

# 7. Verify valid row in c_lab and quarantined row in c_lab_exc
db2 "SELECT * FROM app.c_lab"
db2 "SELECT cid, pid, exc_ts FROM app.c_lab_exc"

# 8. Cleanup / Reset: Drop lab tables, remove staging file, and terminate CLP
db2 "DROP TABLE app.c_lab_exc"
db2 "DROP TABLE app.c_lab"
db2 "DROP TABLE app.p_lab"
rm -f /tmp/c_lab.del
db2 "TERMINATE"
```

**Expected Result:** `SET INTEGRITY` without an exception table fails with `SQL3603N` while leaving `app.c_lab` in `STATUS='C'`; re-running with `FOR EXCEPTION` keeps `(10,1)` in `c_lab`, moves `(20,99)` to `c_lab_exc`, and restores `STATUS='N'`.

**Explanation:** `SET INTEGRITY ... IMMEDIATE CHECKED` aborts atomically on the first constraint violation (`SQL3603N`), whereas attaching `FOR EXCEPTION IN ... USE ...` quarantines invalid rows for audit and repair so valid batch data becomes immediately accessible.

---

## 9. Check Understanding

1. **What is the difference between `STATUS = 'C'` and `STATUS = 'X'` in `SYSCAT.TABLES`?**  
   *Answer:* `STATUS = 'C'` means **Set Integrity Pending** (the table data is present, but constraints/MQTs have not yet been verified after a `LOAD` or `ALTER`; cleared via `SET INTEGRITY`). `STATUS = 'X'` means **Unavailable** (data pages were skipped/lost, typically because a `LOAD ... NONRECOVERABLE` was encountered during a `ROLLFORWARD`; the table cannot be repaired in place and must be dropped or restored from before the load).

2. **Why does `SET INTEGRITY FOR child_table IMMEDIATE CHECKED` fail with `SQL3608N` if its parent table was also recently loaded?**  
   *Answer:* Because the child's foreign key references the parent's primary key, checking the child while the parent itself might contain unverified duplicate/invalid keys would compromise referential integrity. You must check the parent table first, or pass both parent and child in the same `SET INTEGRITY` statement.

3. **Why is `db2rbind LABDB -l rbind.log all` recommended after major `RUNSTATS` runs or fix pack upgrades?**  
   *Answer:* Static SQL packages store pre-compiled access plans generated at bind time. Running `db2rbind` forces Db2 to re-optimize and revalidate static packages against the latest catalog statistics, newly created indexes, and current optimizer engine rules.

---

## 10. Look It Up Later

### Integrity & Package Quick Reference:
- [ ] Find pending tables: `SELECT TABSCHEMA, TABNAME, STATUS, CONST_CHECKED FROM SYSCAT.TABLES WHERE STATUS != 'N'`.
- [ ] Create exception table: `CREATE TABLE t_exc LIKE t; ALTER TABLE t_exc ADD COLUMN exc_ts TIMESTAMP ADD COLUMN exc_msg CLOB(32K);`.
- [ ] Check integrity with exception: `SET INTEGRITY FOR t IMMEDIATE CHECKED FOR EXCEPTION IN t USE t_exc`.
- [ ] Check invalid objects: `SELECT * FROM SYSCAT.INVALIDOBJECTS`.
- [ ] Check invalid packages: `SELECT PKGSCHEMA, PKGNAME, VALID FROM SYSCAT.PACKAGES WHERE VALID != 'Y'`.
- [ ] Rebind all packages: `db2rbind <db> -l /tmp/rbind.log all`.

### Related Lessons:
- [C-02: Schemas, Tables, Types, Indexes, and Constraints](C-02-schemas-tables-types-indexes-constraints.md)
- [C-05: EXPORT, IMPORT, LOAD, INGEST, db2move, and db2look](C-05-export-import-load-ingest-db2move-db2look.md)
- [I-02: Fix Packs, Software Maintenance, and Install Copies](../09-change-upgrades-migration-architecture/I-02-fix-packs-install-copies-topology-sequencing.md)

### Authoritative References:
- [IBM Documentation: SET INTEGRITY statement](https://www.ibm.com/docs/en/db2/12.1?topic=statements-set-integrity)
- [IBM Documentation: Rebinding existing packages (REBIND / db2rbind)](https://www.ibm.com/docs/en/db2/12.1?topic=command-rebinding-existing-packages-rebind)
- [IBM Documentation: LOAD command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-load)
