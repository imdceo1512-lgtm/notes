# H-03: Statistics, Cardinality, Skew, Parameter Markers, Optimizer Choices, and Rebind

```
Lesson ID: H-03
Domain: 08-performance-concurrency-maintenance
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical RUNSTATS distribution/column-group options, `STATISTICS PROFILE`, `REOPT NONE/ONCE/ALWAYS`, and `REBIND PACKAGE`.
  - DPF / pureScale: In DPF, `RUNSTATS` runs on one partition and extrapolates globally; in pureScale, run `RUNSTATS` from any member.
Required Authority: DBADM, SQLADM, or CONTROL/LOAD on table (`RUNSTATS`); BIND/DBADM (`REBIND PACKAGE`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Give the Db2 Cost-Based Optimizer accurate cardinality estimates by collecting **distribution statistics (`WITH DISTRIBUTION` frequent values & quantiles)** and **column-group statistics** for correlated columns, resolving parameter-marker (`?`) skew blindness via **`REOPT ONCE` / `REOPT ALWAYS`**, persisting repeatable options with **`SET PROFILE ONLY`**, and refreshing static packages via **`REBIND PACKAGE`**.

**When to use:** When `db2exfmt` shows massive gaps between **Estimated Rows** and **Actual Rows**, when a skewed status/region column triggers the wrong join (`NLJOIN` vs `HSJOIN`), or when static SQL packages cling to outdated pre-index plans.

**Safest first step:** Check `STATS_TIME` and `CARD` in `SYSCAT.TABLES`, plus `COLCARD` / distribution stats in `SYSCAT.COLDIST`, before forcing optimizer hints or rewriting working SQL!

---

## 2. Learn the Concept

### Why Basic `RUNSTATS` Fails on Skewed & Correlated Columns

Basic `RUNSTATS ON TABLE app.orders` only stores table row count (`CARD`) and distinct column values (`COLCARD`). Without distribution stats, the optimizer assumes **every value occurs equally often (Uniformity Assumption)** and **every column is independent**!

```mermaid
flowchart TD
    Query["SQL: WHERE status = ? AND region = 'EU'"]
    
    subgraph WithoutStats["Uniformity & Independence Trap"]
        U1["Uniformity Guess:\n1M rows / 2 statuses = 500,000 rows!\n(Reality: 'OPEN' = 500 rows, 'CLOSED' = 999,500!)"]
        U2["Independence Guess:\nMultiplies P(city='Paris') * P(country='FR')\n-> Underestimates 100x -> Picks disastrous NLJOIN!"]
    end

    subgraph WithStats["Accurate Optimizer Inputs"]
        D1["WITH DISTRIBUTION:\nSYSCAT.COLDIST records exact Freq & Quantiles"]
        D2["COLUMN GROUP ((city, country)):\nRecords joint distinct count (COLGROUPCARD)"]
        D3["REOPT ONCE / ALWAYS:\nRe-optimizes '?' parameter markers using real bind values!"]
    end

    Query --> WithoutStats
    Query --> WithStats
```

### Critical Concepts:
1. **Distribution Statistics (`WITH DISTRIBUTION DEFAULT NUM_FREQVALUES 20 NUM_QUANTILES 50`):**
   - Captures the top N most frequent values (`FREQVALUE` in `SYSCAT.COLDIST`) and N quantile range boundaries (vital for skewed `status` flags or date ranges like `order_dt >= '2026-12-01'`).
2. **Column Group Statistics (`AND COLUMNS ((col1, col2))`):**
   - Fixes the Independence Assumption when two columns correlate strongly (e.g., `make='Honda' AND model='Civic'`, or `region` + `status`). Without a column group, the optimizer multiplies selectivities and underestimates rows by orders of magnitude!
3. **Parameter Marker (`?`) Blindness & `REOPT`:**
   - When an application sends `WHERE status = ?`, the compiler doesn't know at prepare time whether `?` is `'OPEN'` (50 rows -> wants `IXSCAN`) or `'CLOSED'` (999,500 rows -> wants `TBSCAN`/`HSJOIN`)!
   - **`REOPT NONE`** (default): Compiles once using average uniformity guesses, ignores `?` bind values forever.
   - **`REOPT ONCE`:** Delays compilation until the *first* execution binds real values, caches that plan for subsequent runs.
   - **`REOPT ALWAYS`:** Re-optimizes on *every* execution using exact bind values (vital for complex skewed analytical/reporting queries; avoid on ultra-high-frequency 10,000 TPS OLTP!).
4. **`STATISTICS PROFILE` (`SET PROFILE ONLY` / `USE PROFILE`):** Saves your custom distribution + column-group options inside `SYSCAT.TABLES.STATISTICS_PROFILE` so `AUTO_RUNSTATS` and cron jobs never accidentally overwrite them with basic `RUNSTATS`!

---

## 3. Choose an Approach

| Skew / Optimizer Symptom | Recommended Solution | Option / Syntax | Caution |
|---|---|---|---|
| **Literal query picks wrong plan on skewed column** | Collect **Distribution Stats** | `RUNSTATS ... WITH DISTRIBUTION AND SAMPLED DETAILED INDEXES ALL` | Always save as `USE PROFILE` so auto-runstats keeps it |
| **Multi-column predicate vastly underestimates rows** | Collect **Column-Group Stats** | `RUNSTATS ... ON ALL COLUMNS AND COLUMNS ((c1, c2))` | Only add column groups for genuinely correlated filter pairs |
| **Parameterized (`?`) query flips slowly for rare vs common values** | **`REOPT ONCE`** or **`REOPT ALWAYS`** | `REBIND PACKAGE ... REOPT ALWAYS` (or `DB2_REOPT_...` / optimization profile) | Never put `REOPT ALWAYS` on 10,000 TPS sub-ms OLTP queries (adds compile CPU) |
| **Static SQL package ignores new index / fresh stats** | **`REBIND PACKAGE`** | `REBIND PACKAGE <schema>.<pkg> RESOLVE ANY` | Requires `BIND` / `DBADM`; run during low load or via `db2rbind` |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Inspect Current Catalog Stats & Skew ]
   - Query SYSCAT.TABLES (CARD, STATS_TIME) & SYSCAT.COLUMNS (COLCARD, NUMNULLS).
   - Query SYSCAT.COLDIST to verify if distribution stats exist.
         │
         ▼
[ Phase 2: Collect Rich Stats & Save Profile ]
   - Run RUNSTATS ON TABLE ... ON ALL COLUMNS AND COLUMNS ((c1, c2))
     WITH DISTRIBUTION DEFAULT NUM_FREQVALUES 20 NUM_QUANTILES 50
     AND SAMPLED DETAILED INDEXES ALL ALLOW WRITE ACCESS SET PROFILE.
         │
         ▼
[ Phase 3: Rebind Static Packages / Apply REOPT (If Parameterized Skew) ]
   - Static SQL: REBIND PACKAGE app.PKG_BATCH REOPT ALWAYS.
   - Dynamic SQL: Flush package cache for table (RUNSTATS invalidates cached dynamic plans automatically!).
         │
         ▼
[ Phase 4: Re-Explain & Verify Plan Switch ]
   - Run db2exfmt / EXPLAIN_FROM_SECTION -> Confirm Est Rows ≈ Actual Rows.
```

---

## 5. Do the Work

### Branch 1: Collect Distribution & Column-Group Stats, Save Profile, and Rebind
*Target:* Db2 CLP on `LABDB`  
*Identity:* `db2inst1`  
*Required Authority:* `DBADM`, `SQLADM`, or `CONTROL`

#### Step 1: Precheck Existing Table Stats and Distribution Entries
```bash
# Check table stats timestamp and existing statistics profile
db2 "SELECT TABNAME, CARD, STATS_TIME, SUBSTR(STATISTICS_PROFILE, 1, 80) AS PROFILE \
     FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"

# Check if distribution statistics exist for STATUS column
db2 "SELECT COLNAME, TYPE, SEQNO, VALCOUNT, COLVALUE \
     FROM SYSCAT.COLDIST WHERE TABSCHEMA='APP' AND TABNAME='ORDERS' AND COLNAME='STATUS'"
```

#### Step 2: Scoped Execution — Run Rich `RUNSTATS`, Save Profile & Rebind Package
```bash
# 1. Collect distribution + column group ((cust_id, status)) + sampled detailed index stats,
#    and persist the command as the table's official STATISTICS PROFILE!
db2 "RUNSTATS ON TABLE app.orders \
     ON ALL COLUMNS AND COLUMNS ((cust_id, status)) \
     WITH DISTRIBUTION DEFAULT NUM_FREQVALUES 20 NUM_QUANTILES 50 \
     AND SAMPLED DETAILED INDEXES ALL \
     ALLOW WRITE ACCESS SET PROFILE"

# 2. If static SQL packages need re-optimization (with optional REOPT ONCE/ALWAYS):
db2 "REBIND PACKAGE app.PKG_ORDERS REOPT ONCE"

# 3. Advanced Optimizer Controls:
# - Optimization Profiles (OPTPROFILE): XML guidelines overriding join order/index choice for stubborn SQL
#   db2 "SET CURRENT OPTIMIZATION PROFILE = 'APP.PROF_ORDERS'"
# - Updatable SYSSTAT.* views (exported via db2look -m) to simulate Production table sizes inside tiny QA DBs!
#   SELECT TABNAME, CARD FROM SYSSTAT.TABLES WHERE TABSCHEMA='APP'
```

#### Step 3: Expected Result
- `RUNSTATS` finishes with `DB20000I` and **automatically invalidates dependent dynamic SQL in package cache** so next execution compiles with the new statistics!
- `SYSCAT.TABLES.STATISTICS_PROFILE` now stores the exact command for future `RUNSTATS ... USE PROFILE` and `AUTO_RUNSTATS`.

#### Step 4: Postcheck Verification
```bash
# Verify frequency values populated in SYSCAT.COLDIST and colgroup in SYSCAT.COLGROUPS
db2 "SELECT COLNAME, TYPE, COLVALUE, VALCOUNT FROM SYSCAT.COLDIST WHERE TABSCHEMA='APP' AND TABNAME='ORDERS' AND TYPE='F'"
db2 "SELECT COLGROUPCARD, NUMCOLUMNS FROM SYSCAT.COLGROUPS WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"
```

#### Step 5: Rollback / Escalation Boundary
- Always record the previous `STATISTICS_PROFILE` from `SYSCAT.TABLES` (Step 1) before overwriting it with `SET PROFILE`.
- **Rollback:** If `REOPT ALWAYS` causes `TOTAL_COMPILE_TIME` CPU spikes, revert immediately via `db2 "REBIND PACKAGE app.PKG_ORDERS REOPT NONE"` (or `REOPT ONCE`). To remove a custom statistics profile, run `db2 "RUNSTATS ON TABLE app.orders UNSET PROFILE"`.
- **Escalation Boundary:** If fresh distribution/column-group stats fail to fix a critical plan regression, capture `db2exfmt` before/after and escalate to evaluate an Optimization Guideline (`OPTPROFILE`) rather than disabling `AUTO_RUNSTATS` database-wide.

---

## 6. Worked Example

### Realistic Scenario: Fixing a Disastrous `NLJOIN` on Skewed `STATUS` Values
`app.orders` has 1,000,000 rows: `999,000` `'C'` (Closed) and `1,000` `'P'` (Pending). A query `WHERE status = ?` compiled on first run when `? = 'P'` (`REOPT ONCE` or initial literal `'P'`), locking an `IXSCAN -> NLJOIN` plan—then failed horribly when a batch ran `? = 'C'` (reading 999,000 rows one-by-one via index!).

```bash
# 1. Inspect skew in SYSCAT.COLDIST after WITH DISTRIBUTION:
[db2inst1@db2node01 ~]$ db2 "SELECT COLVALUE, VALCOUNT FROM SYSCAT.COLDIST WHERE TABSCHEMA='APP' AND TABNAME='ORDERS' AND COLNAME='STATUS' AND TYPE='F'"

COLVALUE   VALCOUNT
---------- --------------------
'C'                      999000
'P'                        1000

# 2. Rebind static batch package with REOPT ALWAYS so '?' adapts per bind value:
[db2inst1@db2node01 ~]$ db2 "REBIND PACKAGE app.PKG_ORD_BATCH REOPT ALWAYS"
DB20000I  The REBIND command completed successfully.

# Result:
# - When ? = 'P' -> Optimizer sees 1,000 rows -> Chooses IXSCAN + NLJOIN (fast!).
# - When ? = 'C' -> Optimizer sees 999,000 rows -> Switches to TBSCAN + HSJOIN (10x faster for 99.9% scan!).
```

**Interpretation:**
- Distribution statistics exposed the 999:1 skew (`'C'` vs `'P'`) in `SYSCAT.COLDIST`.
- `REOPT ALWAYS` allowed the optimizer to read the exact parameter marker value on each call and choose the right plan (`IXSCAN` vs `HSJOIN`) per execution!

---

## 7. Diagnose Problems

### Issue 1: `AUTO_RUNSTATS` Overwrote Custom Column-Group Stats Back to Basic Stats
- **Symptom:** A correlated multi-column query suddenly regresses back to a slow plan every Monday morning right after automatic maintenance runs.
- **Evidence Collection:**
  ```bash
  db2 "SELECT TABNAME, STATS_TIME, STATISTICS_PROFILE FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"
  db2 "SELECT * FROM SYSCAT.COLGROUPS WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"
  ```
- **Diagnostic Signature:** `STATISTICS_PROFILE` is `NULL`, and `SYSCAT.COLGROUPS` lost its custom column-group entry after `AUTO_RUNSTATS` ran!
- **Root Cause:** DBA ran manual `RUNSTATS ... ON COLUMNS ((c1, c2))` *without* `SET PROFILE`, so `AUTO_RUNSTATS` used default options and wiped out the custom column-group stats.
- **Safe Correction:**
  1. Re-run `RUNSTATS` with **`SET PROFILE`** (or `SET PROFILE ONLY`) so `STATISTICS_PROFILE` is saved in `SYSCAT.TABLES`!
  2. Future manual runs can simply invoke `RUNSTATS ON TABLE app.orders USE PROFILE`.
- **Recheck:** Verify `STATISTICS_PROFILE` is non-null in `SYSCAT.TABLES`.
- **Unsafe Fix to Avoid:** Never disable `AUTO_RUNSTATS` database-wide just because one table needed custom column groups—save a `STATISTICS_PROFILE` on that table instead!

### Issue 2: `REOPT ALWAYS` Causes High Compilation CPU Overhead on OLTP Queries
- **Symptom:** Enabling `REOPT ALWAYS` globally or on a high-frequency package causes `TOTAL_COMPILE_TIME` to spike to 40% of total CPU!
- **Evidence Collection:**
  ```bash
  db2 "SELECT TOTAL_COMPILATIONS, TOTAL_COMPILE_TIME, TOTAL_ACT_TIME FROM TABLE(MON_GET_DATABASE(-2))"
  ```
- **Diagnostic Signature:** Compile time jumps sharply for queries executing thousands of times per second.
- **Root Cause:** `REOPT ALWAYS` forces a full SQL compiler optimization on *every* execution, bypassing cached access plan reuse.
- **Safe Correction:** Reserve `REOPT ALWAYS` strictly for complex reporting/batch packages with severe parameter skew; keep high-TPS OLTP packages on `REOPT NONE` (or `REOPT ONCE`).
- **Recheck:** Monitor `TOTAL_COMPILE_TIME` drop back under `5%` of `TOTAL_ACT_TIME`.
- **Unsafe Fix to Avoid:** Never apply `REOPT ALWAYS` globally at the instance/database level for OLTP workloads.

---

## 8. Practice

### Guided Lab: Collect Distribution + Column-Group Statistics and Verify `STATISTICS_PROFILE`

#### Lab Objectives:
1. Run `RUNSTATS` with distribution (`NUM_FREQVALUES`, `NUM_QUANTILES`) and column groups (`((cust_id, status))`).
2. Persist the profile via `SET PROFILE` and verify `SYSCAT.COLDIST` and `SYSCAT.COLGROUPS`.
3. Re-run using `USE PROFILE`.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB
db2 "CONNECT TO LABDB"

# 2. Run rich RUNSTATS and save profile
db2 "RUNSTATS ON TABLE app.orders \
     ON ALL COLUMNS AND COLUMNS ((cust_id, status)) \
     WITH DISTRIBUTION DEFAULT NUM_FREQVALUES 20 NUM_QUANTILES 50 \
     AND SAMPLED DETAILED INDEXES ALL \
     ALLOW WRITE ACCESS SET PROFILE"

# 3. Verify profile persisted and stats populated
db2 "SELECT TABNAME, CARD, STATS_TIME, SUBSTR(STATISTICS_PROFILE, 1, 90) AS PROFILE FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"
db2 "SELECT COLNAME, TYPE, COUNT(*) AS BUCKETS FROM SYSCAT.COLDIST WHERE TABSCHEMA='APP' AND TABNAME='ORDERS' GROUP BY COLNAME, TYPE"
db2 "SELECT COLGROUPCARD FROM SYSCAT.COLGROUPS WHERE TABSCHEMA='APP' AND TABNAME='ORDERS'"

# 4. Run repeatable future collection via USE PROFILE
db2 "RUNSTATS ON TABLE app.orders USE PROFILE"
db2 "CONNECT RESET"
```

**Expected Result:** `STATISTICS_PROFILE` is stored cleanly in `SYSCAT.TABLES`, and `USE PROFILE` replays the exact custom options.

#### Safe Failure Drill:
- Compare `SYSCAT.COLDIST` bucket counts and `SYSCAT.COLGROUPS` before vs. after `SET PROFILE`: observe how running a bare `RUNSTATS ON TABLE app.orders` *without* `USE PROFILE` or `SET PROFILE` would drop custom frequency/quantile/column-group statistics back to basic `CARD`/`COLCARD` estimates.

#### Cleanup / Reset:
- Run `db2 "CONNECT RESET"`. If you want to revert `app.orders` to its prior statistics profile state after the lab, run `db2 "RUNSTATS ON TABLE app.orders UNSET PROFILE"` (otherwise retain the improved profile intentionally).

#### Explanation:
- Distribution (`NUM_FREQVALUES`, `NUM_QUANTILES`) and column-group (`((cust_id, status))`) statistics cure optimizer uniformity and independence errors, while `SET PROFILE` ensures `AUTO_RUNSTATS` preserves them automatically.

---

## 9. Check Understanding

1. **What optimizer flaw do Column-Group statistics (`AND COLUMNS ((c1, c2))`) solve?**  
   *Answer:* Without column groups, the optimizer assumes all columns are statistically independent (`P(A and B) = P(A) * P(B)`). For correlated columns (such as `country` and `city`, or `cust_id` and `status`), this vastly underestimates result cardinality, tricking the optimizer into picking `NLJOIN` for millions of rows. Column-group stats provide the true joint cardinality (`COLGROUPCARD`).

2. **Why is adding `SET PROFILE` to custom `RUNSTATS` commands essential in databases with `AUTO_RUNSTATS = ON`?**  
   *Answer:* Without `SET PROFILE`, `AUTO_RUNSTATS` does not know about your custom `NUM_FREQVALUES` or `COLUMNS ((c1, c2))` choices and will overwrite them with default basic statistics on its next scheduled run.

3. **When should you choose `REOPT ONCE` vs `REOPT ALWAYS`?**  
   *Answer:* Choose `REOPT ONCE` when the initial parameter value represents normal steady-state selectivity (compiles once with real bind value, then caches plan). Choose `REOPT ALWAYS` when consecutive calls flip drastically between rare and common skewed values (reporting/batch), and never on high-TPS sub-millisecond OLTP queries.

---

## 10. Look It Up Later

### Statistics & Optimizer Quick Reference:
- [ ] Check table stats & profile: `SELECT TABNAME, CARD, STATS_TIME, STATISTICS_PROFILE FROM SYSCAT.TABLES WHERE TABSCHEMA='<S>'`.
- [ ] Check skewed distributions: `SELECT COLNAME, TYPE, COLVALUE, VALCOUNT FROM SYSCAT.COLDIST WHERE TABSCHEMA='<S>' AND TABNAME='<T>'`.
- [ ] Rich RUNSTATS + Save Profile: `RUNSTATS ON TABLE <S>.<T> ON ALL COLUMNS AND COLUMNS ((c1,c2)) WITH DISTRIBUTION DEFAULT NUM_FREQVALUES 20 NUM_QUANTILES 50 AND SAMPLED DETAILED INDEXES ALL ALLOW WRITE ACCESS SET PROFILE`.
- [ ] Repeat via profile: `RUNSTATS ON TABLE <S>.<T> USE PROFILE`.
- [ ] Rebind static package: `REBIND PACKAGE <S>.<PKG> REOPT ONCE` (or `ALWAYS`).

### Related Lessons:
- [C-06: RUNSTATS, REORGCHK, Table and Index REORG](../03-sql-catalogs-storage-utilities/C-06-runstats-reorgchk-table-index-reorg.md)
- [C-07: Integrity, Pending States, and Package Maintenance](../03-sql-catalogs-storage-utilities/C-07-integrity-pending-states-exceptions-packages.md)
- [H-02: Compilation, Access Plans, EXPLAIN, and `db2exfmt`](H-02-compilation-access-plans-explain-db2exfmt.md)

### Authoritative References:
- [IBM Documentation: Collecting catalog statistics (RUNSTATS)](https://www.ibm.com/docs/en/db2/12.1?topic=statistics-collecting-catalog)
- [IBM Documentation: Rebinding existing packages (REBIND)](https://www.ibm.com/docs/en/db2/12.1?topic=command-rebinding-existing-packages-rebind)
