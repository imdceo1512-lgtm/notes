# H-02: Compilation, Access Plans, EXPLAIN Tables, db2exfmt, and Plan Interpretation

```
Lesson ID: H-02
Domain: 08-performance-concurrency-maintenance
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical SQL compiler phases, SYSINSTALLOBJECTS EXPLAIN schema, EXPLAIN_FROM_SECTION, and `db2exfmt` CLI.
  - DPF / pureScale: In DPF, `db2exfmt` displays Table Queue (`TQ`, `DTQ`, `BTQ`) operators showing inter-partition data shipping!
Required Authority: EXPLAIN or DATAACCESS/DBADM (`SYSINSTALLOBJECTS`, `SET CURRENT EXPLAIN MODE`, `EXPLAIN_FROM_SECTION`); SELECT on EXPLAIN tables for `db2exfmt`.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Capture and interpret Db2 SQL access plans safely using **EXPLAIN tables (`SYSPROC.SYSINSTALLOBJECTS`)**, **`SET CURRENT EXPLAIN MODE`**, **`EXPLAIN_FROM_SECTION`** (explaining live cached SQL directly from `MON_GET_PKG_CACHE_STMT` with actual runtime cardinalities!), and **`db2exfmt`**, reading bottom-up operator trees (`TBSCAN`, `IXSCAN`, `FETCH`, `NLJOIN`, `HSJOIN`, `MSJOIN`, `SORT`, `TQ`).

**When to use:** Diagnosing slow queries identified in `H-01`, verifying whether an index is actually used, detecting `SORT` spills or `TBSCAN`s on huge tables, or capturing the exact running plan from the package cache without re-running destructive DML.

**Safest first step:** Create EXPLAIN tables via `CALL SYSPROC.SYSINSTALLOBJECTS('EXPLAIN', 'C', NULL, CURRENT SCHEMA)` and use **`SET CURRENT EXPLAIN MODE = EXPLAIN`** (compile-only, **never** executes `UPDATE`/`DELETE`!) or **`EXPLAIN_FROM_SECTION`** on cached live SQL.

---

## 2. Learn the Concept

### SQL Compilation Phases & Reading an Access Plan Bottom-Up

When Db2 receives an SQL statement, the SQL Compiler runs five steps before execution: **Parse -> Semantic Check -> Query Rewrite -> Cost-Based Optimizer -> Code Generation (Section)**. `db2exfmt` formats that compiled Section into a tree you read **from the bottom leaves up to the top `RETURN`**.

```mermaid
flowchart BT
    T1["Table: APP.CUSTOMERS\n(100,000 rows)"] -->|"IXSCAN (Est: 1 row)"| IX["IXSCAN: IX_CUST_EMAIL"]
    T2["Table: APP.ORDERS\n(5,000,000 rows)"] -->|"TBSCAN (Costly! Est: 5M)"| TB["TBSCAN: APP.ORDERS"]
    IX -->|"Outer Stream"| Join["HSJOIN / NLJOIN\n(Estimated Cost in Timerons)"]
    TB -->|"Inner Stream"| Join
    Join --> Sort["SORT (Order By)"]
    Sort --> Return["RETURN (Top Operator)"]
```

### Critical Plan Reading Concepts:
1. **`EXPLAIN` Mode vs. `YES` vs. `EXPLAIN_FROM_SECTION`:**
   - **`SET CURRENT EXPLAIN MODE = EXPLAIN`:** Compiles the query, writes the plan into `EXPLAIN_*` tables, and **does NOT execute the query** (safe for `DELETE`/`UPDATE`!).
   - **`SET CURRENT EXPLAIN MODE = YES`:** Compiles AND executes the query.
   - **`EXPLAIN_FROM_SECTION` (Best for Production!):** Takes the `EXECUTABLE_ID` of an already-executed SQL statement in `MON_GET_PKG_CACHE_STMT` (with `SECTION_ACTUALS = BASE`!) so `db2exfmt` displays **both Estimated Cardinality AND Actual Runtime Cardinality** side by side!
2. **Key Operators in `db2exfmt`:**
   - **`TBSCAN`:** Sequential full table scan (great for tiny tables or reading >20% of a table; fatal on a 50M-row OLTP lookup!).
   - **`IXSCAN`:** B-tree index scan (fast!). If followed by **`FETCH`**, Db2 jumped from index leaf to table data page for extra columns. If **no `FETCH`** follows, it's a fast **Index-Only Scan**!
   - **`NLJOIN` (Nested Loop Join):** Good when outer input is small (1–1,000 rows) and inner input has a selective index (`IXSCAN`). Disaster if outer has 500k rows and inner is a `TBSCAN`!
   - **`HSJOIN` (Hash Join):** Great for joining two large unsorted tables on equality (`=`). Needs sufficient `SORTHEAP`.
   - **`MSJOIN` (Merge Scan Join):** Joins two pre-sorted streams (via index or `SORT`).
   - **`SORT`:** Explicit sort (`ORDER BY`, `GROUP BY`, `HSJOIN` spill). Look for `SORT` directly over huge streams.
   - **Timerons:** Abstract optimizer cost unit (CPU + I/O estimate)—compare timerons *for the same query* before/after tuning, never across different queries as a literal time unit!

---

## 3. Choose an Approach

| Capture Method | Executes SQL? | Shows Actual Runtime Rows? | Best Suited For | Avoid When |
|---|---|---|---|---|
| **`SET CURRENT EXPLAIN MODE = EXPLAIN`** | **No** (compile-only) | No (estimates only) | Testing `INSERT`/`UPDATE`/`DELETE` or slow ad-hoc `SELECT` safely | Investigating parameter-marker (`?`) runtime skew |
| **`EXPLAIN_FROM_SECTION` (+ `SECTION_ACTUALS`)** | No (reads live cache!) | **Yes!** (`Actual` vs `Est`) | Explaining slow production queries already inside `MON_GET_PKG_CACHE_STMT` | Statement already evicted from package cache |
| **`db2expln`** | No | No | Quick operator summary of static packages | Deep predicate, stats, and `db2exfmt` actuals diagnosis |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Install EXPLAIN Tables ]
   - CALL SYSPROC.SYSINSTALLOBJECTS('EXPLAIN', 'C', NULL, 'APP') (once per schema).
         │
         ▼
[ Phase 2: Capture Plan Data ]
   - Static/Ad-hoc: SET CURRENT EXPLAIN MODE = EXPLAIN -> run SQL -> SET CURRENT EXPLAIN MODE = NO.
   - Live Production: Locate EXECUTABLE_ID in MON_GET_PKG_CACHE_STMT -> CALL SYSPROC.EXPLAIN_FROM_SECTION(...).
         │
         ▼
[ Phase 3: Format Plan with db2exfmt ]
   - db2exfmt -d LABDB -1 -e <schema> -o /tmp/plan.txt.
         │
         ▼
[ Phase 4: Interpret Bottom-Up ]
   - Check Original vs Optimized SQL (rewrite surprises!).
   - Compare Estimated vs Actual cardinalities on every TBSCAN / NLJOIN / HSJOIN.
   - Inspect Predicate Details (Sargable index start/stop keys vs residual!).
```

---

## 5. Do the Work

### Branch 1: Install EXPLAIN Tables, Capture Compile-Only Plan, and Format with `db2exfmt`
*Target:* Db2 CLP & Shell  
*Identity:* `db2inst1`  
*Required Authority:* `EXPLAIN` or `DBADM`

#### Step 1: Precheck / Create EXPLAIN Tables
```bash
db2 "CONNECT TO LABDB"
# Create EXPLAIN tables in current schema (no-op or safe check via SYSCAT.TABLES)
db2 "CALL SYSPROC.SYSINSTALLOBJECTS('EXPLAIN', 'C', NULL, CURRENT SCHEMA)"
```

#### Step 2: Scoped Execution — Explain SQL Without Executing & Run `db2exfmt`
```bash
# 1. Enable EXPLAIN mode (compile only)
db2 "SET CURRENT EXPLAIN MODE = EXPLAIN"

# 2. Submit target query (returns SQL0217W / DB20000I without running query!)
db2 "SELECT C.cust_name, O.order_id, O.total_amt \
     FROM app.customers C JOIN app.orders O ON C.cust_id = O.cust_id \
     WHERE C.email = 'alice@example.com' AND O.order_dt >= '2026-01-01'"

# 3. Disable EXPLAIN mode immediately
db2 "SET CURRENT EXPLAIN MODE = NO"
db2 "CONNECT RESET"

# 4. Format most recent explain snapshot (-1) into text file
db2exfmt -d LABDB -1 -o /tmp/lab_plan.txt
```

#### Step 3: Expected Result
- `/tmp/lab_plan.txt` created containing: Original Statement, Optimized Statement, Access Plan Graph, Operator Details (`Start/Stop Key` predicates), and Extended Diagnostic Info.

#### Step 4: Postcheck Verification — Explain Live Cached Statement via `EXPLAIN_FROM_SECTION`
```bash
# Optional: Explain an exact live statement directly from package cache by EXECUTABLE_ID
db2 "SELECT HEX(EXECUTABLE_ID) AS EXEC_ID, NUM_EXECUTIONS, TOTAL_ACT_TIME \
     FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL, NULL, NULL, -2)) \
     ORDER BY TOTAL_ACT_TIME DESC FETCH FIRST 3 ROWS ONLY"
# Call EXPLAIN_FROM_SECTION(x'<EXEC_ID>', 'M', NULL, -1, '<SCHEMA>', ?, ?, ?, ?, ?)

# Inspect/Tune Optimizer Effort & SMP Parallelism:
# DFT_QUERYOPT classes: 0 (minimal), 1, 2, 3, 5 (default OLTP/mixed), 7, 9 (deepest join search for EDW)
# INTRA_PARALLEL (DBM CFG) + DFT_DEGREE (DB CFG): enables multi-core intra-query parallelism for heavy queries!
db2 "GET DB CFG FOR LABDB" | grep -iE "DFT_QUERYOPT|DFT_DEGREE"
db2 "GET DBM CFG" | grep -i INTRA_PARALLEL
```

#### Step 5: Rollback / Escalation & Cleanup Boundary
- Always reset `SET CURRENT EXPLAIN MODE = NO` immediately after capturing a plan so subsequent statements in the session execute normally.
- **Rollback:** If `SECTION_ACTUALS BASE` was enabled during diagnosis and adds measurable overhead, revert immediately via `db2 "UPDATE DB CFG FOR LABDB USING SECTION_ACTUALS NONE IMMEDIATE"`.
- **Escalation Boundary:** If `EXPLAIN_*` tables are missing or version-mismatched (`SQL0219N`), never hand-create tables from legacy scripts—reinstall via `SYSPROC.SYSINSTALLOBJECTS('EXPLAIN', 'C', NULL, CURRENT SCHEMA)`. Clean old rows from `EXPLAIN_INSTANCE` periodically (`DELETE FROM EXPLAIN_INSTANCE WHERE EXPLAIN_TIME < CURRENT TIMESTAMP - 7 DAYS`) so EXPLAIN tables don't grow forever.

---

## 6. Worked Example

### Realistic Scenario: Reading `db2exfmt` Output to Spot a Missing Index `TBSCAN`
We examine the formatted access plan tree in `/tmp/lab_plan.txt`:

```text
Access Plan:
-----------
        Total Cost:             18420.5
        Query Degree:           1

                Rows
               RETURN
               (   1)
                Cost
                 I/O
                 |
                12.4
               NLJOIN
               (   2)
               18420.5
                2450
          /------+------\
        1                 12.4
     FETCH             TBSCAN
     (   3)            (   5)
      13.6             18406.8
        2               2448
   /----+----\           |
  1         100000    5000000
IXSCAN   TABLE: APP  TABLE: APP
(   4)   CUSTOMERS    ORDERS
  6.8
  1
INDEX: APP.UNQ_EMAIL
```

**Interpretation:**
- Left branch (Operators `4` -> `3`): `IXSCAN` on `APP.UNQ_EMAIL` estimated `1` row (`Cost 6.8`), then `FETCH`ed `cust_name` from `APP.CUSTOMERS` (`Cost 13.6`). Great!
- Right branch (Operator `5`): **`TBSCAN` on 5,000,000-row `APP.ORDERS`** (`Cost 18,406.8`, `2448` I/Os!)—executed once for the matching customer!
- **Root Cause:** `APP.ORDERS` had no index on `(cust_id, order_dt)` (or `cust_id` wasn't the leading column), forcing a full scan of 5M rows (`18406.8` out of `18420.5` total timerons!).

---

## 7. Diagnose Problems

### Issue 1: `SQL0219N` Required Explain Table Does Not Exist
- **Symptom:** Running `SET CURRENT EXPLAIN MODE = EXPLAIN` followed by a query fails with `SQL0219N The required Explain table "DB2INST1.EXPLAIN_INSTANCE" does not exist. SQLSTATE=42704`.
- **Evidence Collection:**
  ```bash
  db2 "SELECT TABSCHEMA, TABNAME FROM SYSCAT.TABLES WHERE TABNAME LIKE 'EXPLAIN_%'"
  ```
- **Diagnostic Signature:** `EXPLAIN_*` tables exist under a different schema (`SYSTOOLS` or `APP`), or were never created in the current user's `CURRENT SCHEMA`.
- **Root Cause:** Db2 looks for `EXPLAIN_*` tables in `CURRENT SCHEMA` (or `SYSTOOLS` fallback).
- **Safe Correction:**
  1. Install EXPLAIN tables cleanly in the target schema (or `SYSTOOLS`):
     ```bash
     db2 "CALL SYSPROC.SYSINSTALLOBJECTS('EXPLAIN', 'C', NULL, 'SYSTOOLS')"
     ```
- **Recheck:** Re-run `SET CURRENT EXPLAIN MODE = EXPLAIN` + query + `db2exfmt -d LABDB -1 -o /tmp/plan.txt`.
- **Unsafe Fix to Avoid:** Never hand-write `CREATE TABLE EXPLAIN_INSTANCE` from old scripts across Db2 versions—always use `SYSPROC.SYSINSTALLOBJECTS` so table columns match Db2 12.1!

### Issue 2: `db2exfmt` Estimates `1` Row While Actual Query Runs Forever (`Estimated vs Actual` Mismatch)
- **Symptom:** `db2exfmt` shows `Total Cost: 24.5` (`1` row estimated), yet the live query runs for 10 minutes!
- **Evidence Collection:**
  ```bash
  db2 "UPDATE DB CFG FOR LABDB USING SECTION_ACTUALS BASE IMMEDIATE"
  # Run query or explain from section via EXPLAIN_FROM_SECTION
  db2exfmt -d LABDB -1 -o /tmp/plan_actuals.txt
  ```
- **Diagnostic Signature:** In `plan_actuals.txt`, `Estimated Rows = 1`, while `Actual Rows = 2,400,000` inside `NLJOIN`!
- **Root Cause:** Optimizer trusted stale statistics or an unskewed uniformity guess (`H-03`), picking `NLJOIN` for 1 row when 2.4 million rows actually matched—repeating the inner scan 2.4M times!
- **Safe Correction:** Enable `SECTION_ACTUALS BASE` during diagnosis to reveal actuals in `db2exfmt`, then fix underlying `RUNSTATS` / distribution stats / `REOPT` (`H-03`). Revert `SECTION_ACTUALS NONE` afterward if overhead is noticeable.
- **Recheck:** Re-run `db2exfmt` and verify `NLJOIN` switches to `HSJOIN` with accurate row estimates.
- **Unsafe Fix to Avoid:** Never tune queries purely by looking at estimated `Timerons` without checking whether estimated rows match real data volume!

---

## 8. Practice

### Guided Lab: Install EXPLAIN Tables, Capture Plan, and Read `db2exfmt`

#### Lab Objectives:
1. Install `EXPLAIN_*` tables via `SYSINSTALLOBJECTS`.
2. Capture a compile-only plan (`SET CURRENT EXPLAIN MODE = EXPLAIN`) for a join query.
3. Inspect the generated plan tree and predicate section in `db2exfmt`.

#### Step-by-Step Procedure:
```bash
# 1. Connect and ensure EXPLAIN tables exist
db2 "CONNECT TO LABDB"
db2 "CALL SYSPROC.SYSINSTALLOBJECTS('EXPLAIN', 'C', NULL, CURRENT SCHEMA)"

# 2. Capture compile-only plan
db2 "SET CURRENT EXPLAIN MODE = EXPLAIN"
db2 "SELECT C.cust_id, O.order_id, O.total_amt FROM app.customers C JOIN app.orders O ON C.cust_id = O.cust_id WHERE O.total_amt > 100"
db2 "SET CURRENT EXPLAIN MODE = NO"
db2 "CONNECT RESET"

# 3. Format latest plan and inspect Access Plan section
db2exfmt -d LABDB -1 -o /tmp/lab_exfmt.txt
grep -A 35 "Access Plan:" /tmp/lab_exfmt.txt

# 4. Cleanup temporary text output
rm -f /tmp/lab_exfmt.txt
```

**Expected Result:** `db2exfmt` formats the full operator tree, timeron cost, and scan/join predicates cleanly.

#### Safe Failure Drill:
- Test compile-only safety by enabling `SET CURRENT EXPLAIN MODE = EXPLAIN`, submitting a guarded DML statement such as `DELETE FROM app.orders WHERE 1 = 0` (or inspecting `EXPLAIN_INSTANCE`), and then immediately running `SET CURRENT EXPLAIN MODE = NO`—verifying Db2 writes the access plan without executing the DML. (Also note: running `MODE = EXPLAIN` in a schema lacking `EXPLAIN_*` tables safely fails with `SQL0219N` until `SYSINSTALLOBJECTS` is run.)

#### Cleanup / Reset:
- Ensure `SET CURRENT EXPLAIN MODE = NO` is active, run `db2 "CONNECT RESET"`, and verify `/tmp/lab_exfmt.txt` was removed (`rm -f /tmp/lab_exfmt.txt`). If needed, prune test entries from `EXPLAIN_INSTANCE` (`DELETE FROM EXPLAIN_INSTANCE WHERE EXPLAIN_TIME > CURRENT TIMESTAMP - 1 HOUR`).

#### Explanation:
- `SET CURRENT EXPLAIN MODE = EXPLAIN` captures full optimizer plans for any SQL (including DML) without execution, and `db2exfmt` formats the tree bottom-up so `TBSCAN` vs `IXSCAN` bottlenecks stand out immediately.

---

## 9. Check Understanding

1. **Why is `SET CURRENT EXPLAIN MODE = EXPLAIN` safer than `YES` when diagnosing a slow production `DELETE` or `UPDATE`?**  
   *Answer:* `MODE = EXPLAIN` runs the SQL compiler and saves the complete access plan into the `EXPLAIN_*` tables **without actually executing the DML statement**, preventing accidental data modification or production lock contention.

2. **In a `db2exfmt` access plan tree, what is the difference between `IXSCAN` alone and `IXSCAN` feeding into `FETCH`?**  
   *Answer:* `IXSCAN` alone means the query was satisfied completely from index leaf pages (**Index-Only Scan**—zero table page reads). `IXSCAN -> FETCH` means the index located matching Row IDs (`RIDs`), and `FETCH` had to read additional non-indexed columns from the underlying table pages.

3. **How do you see *actual* runtime row counts alongside optimizer estimates in `db2exfmt`?**  
   *Answer:* Enable `SECTION_ACTUALS BASE` in `DB CFG`, execute the query (or let the app run it), and explain it directly from the package cache using `CALL SYSPROC.EXPLAIN_FROM_SECTION(...)` before running `db2exfmt`.

---

## 10. Look It Up Later

### EXPLAIN & `db2exfmt` Quick Reference:
- [ ] Install EXPLAIN tables: `CALL SYSPROC.SYSINSTALLOBJECTS('EXPLAIN', 'C', NULL, CURRENT SCHEMA)`.
- [ ] Compile-only explain: `SET CURRENT EXPLAIN MODE = EXPLAIN` -> `<SQL>` -> `SET CURRENT EXPLAIN MODE = NO`.
- [ ] Format latest plan: `db2exfmt -d <DB> -1 -o /tmp/plan.txt`.
- [ ] Capture live runtime actuals: `UPDATE DB CFG FOR <DB> USING SECTION_ACTUALS BASE IMMEDIATE` + `EXPLAIN_FROM_SECTION`.
- [ ] Core operators: `TBSCAN` (full scan), `IXSCAN` (index scan), `FETCH` (table lookup), `NLJOIN` (nested loop), `HSJOIN` (hash join), `TQ` (DPF queue).

### Related Lessons:
- [H-01: Baselines, Workload Measurement, and Time-Spent Model](H-01-baselines-workload-time-spent-isolation.md)
- [H-03: Statistics, Cardinality, Skew, and Optimizer Rebind](H-03-statistics-cardinality-skew-reopt-rebind.md)
- [H-04: Index and Query Design, Read/Write Costs](H-04-index-query-design-read-write-costs.md)

### Authoritative References:
- [IBM Documentation: db2exfmt — Explain table format command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2exfmt-explain-table-format-command)
- [IBM Documentation: EXPLAIN command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-explain)
