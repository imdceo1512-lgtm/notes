# E-06: Db2/OS Observability, Metric Definitions, Alerts, and Operational Reporting

```
Lesson ID: E-06
Domain: 05-monitoring-diagnostics
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Correlating MON_GET_* cumulative counters with OS vmstat/iostat/df metrics; delta calculation across intervals.
  - AIX / Windows: Identical MON_GET_* SQL SLI definitions; pair with AIX nmon/topas or Windows PerfMon counters.
  - DPF / pureScale: Query member `-2` for aggregate SLIs, AND check per-member (`MEMBER`) skew so one degraded partition isn't hidden by averages!
Required Authority: SYSMON (to query MON_GET_* SLIs); OS unprivileged user for vmstat/iostat/df collection.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Define precise, production-grade Service Level Indicators (SLIs) combining Db2 SQL metrics and Linux OS telemetry—Bufferpool Hit Ratio, Transaction Log Utilization %, Lock Wait %, Sort Overflow %, Deadlocks, CPU Steal, and I/O Latency—using **delta intervals, `NULLIF` divide-by-zero guards, and alert hysteresis** so dashboards page on real risk, not noise.

**When to use:** Building Prometheus/Grafana exporters, cron/systemd health checks, morning DBA operational reports, or tuning noisy PagerDuty/Slack alert rules.

**Safest first step:** Recognize that most `MON_GET_*` counters are **cumulative since database activation**—always compute **interval deltas** (Metric_t2 − Metric_t1) for rate/latency alerts rather than alerting on week-old cumulative spikes!

---

## 2. Learn the Concept

### Db2 + OS Observability Pipeline & Delta-Based SLIs

True observability joins engine internals with host infrastructure telemetry. A bufferpool hit ratio of 99% cannot alert you to a failing SAN LUN (`w_await = 30 ms`), and `iostat` cannot alert you to a `LOCK_WAIT_TIME` spike.

```mermaid
flowchart LR
    subgraph Sources["Telemetry Sources"]
        Db2["Db2 MON_GET_*\n(Cumulative Counters since ACTIVATE DB)"]
        OS["Linux OS Collectors\n(vmstat, iostat -xz, df -h, chronyc)"]
    end

    subgraph Transform["Collector & Normalization"]
        Delta["Compute Interval Deltas (T2 - T1)\nGuard with NULLIF(..., 0)"]
        Hyst["Evaluate Warning/Crit Thresholds\n+ Sustained Hysteresis (e.g. 3 samples)"]
    end

    subgraph Outputs["Operational Outputs"]
        Alert["Actionable Alert\n(Links directly to Runbook)"]
        Report["Daily DBA Health Report\n(Trend & Capacity Forecast)"]
    end

    Db2 --> Delta
    OS --> Delta
    Delta --> Hyst
    Hyst --> Alert
    Delta --> Report
```

### Core Db2 + OS SLI Definitions:
1. **Bufferpool Data/Index Hit Ratio:**  
   `100.0 * (1 - (POOL_DATA_P_READS + POOL_INDEX_P_READS) / NULLIF(POOL_DATA_L_READS + POOL_INDEX_L_READS, 0))`  
   *(Target: >95% for OLTP; lower is normal in large analytical scans).*
2. **Transaction Log Utilization %:**  
   `100.0 * TOTAL_LOG_USED / NULLIF(TOTAL_LOG_USED + TOTAL_LOG_AVAILABLE, 0)`  
   *(Gauge metric—does NOT need delta! Alert Warning ≥ 70%, Critical ≥ 85%).*
3. **Sort Overflow %:**  
   `100.0 * SORT_OVERFLOWS / NULLIF(TOTAL_SORTS, 0)`  
   *(Target: < 3–5%; spikes indicate `SORTHEAP` / `SHEAPTHRES_SHR` pressure spilling to disk `TEMPSPACE`).*
4. **Time-Spent Wait Ratios (`MON_GET_DATABASE` / `MON_GET_SERVICE_SUBCLASS`):**  
   `LOCK_WAIT_TIME / NULLIF(TOTAL_ACT_TIME, 0)` and `LOG_DISK_WAIT_TIME / NULLIF(TOTAL_ACT_TIME, 0)`.
5. **Hysteresis & Sustained Breach:** Alert only when a condition persists across **N consecutive intervals** (e.g., 3 × 1-minute samples) to avoid paging on a 5-second micro-burst.

---

## 3. Choose an Approach

| Metric Type | Cumulative or Gauge? | Alert Evaluation Method | Typical Warning / Critical |
|---|---|---|---|
| **Log Space Used %** | **Gauge** (instantaneous) | Direct % threshold | Warn ≥ 70% / Crit ≥ 85% |
| **Filesystem Used % (`/db2data`, `/db2arch`)** | **Gauge** (instantaneous) | Direct % + growth rate | Warn ≥ 80% / Crit ≥ 90% |
| **Deadlocks / Lock Timeouts** | **Cumulative Counter** | **Delta > 0** in 5-min window | Warn ≥ 5 / Crit ≥ 25 per 5 min |
| **Sort Overflow %** | **Cumulative Counter** | **Interval Delta** ratio > 5% | Warn ≥ 5% (sustained 15m) |
| **Log Write Latency (`w_await`)** | **OS Interval Gauge** | `iostat -xz` 3-sample avg | Warn ≥ 5 ms / Crit ≥ 15 ms |
| **CPU Steal (`%st`)** | **OS Interval Gauge** | `vmstat` 3-sample avg | Warn ≥ 3% / Crit ≥ 10% |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Define Metric Contracts & Runbook Links ]
   - Map each SLI to an exact SQL/OS query, unit, threshold, and remediation lesson.
         │
         ▼
[ Phase 2: Implement Safe Collector Queries ]
   - Wrap all denominators in NULLIF(..., 0) to prevent SQL0801N.
   - Store previous counter snapshot for delta calculations.
         │
         ▼
[ Phase 3: Apply Hysteresis & Routing ]
   - Require 2-3 consecutive breaches before paging on-call.
   - Route non-urgent warnings (e.g. 75% tablespace) to ticket/Slack; criticals to Pager.
         │
         ▼
[ Phase 4: Weekly Calibration ]
   - Review alert false-positive rate; adjust noisy thresholds instead of muting alerts.
```

---

## 5. Do the Work

### Branch 1: Execute a 5-Metric Db2 Health SLI Query Suite
*Target:* Db2 CLP on `LABDB`  
*Identity:* `db2inst1`  
*Required Authority:* `SYSMON`

#### Step 1: Precheck Database Activation State
```bash
db2 list active databases | grep -i LABDB
```

#### Step 2: Scoped Execution — Run Consolidated SLI Queries
```bash
# 1. Bufferpool Hit Ratio (with NULLIF divide-by-zero protection)
db2 "SELECT BP_NAME, \
            POOL_DATA_L_READS + POOL_INDEX_L_READS AS TOTAL_L_READS, \
            DEC(100.0 * (1 - FLOAT(POOL_DATA_P_READS + POOL_INDEX_P_READS) / \
            NULLIF(POOL_DATA_L_READS + POOL_INDEX_L_READS, 0)), 5, 2) AS OVERALL_HIT_PCT \
     FROM TABLE(MON_GET_BUFFERPOOL('', -2))"

# 2. Transaction Log Space Utilization % (Gauge)
db2 "SELECT DEC(100.0 * TOTAL_LOG_USED / NULLIF(TOTAL_LOG_USED + TOTAL_LOG_AVAILABLE, 0), 5, 2) AS LOG_USED_PCT, \
            TOTAL_LOG_AVAILABLE / 1048576 AS LOG_FREE_MB, \
            APPLID_HOLDING_OLDEST_XACT \
     FROM TABLE(MON_GET_TRANSACTION_LOG(-2))"

# 3. Sort Overflow %, Deadlocks, Lock Escals & Time-Spent Breakdown
db2 "SELECT DEADLOCKS, LOCK_TIMEOUTS, LOCK_ESCALS, \
            DEC(100.0 * SORT_OVERFLOWS / NULLIF(TOTAL_SORTS, 0), 5, 2) AS SORT_OVF_PCT, \
            DEC(100.0 * LOCK_WAIT_TIME / NULLIF(TOTAL_ACT_TIME, 0), 5, 2) AS LOCK_WAIT_PCT \
     FROM TABLE(MON_GET_DATABASE(-2))"
```

#### Step 3: Expected Result
- Clean numeric rows returned with zero `SQL0801N` errors even if `TOTAL_SORTS` or `POOL_DATA_L_READS` is `0`.

#### Step 4: Postcheck Verification — Pair with OS Gauges
```bash
# Check OS memory/steal and filesystem thresholds alongside Db2 SLIs
vmstat 1 2 | tail -n 1
df -hP /db2data /db2log /db2arch
```

#### Step 5: Escalation / Stop Boundary
- For read-only SLI collectors, if a `MON_GET_*` query fails with `SQL0801N` immediately after reactivation, verify every denominator uses `NULLIF(..., 0)`.
- If SQL monitoring queries hang due to engine latch or agent contention, **stop** polling via SQL and switch immediately to latch-free `db2pd` triage (`E-01` / `E-03`) to avoid adding connection pressure.

---

## 6. Worked Example

### Realistic Scenario: Eliminating a False-Positive "Sort Overflow" Alert
An automated alert fired every day at 09:00 AM claiming `SORT_OVF_PCT = 14%`, even though the database was completely idle.

```bash
# 1. Inspect raw cumulative counters in MON_GET_DATABASE(-2):
[db2inst1@db2node01 ~]$ db2 "SELECT TOTAL_SORTS, SORT_OVERFLOWS, DEC(100.0 * SORT_OVERFLOWS / NULLIF(TOTAL_SORTS, 0), 5, 2) AS CUMULATIVE_PCT FROM TABLE(MON_GET_DATABASE(-2))"

TOTAL_SORTS          SORT_OVERFLOWS       CUMULATIVE_PCT
-------------------- -------------------- --------------
              120000                16800          14.00

# 2. Check delta over 60 seconds (T1 vs T2):
# T1: TOTAL_SORTS=120000, SORT_OVERFLOWS=16800
# T2 (60s later): TOTAL_SORTS=121500, SORT_OVERFLOWS=16815
# Delta Sorts = 1500, Delta Overflows = 15 -> Actual current rate = 15 / 1500 = 1.00%!
```

**Interpretation:**
- A single weekly analytical report 3 days ago caused 16,800 sort overflows. Because `MON_GET_DATABASE` counters are **cumulative since `ACTIVATE DATABASE`**, the cumulative percentage stayed stuck at `14.00%` for days!
- Switching the collector to compute **60-second deltas** revealed the live sort overflow rate was actually `1.00%`, eliminating the false-positive alert.

---

## 7. Diagnose Problems

### Issue 1: Monitoring Script Crashes with `SQL0801N` (Division by Zero) After Restart
- **Symptom:** Right after a database reactivation or on a quiet standby database, the daily monitoring SQL fails with `SQL0801N Division by zero was attempted. SQLSTATE=22012`.
- **Evidence Collection:**
  Inspect the monitoring query denominators (`TOTAL_SORTS`, `TOTAL_ACT_TIME`, `POOL_DATA_L_READS`).
- **Diagnostic Signature:** Denominator counter equals `0` immediately after `ACTIVATE DATABASE`.
- **Root Cause:** Cumulative counters reset to `0` upon database deactivation/reactivation; dividing without `NULLIF(..., 0)` raises `SQL0801N`.
- **Safe Correction:**
  1. Wrap every denominator expression in `NULLIF(<expr>, 0)` (or `COALESCE(100.0 * num / NULLIF(den, 0), 0.0)`).
- **Recheck:** Test the monitoring query immediately after `DEACTIVATE` + `ACTIVATE` on `LABDB`.
- **Unsafe Fix to Avoid:** Do not suppress SQL errors globally in scripts (`|| true`)—you would hide genuine database outages!

### Issue 2: Alert Blindness in DPF/pureScale Due to Averaging Across `-2` Members
- **Symptom:** A 4-partition DPF warehouse slows down severely, yet the `-2` aggregated bufferpool hit ratio reports a healthy `96%`.
- **Evidence Collection:**
  ```bash
  db2 "SELECT MEMBER, BP_NAME, DEC(100.0*(1-FLOAT(POOL_DATA_P_READS)/NULLIF(POOL_DATA_L_READS,0)),5,2) AS HIT_PCT FROM TABLE(MON_GET_BUFFERPOOL('', -2))"
  ```
- **Diagnostic Signature:** Wait—in `MON_GET_BUFFERPOOL('', -2)`, rows are returned **per member** (one row per member per BP) unless you `SUM()` across them! If your collector uses `AVG(HIT_PCT)` or sums across members, Partition 3 (`72%` hit ratio due to data skew) is masked by Partitions 0–2 (`99%`).
- **Root Cause:** Averaging percentages or aggregating blindly across partitions hides single-member skew.
- **Safe Correction:** Collect **per `MEMBER`** metrics and alert on `MIN(HIT_PCT)` / `MAX(LOG_USED_PCT)` across members rather than `AVG(...)`.
- **Recheck:** Verify collector outputs distinct labels per `MEMBER`.
- **Unsafe Fix to Avoid:** Do not monitor only Member `0` (`-1`) in DPF or pureScale—catalog Partition 0 often behaves completely differently from data partitions 1..N!

---

## 8. Practice

### Guided Lab: Build and Verify a 5-Metric Health Query with `NULLIF` Guards

#### Lab Objectives:
1. Run cumulative SLI queries safely with `NULLIF` / `COALESCE`.
2. Measure a 10-second delta on `TOTAL_SORTS` / `POOL_DATA_L_READS`.
3. Correlate Db2 SLIs with OS `df` and `vmstat` outputs.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB
db2 "CONNECT TO LABDB"

# 2. Run consolidated health SLI check
db2 "SELECT M.DB_NAME, \
            COALESCE(DEC(100.0 * M.SORT_OVERFLOWS / NULLIF(M.TOTAL_SORTS, 0), 5, 2), 0.0) AS SORT_OVF_PCT, \
            M.DEADLOCKS, M.LOCK_TIMEOUTS, \
            COALESCE(DEC(100.0 * L.TOTAL_LOG_USED / NULLIF(L.TOTAL_LOG_USED + L.TOTAL_LOG_AVAILABLE, 0), 5, 2), 0.0) AS LOG_USED_PCT \
     FROM TABLE(MON_GET_DATABASE(-2)) M \
     JOIN TABLE(MON_GET_TRANSACTION_LOG(-2)) L ON M.MEMBER = L.MEMBER"

# 3. Sample T1 and T2 logical reads 5 seconds apart
db2 -x "SELECT SUM(POOL_DATA_L_READS) FROM TABLE(MON_GET_BUFFERPOOL('', -2))"
sleep 5
db2 -x "SELECT SUM(POOL_DATA_L_READS) FROM TABLE(MON_GET_BUFFERPOOL('', -2))"

# 4. Pair with OS filesystem gauge
df -hP /db2data /db2log 2>/dev/null || df -hP /

# 5. Safe Failure Drill: Test divide-by-zero behavior without NULLIF vs with NULLIF
db2 "SELECT 100.0 * 0 / 0 FROM SYSIBM.SYSDUMMY1"
# Expect SQL0801N (Division by zero)!
db2 "SELECT COALESCE(DEC(100.0 * 0 / NULLIF(0, 0), 5, 2), 0.0) FROM SYSIBM.SYSDUMMY1"
# Expect clean 0.00!

# 6. Cleanup / Reset (Read-only lab; disconnect and reset CLP)
db2 "CONNECT RESET"
db2 "TERMINATE"
```

**Expected Result:** Consolidated SLI queries return clean `0.0` percentages with zero `SQL0801N` exceptions, while the unguarded query triggers `SQL0801N` predictably.

**Explanation:** Cumulative `MON_GET_*` counters reset to `0` at database activation, so `NULLIF(<denom>, 0)` prevents collector crashes on idle/newly started databases while interval deltas (`T2 - T1`) prevent stale historical spikes from triggering false alerts.

---

## 9. Check Understanding

1. **Why must cumulative counters like `DEADLOCKS`, `SORT_OVERFLOWS`, and `LOCK_WAIT_TIME` be converted into interval deltas before alerting?**  
   *Answer:* `MON_GET_*` counters accumulate continuously from the moment `ACTIVATE DATABASE` ran (which could be months ago). Alerting on a raw cumulative counter or cumulative ratio causes permanent false-positive alerts long after an isolated event ended, and hides new small spikes inside huge historical denominators.

2. **Which key Db2 SLI in `MON_GET_TRANSACTION_LOG` is a true gauge (requiring no delta calculation) and why?**  
   *Answer:* Transaction Log Space Utilization (`TOTAL_LOG_USED` vs `TOTAL_LOG_AVAILABLE`). It measures the instantaneous bytes currently occupied by active/unarchived logs at this exact second, not a historical total.

3. **How do you prevent `SQL0801N` division-by-zero errors in SQL SLI queries immediately after a database restart?**  
   *Answer:* Wrap every denominator in `NULLIF(<denominator>, 0)` (and optionally `COALESCE(..., 0.0)`), so dividing by zero evaluates safely to `NULL` or `0.0` instead of aborting the monitoring script.

---

## 10. Look It Up Later

### Observability & SLI Quick Reference:
- [ ] **Bufferpool Hit Ratio:** `100.0 * (1 - FLOAT(POOL_DATA_P_READS + POOL_INDEX_P_READS) / NULLIF(POOL_DATA_L_READS + POOL_INDEX_L_READS, 0))` (Target >95% OLTP).
- [ ] **Log Space Used %:** `100.0 * TOTAL_LOG_USED / NULLIF(TOTAL_LOG_USED + TOTAL_LOG_AVAILABLE, 0)` (Warn 70%, Crit 85%).
- [ ] **Sort Overflow %:** `Delta(SORT_OVERFLOWS) / NULLIF(Delta(TOTAL_SORTS), 0)` (Target <5%).
- [ ] **OS Health:** `vmstat` (`si`/`so`=0, `%st`<3%), `iostat -xz` (`w_await`<5ms logs, `r_await`<15ms data), `df -hP` (<85%).
- [ ] **Alert Rule:** Require 2–3 consecutive breaches (hysteresis) and attach runbook link!

### Related Lessons:
- [E-01: Incident Scope, Timeline, Baseline, and Evidence Quality](E-01-incident-scope-timeline-baseline-evidence.md)
- [H-01: Baselines, Workload Measurement, and Time-Spent Model](../08-performance-concurrency-maintenance/H-01-baselines-workload-time-spent-isolation.md)
- [J-05: Scheduling, Alerting, Dashboards, and Operational Reports](../10-automation-operational-engineering/J-05-scheduling-alerting-dashboards-credentials.md)

### Authoritative References:
- [IBM Documentation: MON_GET_DATABASE table function](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
- [IBM Documentation: MON_GET_TABLESPACE table function](https://www.ibm.com/docs/en/db2/12.1?topic=functions-mon-get-tablespace)
