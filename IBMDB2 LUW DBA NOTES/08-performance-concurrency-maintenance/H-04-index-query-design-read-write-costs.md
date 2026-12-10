# H-04: Index and Query Design, Read/Write Costs, and Measured Plan Changes

```
Lesson ID: H-04
Domain: 08-performance-concurrency-maintenance
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical B-tree index semantics, Equality-then-Range key ordering, `INCLUDE` covering indexes, `COMPRESS YES`, and `SYSCAT.INDEXES.LASTUSED`.
  - DPF / pureScale: In DPF, unique indexes must be a superset of the table's distribution key (`DISTRIBUTE BY HASH`); in pureScale, right-growing monotonic indexes on high-insert tables can cause leaf-page latch contention (consider `RANDOM` or composite keys).
Required Authority: DBADM or INDEX privilege on table; SYSMON (`MON_GET_PKG_CACHE_STMT`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Design high-efficiency composite and **covering (`INCLUDE`) indexes**, eliminate **non-sargable SQL anti-patterns** (functions on indexed columns, leading wildcards, implicit type casts), balance **read speedups against write amplification** (`INSERT`/`UPDATE`/`DELETE`/`LOAD` cost), prune unused indexes via `SYSCAT.INDEXES.LASTUSED`, and prove impact via measured `MON_GET_PKG_CACHE_STMT` deltas.

**When to use:** Optimizing top SQL statements identified in `H-01`/`H-02`, eliminating expensive `FETCH` or `SORT` operators, or trimming bloated write-heavy tables that carry 10+ redundant indexes.

**Safest first step:** Always measure baseline `ROWS_READ`, `POOL_DATA_L_READS`, and `TOTAL_ACT_TIME` in `MON_GET_PKG_CACHE_STMT` (plus `db2exfmt` plan) **before** creating an index—and first check whether rewriting a non-sargable SQL predicate makes an *existing* index work with zero new write overhead!

---

## 2. Learn the Concept

### Index Scan Anatomy, Key Order & Write Amplification

```mermaid
flowchart LR
    subgraph Scans["Scan Cost Spectrum (Fastest -> Slowest)"]
        S1["1. Index-Only Scan (IXSCAN, no FETCH)\nCovering Index: (cust_id, order_dt) INCLUDE (total_amt)"]
        S2["2. Index + Table Lookup (IXSCAN -> FETCH)\nComposite Index: (cust_id, order_dt)"]
        S3["3. Full Table Scan (TBSCAN)\nNon-sargable: WHERE YEAR(order_dt) = 2026"]
    end

    subgraph WriteCost["Write Amplification Trade-Off"]
        W1["Every extra index requires:\n- B-tree leaf update on INSERT/DELETE\n- Update on indexed column change\n- Extra Transaction Log & Bufferpool RAM!"]
    end
```

### Critical Design Rules:
1. **Equality First, Range Second (The Golden Key Order Rule):**
   - For `WHERE status = 'P' AND order_dt >= '2026-12-01'`, index **`(status, order_dt)`** allows a tight single-range `Start/Stop Key` bracket inside B-tree leaves!
   - Reversing it to `(order_dt, status)` forces Db2 to scan *all* rows from `2026-12-01` onward regardless of `status`!
2. **Covering (`INCLUDE`) Indexes:**
   - Adding `INCLUDE (total_amt)` copies `total_amt` into leaf pages only (keeping intermediate B-tree branch nodes tiny!). A query selecting `SUM(total_amt)` executes an **Index-Only Scan (`IXSCAN` with zero `FETCH`)**, cutting I/O by 80–95%.
3. **Non-Sargable Predicates (Index Killers):**
   - Wrapping a column in a function: `WHERE YEAR(order_dt) = 2026` disables B-tree `Start/Stop Key` matching! Rewrite as sargable range: `WHERE order_dt >= '2026-01-01' AND order_dt < '2027-01-01'`.
   - Implicit type mismatch: Comparing a `VARCHAR` column to an integer literal (`WHERE acct_no = 12345`) forces Db2 to inject `DECFLOAT(acct_no)`—disabling the index! Always match types (`WHERE acct_no = '12345'`).
   - Leading wildcard: `WHERE email LIKE '%@example.com'`.
4. **Unused Index Pruning (`SYSCAT.INDEXES.LASTUSED`):** Every index slows down `INSERT`/`UPDATE`/`DELETE` and `LOAD`. Query `SYSCAT.INDEXES.LASTUSED` (note: also watch `INDEX_ONLY` / unique constraints before dropping!) to retire dead indexes safely.

---

## 3. Choose an Approach

| Optimization Option | Read Speedup | Write Overhead | Best Suited For | Avoid When |
|---|---|---|---|---|
| **Rewrite Non-Sargable SQL** | Massive (`TBSCAN` -> `IXSCAN`) | **Zero!** | `YEAR(col)`, `UPPER(col)`, type mismatches | SQL cannot be changed in third-party binary (use expression index!) |
| **Composite Index `(eq_col, range_col)`** | High (tight bracket scan) | Low–Medium | Equality + range filters + `ORDER BY` sort avoidance | Column already leading key of existing composite index |
| **Covering `INCLUDE` Index** | Highest (eliminates `FETCH`) | Medium (wider leaf pages) | Hot OLTP queries fetching 1–3 extra payload columns | Including wide `VARCHAR(2000)` text blobs in `INCLUDE` |
| **Expression-Based Index** | High | Medium | Third-party SQL forcing `UPPER(email)` | Native SQL can easily be fixed cleanly |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Capture Before Baseline ]
   - Query MON_GET_PKG_CACHE_STMT for ROWS_READ, TOTAL_ACT_TIME, NUM_EXECUTIONS.
   - Save db2exfmt baseline plan.
         │
         ▼
[ Phase 2: Check Existing Indexes & Sargability ]
   - Inspect SYSCAT.INDEXES (COLNAMES, LASTUSED).
   - Check db2exfmt "Optimized Statement" & "Predicates" for implicit casts or functions!
         │
         ▼
[ Phase 3: Apply Minimal Change (SQL Rewrite OR Index) ]
   - Prefer sargable SQL rewrite first; otherwise create (eq, range) INCLUDE (...) index.
   - Run RUNSTATS on table/indexes so optimizer sees the new index!
         │
         ▼
[ Phase 4: Measure After Baseline & Monitor Writes ]
   - Re-explain (verify IXSCAN, no FETCH, lower Timerons).
   - Compare MON_GET_PKG_CACHE_STMT ROWS_READ & AVG_MS, plus batch INSERT throughput.
```

---

## 5. Do the Work

### Branch 1: Refactor Non-Sargable Query, Deploy Covering `INCLUDE` Index, and Measure Impact
*Target:* Db2 CLP on `LABDB`  
*Identity:* `db2inst1`  
*Required Authority:* `DBADM` or `INDEX` privilege

#### Step 1: Precheck Existing Indexes & Baseline Package Cache Metrics
```bash
# 1. Inspect existing indexes and last used dates on APP.ORDERS
db2 "SELECT INDNAME, COLNAMES, UNIQUERULE, LASTUSED \
     FROM SYSCAT.INDEXES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"

# 2. Capture baseline query stats
db2 "SELECT NUM_EXECUTIONS, TOTAL_ACT_TIME, ROWS_READ, ROWS_RETURNED \
     FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL, NULL, NULL, -2)) \
     WHERE STMT_TEXT LIKE '%app.orders%' ORDER BY TOTAL_ACT_TIME DESC FETCH FIRST 3 ROWS ONLY"
```

#### Step 2: Scoped Execution — Create Composite Covering Index + Runstats
```bash
# 1. Create covering index (Equality: cust_id -> Range: order_dt -> Payload: INCLUDE total_amt)
#    ALLOW WRITE ACCESS keeps table online during index build in Db2 12.1!
db2 "CREATE INDEX app.ix_ord_cust_dt_inc \
     ON app.orders (cust_id ASC, order_dt DESC) \
     INCLUDE (total_amt) \
     COMPRESS YES ALLOW REVERSE SCANS"

# 2. Update statistics for the new index
db2 "RUNSTATS ON TABLE app.orders FOR INDEX app.ix_ord_cust_dt_inc DETAILED"
```

#### Step 3: Expected Result
- Index builds cleanly (`DB20000I`); subsequent queries matching `(cust_id, order_dt)` selecting `total_amt` execute via `IXSCAN` with zero `FETCH`!

#### Step 4: Postcheck Verification — Confirm Sargable SQL & Measured Plan Change
```bash
# Test sargable range predicate (instead of YEAR(order_dt) = 2026!)
db2 "SET CURRENT EXPLAIN MODE = EXPLAIN"
db2 "SELECT SUM(total_amt) FROM app.orders \
     WHERE cust_id = 1001 AND order_dt >= '2026-01-01' AND order_dt < '2027-01-01'"
db2 "SET CURRENT EXPLAIN MODE = NO"
```
Verify in `db2exfmt -d LABDB -1` that `IXSCAN` uses `APP.IX_ORD_CUST_DT_INC` with **zero `FETCH`** and **zero `SORT`**!

#### Step 5: Safe Cleanup / Index Retirement & Design Advisor (`db2advis` / `db2batch`)
Before dropping an unused index (`LASTUSED` old):
```bash
# Confirm it is NOT enforcing a Primary Key / Unique constraint (UNIQUERULE = 'D') and check MON_GET_INDEX!
db2 "SELECT INDNAME, INDEX_SCANS FROM TABLE(MON_GET_INDEX('APP', 'ORDERS', -2)) AS M \
     JOIN SYSCAT.INDEXES I ON M.IID = I.IID WHERE I.TABSCHEMA='APP' AND I.TABNAME='ORDERS'"
```
For complex multi-table workloads, use Db2's **Design Advisor (`db2advis`)** to evaluate candidate indexes/MQTs against a workload file, and benchmark exact before/after execution times using **`db2batch`**:
```bash
# Recommend indexes for a workload SQL file (-m I = indexes, -n = no catalog changes):
db2advis -d LABDB -i /tmp/workload.sql -m I -o /tmp/advis_recommend.sql

# Benchmark SQL elapsed/CPU times across repeated runs:
db2batch -d LABDB -f /tmp/workload.sql -r /tmp/bench_before.txt -o p 2
```

#### Step 6: Rollback / Escalation Boundary
- **Rollback:** If the newly created index `app.ix_ord_cust_dt_inc` degrades batch `INSERT`/`LOAD` throughput or fails to improve the target plan, drop it online (`db2 "DROP INDEX app.ix_ord_cust_dt_inc"`) and verify `MON_GET_PKG_CACHE_STMT`.
- **Escalation Boundary:** Never drop `UNIQUERULE IN ('P', 'U')` constraint-backing indexes, and escalate before retiring any legacy non-unique index unless `SYSCAT.INDEXES.LASTUSED` and `MON_GET_INDEX` confirm zero scans across a full month-end business cycle.

---

## 6. Worked Example

### Realistic Scenario: Eliminating Implicit Cast & `FETCH` Overhead
Query `SELECT total_amt FROM app.orders WHERE order_ref = 987654` (`order_ref` is `VARCHAR(20)`) took `420 ms` per execution.

```text
# 1. Before: db2exfmt Predicates section showed:
#    Residual Predicate: DECFLOAT(Q1.ORDER_REF) = 987654  <-- Implicit type cast disabled IX_ORD_REF!
#    Operator: TBSCAN (5,000,000 rows read!)
#    MON_GET_PKG_CACHE_STMT: AVG_MS = 420.5, ROWS_READ = 5,000,000

# 2. Fix 1 (Zero new index!): Match VARCHAR type in SQL:
#    SELECT total_amt FROM app.orders WHERE order_ref = '987654'
#    Plan switches to IXSCAN(IX_ORD_REF) -> FETCH! AVG_MS drops 420.5 ms -> 2.1 ms!

# 3. Fix 2 (For hot composite query): Add INCLUDE (total_amt) to eliminate FETCH:
#    MON_GET_PKG_CACHE_STMT After: AVG_MS = 0.4 ms, ROWS_READ = 1 (Index-Only Scan!)
```

**Interpretation:**
- Inspecting the `db2exfmt` Predicate section caught the hidden `DECFLOAT(Q1.ORDER_REF)` implicit conversion immediately.
- Fixing the literal type to `'987654'` cut reads from 5,000,000 rows to 1 row without creating a single extra index!

---

## 7. Diagnose Problems

### Issue 1: Nightly Batch `INSERT` / `LOAD` Slows 4x After Adding "Just a Few More Indexes"
- **Symptom:** A table now has 12 indexes (several overlapping like `(A)`, `(A,B)`, `(A,B,C)`), and nightly batch insert time quadrupled.
- **Evidence Collection:**
  ```bash
  db2 "SELECT I.INDNAME, I.COLNAMES, I.LASTUSED, M.INDEX_SCANS \
       FROM SYSCAT.INDEXES I JOIN TABLE(MON_GET_INDEX('APP','ORDERS',-2)) M ON I.IID = M.IID \
       WHERE I.TABSCHEMA='APP' AND I.TABNAME='ORDERS'"
  ```
- **Diagnostic Signature:** `INDEX_SCANS = 0` and stale `LASTUSED` on redundant prefix indexes `(A)` and `(A,B)` when `(A,B,C)` already covers them!
- **Root Cause:** Every `INSERT` updates all 12 B-trees, generating 12x index log records and bufferpool dirty pages.
- **Safe Correction:**
  1. Consolidate redundant prefix indexes (e.g. `(A,B,C)` serves queries filtering on `(A)` or `(A,B)`!).
  2. Drop redundant non-unique indexes only after confirming `INDEX_SCANS = 0` across a full business cycle (including month-end!).
- **Recheck:** Measure batch `INSERT` elapsed time and verify `MON_GET_PKG_CACHE_STMT` read queries remain fast.
- **Unsafe Fix to Avoid:** Never drop `UNIQUERULE IN ('P', 'U')` indexes, and never drop indexes based on a 1-hour check that misses weekly/monthly batch jobs!

### Issue 2: `SORT` Operator Remains Even With Composite Index Present
- **Symptom:** `SELECT * FROM app.orders WHERE cust_id = 1001 ORDER BY order_dt DESC` still shows an expensive `SORT` above `IXSCAN` in `db2exfmt`.
- **Evidence Collection:** Check `SYSCAT.INDEXES.COLNAMES` (`+` = ASC vs `-` = DESC) and `db2exfmt` Sort properties.
- **Diagnostic Signature:** Index defined on `(cust_id ASC, order_dt ASC)` while query requests `ORDER BY order_dt DESC`, **without** `ALLOW REVERSE SCANS` (or mixed `ASC/DESC` sort order mismatch!).
- **Root Cause:** An index on `(A ASC, B ASC)` can be reverse-scanned for `(A = ? ORDER BY B DESC)` ONLY if created with `ALLOW REVERSE SCANS` (default in Db2 12.1), whereas `ORDER BY A ASC, B DESC` requires exact matching directional key `(A ASC, B DESC)`.
- **Safe Correction:** Align index column sort directions (`ASC`/`DESC`) to match the critical query's `ORDER BY` clause.
- **Recheck:** Confirm `SORT` disappears in `db2exfmt`.
- **Unsafe Fix to Avoid:** Never raise `SORTHEAP` wildly to hide an avoidable `SORT` that a properly ordered index eliminates completely.

---

## 8. Practice

### Guided Lab: Compare `TBSCAN`, `IXSCAN+FETCH`, and Covering `INCLUDE` Index Plans

#### Lab Objectives:
1. Create a test table and observe `TBSCAN` via `db2exfmt`.
2. Add a covering `INCLUDE` index and measure the plan change (`IXSCAN` without `FETCH`).
3. Verify `SYSCAT.INDEXES.LASTUSED` and `MON_GET_INDEX`.

#### Step-by-Step Procedure:
```bash
# 1. Connect and create sample table
db2 "CONNECT TO LABDB"
db2 "CREATE TABLE app.ix_lab (id INT NOT NULL, cust_id INT NOT NULL, dt DATE NOT NULL, amt DECIMAL(10,2))"
db2 "INSERT INTO app.ix_lab WITH t(n) AS (VALUES(1) UNION ALL SELECT n+1 FROM t WHERE n<5000) SELECT n, MOD(n,50), CURRENT DATE - MOD(n,30) DAYS, 99.50 FROM t"
db2 "RUNSTATS ON TABLE app.ix_lab WITH DISTRIBUTION AND DETAILED INDEXES ALL"

# 2. Explain BEFORE index (Expect TBSCAN)
db2 "SET CURRENT EXPLAIN MODE = EXPLAIN"
db2 "SELECT SUM(amt) FROM app.ix_lab WHERE cust_id = 10 AND dt >= CURRENT DATE - 7 DAYS"
db2 "SET CURRENT EXPLAIN MODE = NO"
db2exfmt -d LABDB -1 -o /tmp/plan_before.txt

# 3. Create covering INCLUDE index (Equality: cust_id, Range: dt, Payload: INCLUDE amt)
db2 "CREATE INDEX app.ix_lab_cov ON app.ix_lab (cust_id, dt) INCLUDE (amt)"
db2 "RUNSTATS ON TABLE app.ix_lab FOR INDEX app.ix_lab_cov DETAILED"

# 4. Explain AFTER index (Expect IXSCAN with ZERO FETCH!)
db2 "SET CURRENT EXPLAIN MODE = EXPLAIN"
db2 "SELECT SUM(amt) FROM app.ix_lab WHERE cust_id = 10 AND dt >= CURRENT DATE - 7 DAYS"
db2 "SET CURRENT EXPLAIN MODE = NO"
db2exfmt -d LABDB -1 -o /tmp/plan_after.txt

# 5. Compare Total Cost & Operators, then cleanup
grep -E "Total Cost|TBSCAN|IXSCAN|FETCH" /tmp/plan_before.txt /tmp/plan_after.txt
db2 "DROP TABLE app.ix_lab"
rm -f /tmp/plan_before.txt /tmp/plan_after.txt
```

**Expected Result:** `plan_before.txt` shows `TBSCAN`; `plan_after.txt` shows `IXSCAN` with zero `FETCH` and sharply lower cost.

#### Safe Failure Drill:
- Before running `DROP TABLE app.ix_lab`, explain a non-sargable predicate against the indexed table (`SET CURRENT EXPLAIN MODE = EXPLAIN`, `SELECT SUM(amt) FROM app.ix_lab WHERE cust_id = 10 AND YEAR(dt) = 2026`, `SET CURRENT EXPLAIN MODE = NO`) and inspect `db2exfmt`: wrapping `dt` in `YEAR()` disables index range bracketing on `dt`, demonstrating why sargable predicates matter as much as index design.

#### Cleanup / Reset:
- Ensure `SET CURRENT EXPLAIN MODE = NO`, drop the lab table (`db2 "DROP TABLE app.ix_lab"`), run `db2 "CONNECT RESET"`, and delete temporary files (`rm -f /tmp/plan_before.txt /tmp/plan_after.txt`).

#### Explanation:
- Creating `(cust_id, dt) INCLUDE (amt)` matches equality first (`cust_id`), range second (`dt`), and satisfies `SUM(amt)` directly from index leaf pages (`IXSCAN` without `FETCH`), cutting I/O dramatically.

---

## 9. Check Understanding

1. **For query `WHERE dept_id = 40 AND hire_date >= '2025-01-01'`, why is `(dept_id, hire_date)` dramatically faster than `(hire_date, dept_id)`?**  
   *Answer:* Putting the equality predicate (`dept_id`) first jumps directly to Department `40`'s contiguous slice of leaf pages, then scans only dates `>= '2025-01-01'`. Putting the range predicate (`hire_date`) first forces scanning all employees across every department hired since 2025 just to filter `dept_id = 40`.

2. **Why does `WHERE YEAR(order_dt) = 2026` prevent using a standard index on `order_dt`, and how should you rewrite it?**  
   *Answer:* Wrapping `order_dt` inside `YEAR()` makes it non-sargable—the B-tree holds raw dates, not `YEAR()` outputs, so Db2 cannot compute `Start/Stop` leaf brackets. Rewrite it as an open-closed range: `WHERE order_dt >= '2026-01-01' AND order_dt < '2027-01-01'`.

3. **What is the trade-off of adding 8 extra indexes to a heavily updated OLTP table?**  
   *Answer:* Read `SELECT` queries may speed up, but every `INSERT`, `UPDATE`, and `DELETE` incurs **write amplification**—updating all 8 B-trees, generating extra transaction log records, consuming extra bufferpool RAM, and slowing down `LOAD` and `REORG`.

---

## 10. Look It Up Later

### Index & Query Design Quick Reference:
- [ ] Key order: **Equality columns first, Range columns second, `INCLUDE (payload)` for Index-Only Scan**.
- [ ] Check index usage: `SELECT INDNAME, LASTUSED FROM SYSCAT.INDEXES` + `MON_GET_INDEX('<S>','<T>',-2)`.
- [ ] Fix non-sargable SQL: Replace `YEAR(dt)=2026` with `dt >= '2026-01-01' AND dt < '2027-01-01'`; match string/int types (`= '123'` not `= 123`).
- [ ] Always run `RUNSTATS` after `CREATE INDEX` and verify in `db2exfmt` + `MON_GET_PKG_CACHE_STMT`.

### Related Lessons:
- [C-02: Schemas, Tables, Types, Indexes, and Constraints](../03-sql-catalogs-storage-utilities/C-02-schemas-tables-types-indexes-constraints.md)
- [H-02: Compilation, Access Plans, EXPLAIN, and `db2exfmt`](H-02-compilation-access-plans-explain-db2exfmt.md)
- [H-03: Statistics, Cardinality, Skew, and Optimizer Rebind](H-03-statistics-cardinality-skew-reopt-rebind.md)

### Authoritative References:
- [IBM Documentation: db2advis — Db2 Design Advisor](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2advis-db2-design-advisor)
- [IBM Documentation: db2exfmt — Explain table format command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2exfmt-explain-table-format-command)
