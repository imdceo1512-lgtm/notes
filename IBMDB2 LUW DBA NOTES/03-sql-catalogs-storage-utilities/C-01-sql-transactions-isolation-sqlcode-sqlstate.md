# C-01: SQL, Transactions, Isolation, SQLCODE, and SQLSTATE Fundamentals

```
Lesson ID: C-01
Domain: 03-sql-catalogs-storage-utilities
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Standard SQL engine isolation enforcement; lock escalations managed by LOCKLIST/MAXLOCKS.
  - AIX / Windows: Identical ANSI SQL isolation semantics and SQLCODE/SQLSTATE error mapping.
  - DPF / pureScale: In DPF, 2-phase commit (2PC) manages distributed transactions across partitions; in pureScale, Global Lock Manager (GLM) enforces locks across members.
Required Authority: CONNECT privilege on LABDB; table-level DML privileges.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Master SQL transaction control (DML/DDL/DCL/TCL), isolate concurrent database transactions using isolation levels (`UR`, `CS` with `CUR_COMMIT`, `RS`, `RR`), manage partial transaction rollback via `SAVEPOINT`, and decode `SQLCODE` / `SQLSTATE` diagnostics for robust error handling.

**When to use:** Designing transactional application access, eliminating reader-writer lock contention using `CUR_COMMIT`, writing error-tolerant SQL scripts, or resolving deadlock/timeout errors (`SQL0911N`).

**Safest first step:** Inspect current session isolation level and autocommit state using `db2 "VALUES CURRENT ISOLATION"` and ensure application transactions explicitly issue `COMMIT` or `ROLLBACK`.

---

## 2. Learn the Concept

### Transaction Isolation Levels & Lock Behavior

A **Unit of Work (UOW)** is an atomic sequence of SQL operations bounded by `CONNECT` (or first SQL statement) and `COMMIT` or `ROLLBACK`. Db2 enforces transaction isolation using four standard isolation levels, balancing read consistency against concurrency:

```mermaid
flowchart TD
    subgraph IsolationLevels["Db2 Transaction Isolation Levels"]
        UR["Uncommitted Read (UR) - Dirty Read Allowed"]
        CS["Cursor Stability (CS) - Lock Released on Row Move"]
        CC["CS + CUR_COMMIT (Currently Committed - Non-Blocking Reads)"]
        RS["Read Stability (RS) - Non-Repeatable Reads Prevented"]
        RR["Repeatable Read (RR) - Phantom Reads Prevented (Table Locks)"]
    end

    subgraph Phenomena["Concurrency Phenomena Allowed"]
        P1["Dirty Read (Reading Uncommitted Data)"]
        P2["Non-Repeatable Read (Row Data Changes Mid-UOW)"]
        P3["Phantom Read (New Matching Rows Inserted)"]
    end

    UR --> P1
    UR --> P2
    UR --> P3
    CS --> P2
    CS --> P3
    CC --> P2
    CC --> P3
    RS --> P3
```

### Key Concurrency Concepts:
1. **Currently Committed (`CUR_COMMIT`):** Under standard `CS` isolation, if Transaction A updates a row but has not committed, Transaction B attempting to read that row blocks until Transaction A completes. With `CUR_COMMIT` enabled (default in Db2 LUW), Transaction B immediately reads the **previously committed version** of the row from log buffers without blocking or waiting!
2. **`SAVEPOINT` Partial Rollback:** A savepoint allows a developer to set a checkpoint inside a long UOW. If a single statement fails, the transaction can execute `ROLLBACK TO SAVEPOINT`, reverting only the failed subset of operations while keeping prior work intact.
3. **`SQLCODE` vs. `SQLSTATE` Anatomy:**
   - **`SQLCODE`:** Integer returned in `SQLCA`. `0` = Success, `+100` = No rows found / End of cursor, `< 0` = Fatal Error (e.g. `-911` = Lock Timeout/Deadlock).
   - **`SQLSTATE`:** Standardized 5-character ANSI/ISO status string. The first 2 characters represent the **Class Code** (e.g. `23` = Constraint Violation, `40` = Rollback/Deadlock, `08` = Connection Error).

---

## 3. Choose an Approach

| Isolation Level | Read Lock Acquired | Lock Release Time | Best Suited For | Avoid When |
|---|---|---|---|---|
| **Uncommitted Read (`UR`)** | None | N/A | High-speed reporting/aggregations on static historical tables | Financial / ledger data where dirty reads cause inaccurate balances |
| **Cursor Stability (`CS`) + `CUR_COMMIT`** | Shared (`S`) or Currently Committed | Released when cursor moves to next row | Production OLTP applications requiring max concurrency without reader locks | Workloads requiring guaranteed row stability across multiple queries |
| **Read Stability (`RS`)** | Shared (`S`) on matched rows | Retained until `COMMIT` / `ROLLBACK` | Complex multi-step updates requiring read row consistency | High-concurrency web applications (increases lock wait contention) |
| **Repeatable Read (`RR`)** | Exclusive/Shared on entire table/range | Retained until `COMMIT` / `ROLLBACK` | Financial batch reconciliations requiring absolute data immutability | OLTP environments (induces heavy lock escalations) |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Connection & Isolation Setup ]
   - Connect to database; set isolation: SET CURRENT ISOLATION = CS.
   - Verify CUR_COMMIT is active in DB CFG (cur_commit = ON).
         │
         ▼
[ Phase 2: Transaction Execution & Savepoints ]
   - Issue first DML statement (UOW starts implicitly).
   - Set checkpoint: SAVEPOINT sp_insert ON ROLLBACK RETAIN CURSORS.
   - Execute batch inserts/updates.
         │
         ▼
[ Phase 3: Error Check & Branching ]
   - Inspect SQLCODE / SQLSTATE after statement execution.
   - If SQLCODE == 0: Proceed to next statement.
   - If SQLCODE == -803 (Duplicate Key): ROLLBACK TO SAVEPOINT sp_insert.
         │
         ▼
[ Phase 4: Unit of Work Completion ]
   - Success path: Issue COMMIT (releases all locks, updates log).
   - Failure path: Issue ROLLBACK (reverts all UOW changes, releases locks).
```

---

## 5. Do the Work

### Branch 1: Set Isolation Level, Execute Savepoint Partial Rollback & Check SQLSTATE
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `CONNECT` + `INSERT`/`SELECT` privileges on `app.orders`

#### Step 1: Precheck Current Session Isolation
```bash
# Connect to database and verify default isolation
db2 "CONNECT TO LABDB"
db2 "VALUES CURRENT ISOLATION"
```

#### Step 2: Scoped Execution — Set Isolation, Savepoint & Controlled Rollback
```bash
# 1. Set isolation to Cursor Stability
db2 "SET CURRENT ISOLATION = CS"

# 2. Disable CLP autocommit for transaction control
db2 +c "INSERT INTO app.orders VALUES (101, 1001, 150.00)"

# 3. Establish a savepoint
db2 +c "SAVEPOINT sp_batch ON ROLLBACK RETAIN CURSORS"

# 4. Insert valid row and invalid duplicate row
db2 +c "INSERT INTO app.orders VALUES (102, 1002, 200.00)"

# 5. Rollback only to savepoint (reverts row 102, retains row 101)
db2 +c "ROLLBACK TO SAVEPOINT sp_batch"

# 6. Explicitly commit remaining UOW
db2 +c "COMMIT"
```

#### Step 3: Expected Result
- `SAVEPOINT` created successfully.
- `ROLLBACK TO SAVEPOINT` reverts row 102 without destroying row 101.
- Final `COMMIT` writes row 101 to the database.

#### Step 4: Postcheck Verification
```bash
# Verify row 101 exists and row 102 does NOT exist
db2 "SELECT order_id, total_amount FROM app.orders WHERE order_id IN (101, 102)"
```
*Expected Output:* Only row `101` is returned.

#### Step 5: Rollback / Escalation Boundary
If an unrecoverable transaction deadlock or timeout occurs (`SQL0911N`):
```bash
db2 "ROLLBACK"
```

---

## 6. Worked Example

### Realistic Scenario: Demonstrating `CUR_COMMIT` Non-Blocking Reads
Two concurrent sessions operate on `app.orders`. Session 1 updates a row without committing. Session 2 queries the same row under `CS` isolation with `CUR_COMMIT`.

```bash
# --- SESSION 1 (Writer) ---
[db2inst1@db2node01 ~]$ db2 +c "UPDATE app.orders SET total_amount = 999.99 WHERE order_id = 1"
DB20000I  The SQL command completed successfully.
# (Transaction is UNCOMMITTED - holds Exclusive lock on row 1)

# --- SESSION 2 (Reader) ---
[db2inst1@db2node01 ~]$ db2 "SET CURRENT ISOLATION = CS"
DB20000I  The SQL command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT order_id, total_amount FROM app.orders WHERE order_id = 1"

ORDER_ID             TOTAL_AMOUNT
-------------------- ------------
                   1       250.00  <-- Reads PREVIOUSLY COMMITTED value! ZERO LOCK WAIT!

  1 record(s) selected.

# --- SESSION 1 (Writer) ---
[db2inst1@db2node01 ~]$ db2 +c "COMMIT"
DB20000I  The SQL command completed successfully.
```

**Interpretation:**
- Under traditional database isolation, Session 2 would block until Session 1 issued `COMMIT`.
- Because `CUR_COMMIT` (`cur_commit = ON` in DB CFG) is enabled, Session 2 immediately retrieved the committed value (`250.00`) from log buffers without waiting.

---

## 7. Diagnose Problems

### Issue 1: `SQL0911N rc=2` (Deadlock) or `rc=68` (Lock Timeout)
- **Symptom:** Application transaction fails and is aborted by the engine with:
  `SQL0911N The current transaction has been rolled back because of a deadlock or timeout. Reason code "2". SQLSTATE=40001` (or Reason code `"68"`).
- **Evidence Collection:**
  ```bash
  db2 "? SQL0911N"
  db2 "SELECT * FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))"
  ```
- **Diagnostic Signature:** Reason code `2` = Deadlock (cyclic lock dependency); Reason code `68` = Lock Timeout (`LOCKTIMEOUT` threshold exceeded).
- **Root Cause:** Two sessions locked resources in opposite order (e.g. Session 1 locks Table A then B; Session 2 locks Table B then A), or a transaction held locks while waiting for external user input.
- **Safe Correction:**
  1. Catch `SQLSTATE 40001` in application code and execute an immediate transaction retry loop.
  2. Ensure all application transactions access tables in a strict, uniform alphabetical or topological order.
  3. Ensure `cur_commit` is enabled in DB CFG to prevent readers from blocking writers:
     ```bash
     db2 "UPDATE DB CFG FOR LABDB USING CUR_COMMIT ON IMMEDIATE"
     ```
- **Recheck:** Monitor `LOCK_TIMEOUTS` and `DEADLOCKS` counters in `MON_GET_DATABASE`.
- **Unsafe Fix to Avoid:** Do not set `LOCKTIMEOUT = -1` (infinite wait). Setting infinite lock wait causes applications to hang indefinitely during lock conflicts.

### Issue 2: `SQL0803N` Unique Constraint Violation
- **Symptom:** Batch import or application insert fails with:
  `SQL0803N One or more values are not valid because the target column, constrain-name, or unique index restricts table from having duplicate values. SQLSTATE=23505`
- **Evidence Collection:**
  Query `SYSCAT.INDEXES` to identify the unique index or primary key enforcing the constraint.
- **Diagnostic Signature:** `SQLSTATE 23505` returned on `INSERT` or `UPDATE`.
- **Root Cause:** Application attempted to insert a primary key value that already exists in the table.
- **Safe Correction:**
  1. Utilize `MERGE INTO` or `UPSERT` logic instead of raw `INSERT`.
  2. If using `SAVEPOINT`, catch `SQLSTATE 23505` and execute `ROLLBACK TO SAVEPOINT`, then update the existing row.
- **Recheck:** Confirm statement completes cleanly.
- **Unsafe Fix to Avoid:** Do not drop unique indexes to force batch inserts to complete; dropping constraints destroys data integrity.

---

## 8. Practice

### Guided Lab: Test Transaction Isolation, Savepoints, and SQLSTATE Handling

#### Lab Objectives:
1. Verify session isolation levels.
2. Execute a transaction containing a `SAVEPOINT` and partial rollback.
3. Test `SQLSTATE` diagnostic interpretation using `db2 "?"`.

#### Step-by-Step Procedure:
```bash
# 1. Connect to database
db2 "CONNECT TO LABDB"

# 2. Query explanation for SQLSTATE 40001
db2 "? 40001"

# 3. Disable autocommit (+c) and start UOW
db2 +c "INSERT INTO app.orders VALUES (201, 2001, 500.00)"

# 4. Set savepoint
db2 +c "SAVEPOINT sp1 ON ROLLBACK RETAIN CURSORS"

# 5. Safe Failure Drill: Insert second row and intentionally trigger duplicate PK (SQL0803N / SQLSTATE 23505)
db2 +c "INSERT INTO app.orders VALUES (202, 2002, 600.00)"
db2 +c "INSERT INTO app.orders VALUES (201, 2001, 500.00)" || echo "Expected SQL0803N duplicate key"

# 6. Rollback to savepoint (reverts row 202, preserves row 201)
db2 +c "ROLLBACK TO SAVEPOINT sp1"

# 7. Commit UOW
db2 +c "COMMIT"

# 8. Verify row 201 exists, row 202 does not
db2 "SELECT order_id FROM app.orders WHERE order_id IN (201, 202)"

# 9. Cleanup / Reset: Remove test row and close CLP backend
db2 "DELETE FROM app.orders WHERE order_id = 201"
db2 "TERMINATE"
```

**Expected Result:** Duplicate insert triggers `SQL0803N`, `ROLLBACK TO SAVEPOINT sp1` reverts row `202` while preserving row `201`, and cleanup leaves `app.orders` unchanged.

**Explanation:** Savepoints give multi-step transactions a finer rollback boundary than full UOW `ROLLBACK`, letting an application recover from localized constraint errors (`SQLSTATE 23505`) without losing earlier valid work.

---

## 9. Check Understanding

1. **How does `CUR_COMMIT` (Currently Committed) eliminate reader-writer lock contention under Cursor Stability (`CS`) isolation?**  
   *Answer:* When `CUR_COMMIT` is active, if a query attempts to read a row that is currently held by an uncommitted `UPDATE` or `DELETE` transaction, Db2 does not force the reader to wait for the write lock to be released. Instead, the engine inspects the transaction log buffer, retrieves the **last committed version** of that row, and returns it to the reader immediately with zero lock wait.

2. **What is the structural difference between `SQLCODE` and `SQLSTATE`?**  
   *Answer:* `SQLCODE` is a Db2-specific integer code (`0` for success, `+100` for row not found, negative for errors). `SQLSTATE` is a standardized 5-character string defined by ANSI/ISO SQL standards. `SQLSTATE` is portable across database systems and groups errors into logical Class Codes (e.g. `23` for constraint violations, `40` for transaction rollbacks/deadlocks).

3. **What occurs when `ROLLBACK TO SAVEPOINT` is executed inside a transaction?**  
   *Answer:* All DML operations executed *after* the specified savepoint was created are reverted, and any locks acquired by those specific statements are released. All DML operations executed *before* the savepoint remain active in the current Unit of Work, allowing the transaction to continue and eventually `COMMIT` or `ROLLBACK` in full.

---

## 10. Look It Up Later

### Transaction & Isolation Quick Reference:
- [ ] View isolation: `VALUES CURRENT ISOLATION`.
- [ ] Set isolation: `SET CURRENT ISOLATION = CS` (or `UR`, `RS`, `RR`).
- [ ] Disable autocommit in CLP: Pass `+c` flag.
- [ ] Create savepoint: `SAVEPOINT <name> ON ROLLBACK RETAIN CURSORS`.
- [ ] Partial rollback: `ROLLBACK TO SAVEPOINT <name>`.
- [ ] Explain SQLCODE: `db2 "? SQL0911N"`.
- [ ] Explain SQLSTATE: `db2 "? 40001"`.

### Related Lessons:
- [B-04: CLP, SQL Boundaries, and Safe Workflows](../02-db2-foundations-architecture/B-04-clp-sql-boundaries-scripts-quoting.md)
- [C-02: Schemas, Tables, Types, Indexes, and Constraints](C-02-schemas-tables-types-indexes-constraints.md)
- [H-05: Locks, Deadlocks, Isolation, and Concurrency](../08-performance-concurrency-maintenance/H-05-locks-deadlocks-isolation-concurrency.md)

### Authoritative References:
- [IBM Documentation: Isolation levels](https://www.ibm.com/docs/en/db2/12.1?topic=isolation-levels)
- [IBM Documentation: Configuration parameters summary](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-configuration-summary)
