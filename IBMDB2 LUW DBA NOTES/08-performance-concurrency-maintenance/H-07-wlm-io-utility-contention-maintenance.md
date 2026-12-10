# H-07: Workload Management, I/O, Utility Contention, and Maintenance Tuning

```
Lesson ID: H-07
Domain: 08-performance-concurrency-maintenance
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical WLM DDL (`SERVICE SUPERCLASS`/`SUBCLASS`, `WORKLOAD`, `THRESHOLD`), `UTIL_IMPACT_LIMIT`, `NUM_IOSERVERS` (prefetchers), and `NUM_IOCLEANERS` (page cleaners).
  - DPF / pureScale: WLM workloads and thresholds operate seamlessly across all partitions/members (`ENFORCEMENT DATABASE` vs `MEMBER` scope).
Required Authority: WLMADM or DBADM (WLM DDL); SYSADM (`UTIL_IMPACT_LIMIT`); DBADM (`NUM_IOSERVERS`/`NUM_IOCLEANERS`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Protect mission-critical OLTP response times from runaway ad-hoc queries, concurrent batch storms, and heavy maintenance utilities (`BACKUP`/`RUNSTATS`) using **Db2 Workload Management (`WLM` Service Classes, Workloads, and Thresholds)**, **adaptive utility throttling (`UTIL_IMPACT_LIMIT`)**, and **background I/O tuning (`NUM_IOSERVERS`, `NUM_IOCLEANERS`)**.

**When to use:** Preventing runaway BI reports from saturating CPU/locks during business hours, bounding concurrency of ETL jobs, throttling `BACKUP`/`RUNSTATS` I/O contention, or tuning prefetcher/cleaner counts on fast NVMe arrays.

**Safest first step:** Map incoming sessions cleanly using `CREATE WORKLOAD` (matching `SESSION_USER`, `APPLNAME`, or `CLIENT_USERID`) into separate `SERVICE SUPERCLASS` buckets *before* enforcing `STOP EXECUTION` thresholds—never apply aggressive kill thresholds blindly to `SYSDEFAULTUSERCLASS` without excluding batch/admin IDs!

---

## 2. Learn the Concept

### WLM Classification, Thresholds & Background I/O Architecture

Without WLM, every query—whether a 2-ms checkout lookup or a rogue Cartesian-join Excel export—competes equally for CPU, bufferpools, and agents.

```mermaid
flowchart TD
    Conn["Incoming Client Connection\n(Session User, App Name, Client Host)"]
    
    subgraph WLMClassify["1. WLM Workload Evaluation (SYSCAT.WORKLOADS)"]
        W_OLTP["WORKLOAD wl_oltp\nAPPLNAME ('checkout_api')"]
        W_Batch["WORKLOAD wl_batch\nSESSION_USER ('SVC_ETL')"]
        W_Def["SYSDEFAULTUSERWORKLOAD\n(Ad-hoc / Catch-all)"]
    end

    subgraph Classes["2. Service Classes & Thresholds"]
        SC_OLTP["SERVICE CLASS sc_oltp\n(AGENT PRIORITY HIGH)\nThreshold: Runaway > 30s -> STOP"]
        SC_Batch["SERVICE CLASS sc_batch\n(AGENT PRIORITY LOW)\nThreshold: Max Concurrent = 4 (QUEUE)"]
        SC_Def["SYSDEFAULTUSERCLASS\nThreshold: ACTIVITYTOTALTIME > 10m -> STOP"]
    end

    subgraph IO["3. Background I/O & Utility Pacing"]
        Pref["NUM_IOSERVERS (AUTOMATIC)\nPrefetchers (db2pfchr)"]
        Clean["NUM_IOCLEANERS (AUTOMATIC)\nPage Cleaners (db2pclnr)"]
        Util["UTIL_IMPACT_LIMIT = 20%\nThrottles BACKUP/RUNSTATS"]
    end

    Conn --> WLMClassify
    W_OLTP --> SC_OLTP
    W_Batch --> SC_Batch
    W_Def --> SC_Def
```

### Critical Concepts:
1. **WLM Building Blocks (`WORKLOAD`, `SERVICE CLASS`, `THRESHOLD`):**
   - **`WORKLOAD`:** Classifier matching incoming connection attributes (`APPLNAME`, `SESSION_USER`, `CURRENT CLIENT_APPLNAME`) in `EVALUATION ORDER`. Routes the session to a target `SERVICE CLASS`.
   - **`SERVICE CLASS`:** Resource container controlling OS/EDU priority (`AGENT PRIORITY`) and prefetch priority, and isolating metrics in `MON_GET_SERVICE_SUBCLASS`.
   - **`THRESHOLD`:** Guardrail enforced automatically! Common actions:
     - **`STOP EXECUTION`** (throws `SQL4712N` immediately—ideal for runaway `ACTIVITYTOTALTIME > 10 MINUTES`).
     - **`CONTINUE` + `COLLECT ACTIVITY DATA`** (logs violation without killing the job—great for dry-run testing!).
     - **`CONCURRENTDBCOORDACTIVITIES > 4 AND QUEUEDACTIVITIES`:** Queues excess batch reports gracefully instead of failing them!
2. **Utility Throttling (`UTIL_IMPACT_LIMIT`):** Caps OLTP impact during `BACKUP` and `RUNSTATS` invoked with `UTIL_IMPACT_PRIORITY` (`F-04`).
3. **Prefetchers & Page Cleaners (`NUM_IOSERVERS`, `NUM_IOCLEANERS`):**
   - `AUTOMATIC` is optimal for almost all Linux/NVMe deployments. Only tune manually if `db2pd -edus` / `MON_GET_BUFFERPOOL` shows dirty-page victim steals (`POOL_DRTY_PG_STEAL_CLNS > 0`), indicating `NUM_IOCLEANERS` isn't flushing fast enough.
4. **Adaptive Workload Manager (`WLM_ADMISSION_CTRL`):**
   - For analytical/mixed workloads, Db2 12.1 supports Adaptive WLM (`UPDATE DB CFG USING WLM_ADMISSION_CTRL YES`), which automatically queues heavy queries based on actual CPU and sort/memory reservations instead of static counts. Note: `WLM_ADMISSION_CTRL = YES` requires fixed (non-`AUTOMATIC`) `SHEAPTHRES_SHR` and `SORTHEAP` so the admission controller knows the exact memory budget!

---

## 3. Choose an Approach

| Contention Scenario | Best Control | Enforcement Action | Caution |
|---|---|---|---|
| **Ad-hoc users running infinite `SELECT`s** | `THRESHOLD` on `SYSDEFAULTUSERCLASSES` (`ACTIVITYTOTALTIME > 10 MINUTES`) | `STOP EXECUTION` (`SQL4712N`) | First map legitimate batch jobs to their own `SERVICE CLASS`! |
| **20 BI reports launching at 09:00 AM** | `CONCURRENTDBCOORDACTIVITIES > 4` on `sc_bi` | `CONTINUE` with `QUEUE` (FIFO queue) | Set `MAX_QUEUE` / timeout so queued sessions don't exhaust `MAX_COORDAGENTS` |
| **Nightly `RUNSTATS`/`BACKUP` slowing OLTP** | `UTIL_IMPACT_LIMIT 20` + `UTIL_IMPACT_PRIORITY 20` | Dynamic I/O throttling | Remember `REORG` is NOT governed by `UTIL_IMPACT_LIMIT`—schedule `REORG` off-peak or `INPLACE PAUSE`! |
| **Dirty page steals stalling writes** | Ensure `NUM_IOCLEANERS AUTOMATIC` + `SOFTMAX` tuning | Aggressive background page cleaning | Verify `/db2data` SAN latency (`iostat -xz`) isn't the real root cause |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Observe & Classify Workloads ]
   - Inspect MON_GET_CONNECTION for CLIENT_APPLNAME & SESSION_AUTH_ID patterns.
         │
         ▼
[ Phase 2: Create Service Classes & Workloads ]
   - CREATE SERVICE CLASS sc_batch AGENT PRIORITY 10.
   - CREATE WORKLOAD wl_batch SESSION_USER ('SVC_ETL') SERVICE CLASS sc_batch.
         │
         ▼
[ Phase 3: Deploy Thresholds in Dry-Run (CONTINUE) First ]
   - Test threshold with CONTINUE + COLLECT ACTIVITY DATA before enabling STOP EXECUTION!
         │
         ▼
[ Phase 4: Enable STOP/QUEUE Enforcement & Monitor ]
   - ALTER THRESHOLD ... ENABLE; track breaches via WLM Thresholds event monitor / SQL4712N.
```

---

## 5. Do the Work

### Branch 1: Deploy WLM Service Class, Workload Classifier, and Runaway Threshold
*Target:* Db2 CLP on `LABDB`  
*Identity:* `db2inst1`  
*Required Authority:* `WLMADM` or `DBADM`

#### Step 1: Precheck Existing WLM Objects & I/O Parameters
```bash
# Inspect existing workloads, service classes, and thresholds
db2 "SELECT WORKLOADNAME, ENABLED, EVALUATIONORDER FROM SYSCAT.WORKLOADS"
db2 "SELECT THRESHOLDNAME, ENABLED, ENFORCEMENT FROM SYSCAT.THRESHOLDS"
db2 "GET DB CFG FOR LABDB" | grep -iE "NUM_IOSERVERS|NUM_IOCLEANERS"
```

#### Step 2: Scoped Execution — Separate Batch Workload & Protect Default Class
```bash
# 1. Create dedicated low-priority service class for ETL/Batch jobs
db2 "CREATE SERVICE CLASS sc_batch AGENT PRIORITY 10"

# 2. Classify SVC_ETL connections into sc_batch (before SYSDEFAULTUSERWORKLOAD!)
db2 "CREATE WORKLOAD wl_batch SESSION_USER ('SVC_ETL') POSITION BEFORE SYSDEFAULTUSERWORKLOAD SERVICE CLASS sc_batch"

# 3. Bound concurrency on sc_batch (max 4 active queries; queue extras instead of failing!)
db2 "CREATE THRESHOLD th_batch_conc FOR SERVICE CLASS sc_batch ACTIVITIES \
     ENFORCEMENT DATABASE \
     WHEN CONCURRENTDBCOORDACTIVITIES > 4 AND QUEUEDACTIVITIES UNBOUNDED \
     CONTINUE"

# 4. Kill runaway ad-hoc queries in default user class after 10 minutes
db2 "CREATE THRESHOLD th_runaway FOR SERVICE CLASS SYSDEFAULTUSERCLASSES ACTIVITIES \
     ENFORCEMENT DATABASE \
     WHEN ACTIVITYTOTALTIME > 10 MINUTES \
     STOP EXECUTION"
```

#### Step 3: Expected Result
- `SVC_ETL` sessions route cleanly to `sc_batch` (max 4 running concurrently, excess queued).
- Default ad-hoc queries exceeding 10 minutes abort automatically with `SQL4712N`.

#### Step 4: Postcheck Verification
```bash
# Verify active workload classification & dirty page steal counters
db2 "SELECT APPLICATION_HANDLE, WORKLOAD_NAME, SERVICE_SUPERCLASS_NAME \
     FROM TABLE(MON_GET_CONNECTION(NULL, -2))"

db2 "SELECT BP_NAME, POOL_DRTY_PG_STEAL_CLNS FROM TABLE(MON_GET_BUFFERPOOL('', -2))"
```

#### Step 5: Automatic Maintenance Policy (`AUTO_MAINT` / `AUTO_REORG` / `AUTO_RUNSTATS`) & Rollback / Escalation Boundary
Db2 12.1 includes built-in **Automatic Maintenance** governed by `DB CFG` hierarchy:
- `AUTO_MAINT` (master switch) -> `AUTO_TBL_MAINT` -> `AUTO_RUNSTATS` (recommended `ON` with `RUNSTATS ... SET PROFILE`!) and `AUTO_REORG` (use cautiously on 24/7 VLDBs—always bound inside an explicit offline/low-traffic maintenance window via `SYSPROC.AUTOMAINT_SET_POLICY`!), plus `AUTO_DB_BACKUP` (usually replaced by enterprise backup scheduler).
```bash
# Inspect automatic maintenance flags in DB CFG:
db2 "GET DB CFG FOR LABDB" | grep -iE "AUTO_MAINT|AUTO_TBL_MAINT|AUTO_RUNSTATS|AUTO_REORG|AUTO_DB_BACKUP"
```
If a WLM threshold impacts legitimate business traffic unexpectedly, disable it immediately (and drop test WLM objects in reverse dependency order if rolling back completely):
```bash
db2 "ALTER THRESHOLD th_runaway DISABLE"
db2 "ALTER THRESHOLD th_batch_conc DISABLE"
```
- **Escalation Boundary:** If disabling thresholds does not relieve CPU/I/O contention or `POOL_DRTY_PG_STEAL_CLNS` continues climbing alongside high disk `await`, escalate to storage/application teams rather than lowering `CHNGPGS_THRESH` aggressively.

---

## 6. Worked Example

### Realistic Scenario: Isolating a Runaway Report Without Blocking Nightly ETL
Ad-hoc Excel ODBC queries frequently lock up CPU for 45 minutes. Meanwhile, `SVC_ETL` runs legitimate 25-minute warehouse loads every night.

```bash
# 1. Inspect workload routing after creating wl_batch (BEFORE SYSDEFAULTUSERWORKLOAD):
[db2inst1@db2node01 ~]$ db2 "SELECT APPLICATION_HANDLE, SESSION_AUTH_ID, WORKLOAD_NAME, SERVICE_SUPERCLASS_NAME FROM TABLE(MON_GET_CONNECTION(NULL,-2))"

APPLICATION_HANDLE SESSION_AUTH_ID WORKLOAD_NAME            SERVICE_SUPERCLASS_NAME
------------------ --------------- ------------------------ ------------------------
               410 SVC_ETL         WL_BATCH                 SC_BATCH
               415 BI_ANALYST1     SYSDEFAULTUSERWORKLOAD   SYSDEFAULTUSERCLASS

# 2. At 10m01s, BI_ANALYST1's runaway Cartesian join hits th_runaway:
#    BI_ANALYST1 receives:
#    SQL4712N The threshold "TH_RUNAWAY" has been exceeded. Reason code "2". SQLSTATE=5U024

# 3. SVC_ETL in SC_BATCH runs past 10 minutes cleanly to completion in 22 minutes!
```

**Interpretation:**
- Creating `WL_BATCH` **before** `SYSDEFAULTUSERWORKLOAD` isolated `SVC_ETL` into `SC_BATCH`, protecting the legitimate 22-minute ETL job from `TH_RUNAWAY` (`SYSDEFAULTUSERCLASSES` only!).
- Meanwhile, the rogue Cartesian query in `SYSDEFAULTUSERCLASS` was cleanly terminated at 10 minutes (`SQL4712N`).

---

## 7. Diagnose Problems

### Issue 1: `SQL4712N` Breaks Legitimate Nightly Batch Job After Threshold Deployment
- **Symptom:** After creating `th_runaway` on `SYSDEFAULTUSERCLASSES`, the nightly billing job fails at 10 minutes with `SQL4712N The threshold "TH_RUNAWAY" has been exceeded`.
- **Evidence Collection:**
  ```bash
  db2 "SELECT WORKLOADNAME, EVALUATIONORDER, ENABLED FROM SYSCAT.WORKLOADS ORDER BY EVALUATIONORDER"
  db2 "SELECT THRESHOLDNAME, DOMAIN, PREDICATENAME, MAXVALUE FROM SYSCAT.THRESHOLDS"
  ```
- **Diagnostic Signature:** Billing job matched `SYSDEFAULTUSERWORKLOAD` because its `CREATE WORKLOAD` didn't match the billing `SESSION_USER` or `APPLNAME` (or was placed `POSITION LAST` after `SYSDEFAULTUSERWORKLOAD`!).
- **Root Cause:** Workload evaluation stops at the **first** matching workload; putting a specific workload after `SYSDEFAULTUSERWORKLOAD` means `SYSDEFAULTUSERWORKLOAD` (which matches everything!) intercepts it first!
- **Safe Correction:**
  1. Temporarily disable `th_runaway` (`ALTER THRESHOLD th_runaway DISABLE`) so billing finishes tonight.
  2. Fix workload position: `ALTER WORKLOAD wl_batch POSITION BEFORE SYSDEFAULTUSERWORKLOAD` (or verify `SESSION_USER` / `APPLNAME` attribute exact case!).
  3. Re-enable `th_runaway`.
- **Recheck:** Verify billing session shows `WORKLOAD_NAME = WL_BATCH` in `MON_GET_CONNECTION`.
- **Unsafe Fix to Avoid:** Never drop all WLM governance permanently because one batch user needed an exception—classify that batch user cleanly!

### Issue 2: Dirty Page Steals (`POOL_DRTY_PG_STEAL_CLNS > 0`) Stalling OLTP Writes
- **Symptom:** Write-heavy OLTP stalls periodically even with plenty of bufferpool memory.
- **Evidence Collection:**
  ```bash
  db2 "SELECT BP_NAME, POOL_DRTY_PG_STEAL_CLNS, POOL_LSN_GAP_CLNS FROM TABLE(MON_GET_BUFFERPOOL('', -2))"
  db2 "GET DB CFG FOR LABDB" | grep -iE "NUM_IOCLEANERS|SOFTMAX|CHNGPGS_THRESH"
  ```
- **Diagnostic Signature:** `POOL_DRTY_PG_STEAL_CLNS` is climbing rapidly (worker `db2agent`s are forced to write dirty pages synchronously to disk just to free a clean page!).
- **Root Cause:** `NUM_IOCLEANERS` is too low or `CHNGPGS_THRESH` is too high (e.g. `80%`), so `db2pclnr` isn't flushing dirty pages smoothly in the background.
- **Safe Correction:**
  1. Ensure `NUM_IOCLEANERS AUTOMATIC` and lower `CHNGPGS_THRESH` (e.g. `40`–`60`%) if write bursts overwhelm cleaners.
  2. Check `/db2data` `iostat -xz` to verify disk writes aren't bottlenecked.
- **Recheck:** Verify `POOL_DRTY_PG_STEAL_CLNS` delta drops to `0`.
- **Unsafe Fix to Avoid:** Do not set `CHNGPGS_THRESH` to `5%`—flushing dirty pages too aggressively destroys bufferpool write-coalescing efficiency!

---

## 8. Practice

### Guided Lab: Create WLM Service Class, Threshold, and Test `UTIL_IMPACT_LIMIT`

#### Lab Objectives:
1. Create a WLM service class and workload classifier cleanly.
2. Create and test disabling/enabling a WLM threshold.
3. Verify `UTIL_IMPACT_LIMIT` and `NUM_IOSERVERS` / `NUM_IOCLEANERS` settings.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB
db2 "CONNECT TO LABDB"

# 2. Create test service class and workload
db2 "CREATE SERVICE CLASS sc_lab_test AGENT PRIORITY 20"
db2 "CREATE WORKLOAD wl_lab_test APPLNAME ('lab_batch_app') POSITION BEFORE SYSDEFAULTUSERWORKLOAD SERVICE CLASS sc_lab_test"
db2 "CREATE THRESHOLD th_lab_time FOR SERVICE CLASS sc_lab_test ACTIVITIES ENFORCEMENT DATABASE WHEN ACTIVITYTOTALTIME > 5 MINUTES STOP EXECUTION"

# 3. Verify WLM catalog entries
db2 "SELECT WORKLOADNAME, EVALUATIONORDER, ENABLED FROM SYSCAT.WORKLOADS"
db2 "SELECT THRESHOLDNAME, ENABLED FROM SYSCAT.THRESHOLDS"

# 4. Inspect I/O servers/cleaners and utility throttling
db2 "GET DB CFG FOR LABDB" | grep -iE "NUM_IOSERVERS|NUM_IOCLEANERS|CHNGPGS_THRESH"
db2 "GET DBM CFG" | grep -i UTIL_IMPACT_LIMIT

# 5. Cleanup WLM test objects
db2 "ALTER THRESHOLD th_lab_time DISABLE"
db2 "DROP THRESHOLD th_lab_time"
db2 "ALTER WORKLOAD wl_lab_test DISABLE"
db2 "DROP WORKLOAD wl_lab_test"
db2 "ALTER SERVICE CLASS sc_lab_test DISABLE"
db2 "DROP SERVICE CLASS sc_lab_test"
db2 "CONNECT RESET"
```

**Expected Result:** WLM objects create in valid hierarchy, inspect cleanly in `SYSCAT`, and disable/drop in reverse dependency order.

#### Safe Failure Drill:
- Before Step 5 cleanup, attempt `db2 "DROP SERVICE CLASS sc_lab_test"` while `wl_lab_test` and `th_lab_time` are still enabled and dependent on it—confirming Db2 enforces dependency integrity and requires disabling/dropping thresholds and workloads before dropping the service class.

#### Cleanup / Reset:
- Disable and drop `th_lab_time`, `wl_lab_test`, and `sc_lab_test` in exact reverse dependency order (Step 5 above), verify `SYSCAT.WORKLOADS`/`SYSCAT.THRESHOLDS` show only baseline objects, and run `db2 "CONNECT RESET"`.

#### Explanation:
- Placing custom workloads `POSITION BEFORE SYSDEFAULTUSERWORKLOAD` prevents the catch-all default workload from intercepting batch sessions, and reverse-order `DISABLE` -> `DROP` safely removes WLM controls without leaving orphan rules.

---

## 9. Check Understanding

1. **Why must custom `CREATE WORKLOAD` definitions always use `POSITION BEFORE SYSDEFAULTUSERWORKLOAD`?**  
   *Answer:* Db2 evaluates incoming connections against `SYSCAT.WORKLOADS` in `EVALUATION ORDER` and stops at the first match. Because `SYSDEFAULTUSERWORKLOAD` matches *all* connections, any workload placed after it is unreachable!

2. **How can a WLM `THRESHOLD` protect the database from 20 simultaneous heavy BI queries without immediately returning errors to users?**  
   *Answer:* Use `WHEN CONCURRENTDBCOORDACTIVITIES > 4 AND QUEUEDACTIVITIES UNBOUNDED CONTINUE` on the BI service class. Db2 executes 4 reports concurrently and places the remaining 16 into a smooth FIFO queue rather than aborting them or crashing CPU.

3. **What does a rising `POOL_DRTY_PG_STEAL_CLNS` counter in `MON_GET_BUFFERPOOL` indicate?**  
   *Answer:* Background page cleaners (`db2pclnr`) are falling behind dirty page generation, forcing foreground query agents (`db2agent`) to stop and synchronously flush dirty pages to disk before they can read a new page—directly increasing query latency.

---

## 10. Look It Up Later

### WLM & Maintenance Tuning Quick Reference:
- [ ] Create Service Class: `CREATE SERVICE CLASS <sc> AGENT PRIORITY <N>`.
- [ ] Classify BEFORE default: `CREATE WORKLOAD <wl> SESSION_USER ('<ID>') POSITION BEFORE SYSDEFAULTUSERWORKLOAD SERVICE CLASS <sc>`.
- [ ] Kill runaway SQL: `CREATE THRESHOLD <th> FOR SERVICE CLASS <sc> ACTIVITIES ENFORCEMENT DATABASE WHEN ACTIVITYTOTALTIME > 10 MINUTES STOP EXECUTION`.
- [ ] Queue batch bursts: `WHEN CONCURRENTDBCOORDACTIVITIES > 4 AND QUEUEDACTIVITIES UNBOUNDED CONTINUE`.
- [ ] Disable threshold fast: `ALTER THRESHOLD <th> DISABLE`.
- [ ] Throttle utilities: `UPDATE DBM CFG USING UTIL_IMPACT_LIMIT 20 IMMEDIATE` + `UTIL_IMPACT_PRIORITY 20`.

### Related Lessons:
- [F-04: Backup Execution, Throttling, and Verification](../06-logging-backup-recovery/F-04-backup-execution-progress-history-db2ckbkp.md)
- [H-01: Baselines, Workload Measurement, and Time-Spent Model](H-01-baselines-workload-time-spent-isolation.md)
- [H-06: Bufferpools, Sort, Package Cache, and Memory Pressure](H-06-bufferpools-sort-pckcache-memory-pressure.md)

### Authoritative References:
- [IBM Documentation: Adaptive Workload Manager](https://www.ibm.com/docs/en/db2/12.1?topic=manager-adaptive-workload)
- [IBM Documentation: CREATE SERVICE CLASS statement](https://www.ibm.com/docs/en/db2/12.1?topic=statements-create-service-class-statement)
