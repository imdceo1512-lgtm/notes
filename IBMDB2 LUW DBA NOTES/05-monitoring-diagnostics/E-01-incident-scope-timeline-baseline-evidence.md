# E-01: Incident Scope, Timeline, Baseline, and Evidence Quality

```
Lesson ID: E-01
Domain: 05-monitoring-diagnostics
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: UTC timestamp alignment (`date -u`), non-destructive `db2pd` + OS `vmstat`/`iostat`/`ss` bundle.
  - AIX / Windows: Identical incident triage principles; use `vmstat`/`iostat`/`nmon` on AIX, PerfMon/`db2pd` on Windows.
  - DPF / pureScale: Capture across all partitions (`db2_all` / `db2pd -alldbpartitionnums`) or pureScale members (`db2pd -allmembers`) plus `db2instance -list`.
Required Authority: db2inst1 (`SYSADM` / `SYSMON`) for `db2pd` and `MON_GET_*`; OS read access for `vmstat`/`iostat`.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Structure live incident triage by bounding blast radius (single query vs database vs host), normalizing timestamps to UTC, comparing against steady-state baselines, and capturing **volatile shared-memory evidence before executing any destructive restart or force**.

**When to use:** Any P1/P2 database slowdown, hang, connection storm, or unexpected outage before taking recovery actions (`FORCE APPLICATION` or `db2stop force`).

**Safest first step:** Execute a 60-second non-destructive evidence capture (`date -u`, `db2pd -alldbs -applications -transactions -locks -wlocks -logs`, and `vmstat 1 5`) into a timestamped directory under `/tmp/inc_<utc>/`.

---

## 2. Learn the Concept

### Incident Evidence Volatility & Triage Timeline

In Db2, diagnostic data has two lifetimes: **Persistent** (`db2diag.log`, `.nfy`, event monitor tables, OS `/var/log/messages`) and **Volatile** (`db2pd` lock tables, active latches, `MON_GET_ACTIVITY` running SQL, OS `ss`/`iostat`). Restarting Db2 destroys volatile evidence permanently.

```mermaid
flowchart LR
    T0["1. Detect & Scope\n(Single App vs DB vs Host?)"] --> T1["2. Capture Volatile State\n(db2pd + vmstat/iostat)\nBEFORE Restart/Force!"]
    T1 --> T2["3. Build UTC Timeline\n(Align App, Db2, OS, SAN clocks)"]
    T2 --> T3["4. Compare vs Baseline\n(Normal IOPS, CPU, Lock waits)"]
    T3 --> T4["5. Scoped Mitigation\n(Force 1 handle / Clear log / Fix I/O)"]
    T4 --> T5["6. Post-Incident Review\n(Preserve evidence bundle)"]
```

### Key Triage Principles:
1. **Scope Classification:**
   - **Single-Session:** One batch job slow; others normal → Check that `AppHandle` via `MON_GET_ACTIVITY` / `EXPLAIN`.
   - **Database-Wide:** All queries on `LABDB` stalled; other DBs on instance normal → Check `LABDB` locks, log space (`MON_GET_TRANSACTION_LOG`), and bufferpools.
   - **Host-Wide / Cluster-Wide:** All DBs slow, SSH sluggish → Check OS CPU steal, swap (`vmstat`), SAN I/O (`iostat -xz`), or network drops.
2. **UTC Normalization:** Application logs may be in UTC, Db2 `db2diag.log` in local time (`TZ`), and SAN array logs in another timezone. Always record `date -u` and `date` at the start of every evidence file.
3. **Baseline Comparison:** Knowing `iostat w_await` is `4 ms` today means nothing unless you know your steady-state baseline is `0.8 ms` (a 5x degradation!).

---

## 3. Choose an Approach

| Incident Symptom | First Evidence Target | Why Choose This First | Unsafe Action to Avoid |
|---|---|---|---|
| **Database completely hung (SQL fails/blocks)** | `db2pd -alldbs -applications -transactions -locks -latches` | Reads shared memory without needing SQL latches | Running `MON_GET_*` first (SQL engine may be hung) or `db2stop force` |
| **Gradual slowdown / high response times** | `MON_GET_SERVICE_SUBCLASS` + `iostat -xz` + `vmstat` | Quantifies CPU vs Lock vs I/O vs Log wait % | Blindly running `RUNSTATS` during peak incident load |
| **Connection surge / outage** | `ss -tan` + `db2 list applications` + `db2diag -H 30m` | Distinguishes network drop from `MAX_COORDAGENTS` exhaustion | Rebooting the Linux host before checking `ss` and `db2diag.log` |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Triage & Blast Radius (0-2 mins) ]
   - Identify affected DBs, hosts, and app tiers.
         │
         ▼
[ Phase 2: Non-Destructive Evidence Freeze (2-4 mins) ]
   - Create /tmp/inc_<YYYYMMDD_HHMMSS>/.
   - Capture db2pd, OS vmstat/iostat/df/ss, and recent db2diag.
         │
         ▼
[ Phase 3: Root Cause Isolation & Mitigation (4-15 mins) ]
   - Correlate UTC timestamps across app, Db2, and OS logs.
   - Apply targeted fix (e.g. FORCE single blocker, free archive mount).
         │
         ▼
[ Phase 4: Verification & Evidence Archival ]
   - Confirm SLIs return to baseline; archive /tmp/inc_* for RCA.
```

---

## 5. Do the Work

### Branch 1: Execute a Non-Destructive 5-Minute Incident Evidence Bundle
*Target:* Linux Shell & Db2 CLI  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `SYSMON`

#### Step 1: Precheck Evidence Directory Space
```bash
df -h /tmp
```

#### Step 2: Scoped Execution — Capture Volatile Db2 & OS State
```bash
# 1. Create timestamped UTC evidence directory
INC_DIR="/tmp/db2_inc_$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "${INC_DIR}"

# 2. Record exact host identity, UTC time, and local timezone
{ date -u; date; hostname -f; db2level; } > "${INC_DIR}/00_context.txt"

# 3. Capture latch-free Db2 shared memory state (works even if SQL engine is hung)
db2pd -alldbs -applications -transactions -locks -wlocks -logs -edus -latches \
  > "${INC_DIR}/01_db2pd_all.txt" 2>&1

# 4. Capture OS CPU, memory, I/O, disk, and socket state
vmstat 1 5 > "${INC_DIR}/02_vmstat.txt" 2>&1
iostat -xz 1 3 > "${INC_DIR}/03_iostat.txt" 2>&1
df -hT > "${INC_DIR}/04_df.txt" 2>&1
ss -tan > "${INC_DIR}/05_sockets.txt" 2>&1

# 5. Capture last 1 hour of Severe/Error/Warning entries from db2diag.log
db2diag -H 1h -level "Severe,Error,Warning" > "${INC_DIR}/06_db2diag_1h.txt" 2>&1
```

#### Step 3: Expected Result
- Six non-empty diagnostic files created in under 15 seconds with zero database locks or downtime.

#### Step 4: Postcheck Verification
```bash
ls -lh "${INC_DIR}"
```

#### Step 5: Escalation Boundary
Only **after** `ls -lh "${INC_DIR}"` confirms the evidence files are captured should you proceed with `FORCE APPLICATION (<handle>)` or `db2fodc -hang`.

---

## 6. Worked Example

### Realistic Scenario: Avoiding Blind Restart During a "Database Hung" Page
At `14:05 UTC`, monitoring alerts that `LABDB` checkout queries are timing out. An on-call engineer prepares to run `db2stop force`, but first runs the 15-second capture.

```bash
[db2inst1@db2node01 ~]$ INC_DIR="/tmp/db2_inc_20261210T140530Z"
[db2inst1@db2node01 ~]$ mkdir -p "${INC_DIR}"
[db2inst1@db2node01 ~]$ db2pd -db LABDB -applications -transactions -locks -wlocks -logs > "${INC_DIR}/01_db2pd.txt"
[db2inst1@db2node01 ~]$ grep -A 5 "Log Control" "${INC_DIR}/01_db2pd.txt"
Log Control:
Current LSN: 0000000048A21000
Log Method: DISK:/db2arch/
...
[db2inst1@db2node01 ~]$ df -h /db2arch
Filesystem                Size  Used Avail Use% Mounted on
/dev/mapper/vg_db2-lv_arch 50G   50G     0 100% /db2arch  <-- Archive mount 100% FULL!
```

**Interpretation:**
- The capture revealed `/db2arch` was 100% full, stalling log archiving and transaction commits.
- Had the engineer blindly run `db2stop force`, `db2start` would have entered crash recovery and still stalled with `/db2arch` at 100%—adding 10 minutes of unnecessary downtime!
- Instead, freeing/extending `/db2arch` resolved the hang immediately without any database restart.

---

## 7. Diagnose Problems

### Issue 1: Evidence Bundle Missing Key Data Due to Premature `db2stop force` / `kill -9`
- **Symptom:** Post-incident review cannot identify which application caused a 20-minute lock cascade because the instance was restarted immediately.
- **Evidence Collection:** Check `db2diag.log` for `SQL1064N` (`db2stop force`) or sudden startup entries without preceding `db2pd` dumps.
- **Diagnostic Signature:** `db2diag.log` shows crash recovery startup immediately following incident onset, with zero `FODC` or `db2pd` snapshots.
- **Root Cause:** Operational habit of "reboot first, ask questions later" wiped all shared-memory lock/transaction tables.
- **Safe Correction:**
  1. Mandate the 15-second capture script (`E-01` Branch 1) as Step 1 of every P1 runbook before `FORCE` or `db2stop`.
  2. Configure automatic `db2fodc` callouts if hangs occur.
- **Recheck:** Test the capture script in staging and confirm execution takes `< 15` seconds.
- **Unsafe Fix to Avoid:** Never run `kill -9` on `db2sysc` during an incident unless IBM Support explicitly instructs it after capturing `db2fodc -hang`.

### Issue 2: Misaligned Incident Timeline Due to Mixed Timezones
- **Symptom:** Application team insists outage started at `09:00`, while `db2diag.log` shows errors at `14:00`.
- **Evidence Collection:**
  ```bash
  date -u
  timedatectl | grep "Time zone"
  head -n 5 "$(db2 get dbm cfg | awk -F= '/DIAGPATH/{print $2}')/db2diag.log"
  ```
- **Diagnostic Signature:** Host OS uses local timezone (`EST`/`IST`), while application/cloud load balancers log in `UTC`.
- **Root Cause:** Lack of UTC timestamp normalization in incident notes.
- **Safe Correction:** Record `date -u` and host timezone offset in `00_context.txt`, and convert all timestamps in the incident timeline table to explicit UTC (`2026-12-10T14:05:30Z`).
- **Recheck:** Verify timestamps across `00_context.txt`, `db2diag.log`, and app logs align to the exact second.
- **Unsafe Fix to Avoid:** Do not change host OS timezone (`timedatectl set-timezone`) mid-incident on a running database without scheduling a maintenance window.

---

## 8. Practice

### Guided Lab: Capture a Complete Non-Destructive Incident Bundle

#### Lab Objectives:
1. Build a repeatable incident evidence capture directory in `/tmp`.
2. Capture `db2pd`, `vmstat`, `iostat`, `df`, `ss`, and filtered `db2diag` logs.
3. Verify timestamp normalization and clean up safely.

#### Step-by-Step Procedure:
```bash
# 1. Create UTC-stamped bundle directory
INC_DIR="/tmp/lab_inc_$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "${INC_DIR}"

# 2. Capture context and Db2 shared-memory state
{ date -u; date; db2 get instance; } > "${INC_DIR}/00_context.txt"
db2pd -alldbs -applications -transactions -locks -edus > "${INC_DIR}/01_db2pd.txt" 2>&1

# 3. Capture OS baselines
vmstat 1 3 > "${INC_DIR}/02_vmstat.txt" 2>&1
df -hT > "${INC_DIR}/03_df.txt" 2>&1
db2diag -H 24h -level "Severe,Error" > "${INC_DIR}/04_diag.txt" 2>&1

# 4. Verify non-empty outputs
ls -lh "${INC_DIR}"
cat "${INC_DIR}/00_context.txt"

# 5. Safe Failure Drill: Run db2pd against an inactive/non-existent DB and compare local vs UTC time
db2pd -db NONEXISTDB -applications
TZ=America/New_York date
date -u
# Expect db2pd to fail cleanly without impacting LABDB, and notice local TZ vs UTC offset!

# 6. Cleanup / Reset (Read-only capture lab; remove temp directory and unset variable)
rm -rf "${INC_DIR}"
unset INC_DIR
```

**Expected Result:** Bundle captures cleanly in seconds with zero impact on `LABDB` availability, `db2pd` handles invalid DB names safely, and cleanup leaves no temp files.

**Explanation:** Capturing latch-free `db2pd` shared-memory snapshots alongside OS metrics (`vmstat`, `df`) and explicit `date -u` UTC timestamps preserves volatile incident state before any `FORCE APPLICATION` or engine restart destroys it.

---

## 9. Check Understanding

1. **Why must volatile state (`db2pd`) be captured *before* running `db2stop force` during an outage?**  
   *Answer:* `db2pd` reads live lock chains, active transactions, latches, and EDU stacks directly from `db2sysc` shared memory. Stopping the instance destroys shared memory permanently, erasing the root-cause evidence needed to prevent the incident from recurring.

2. **How do you distinguish a single-database bottleneck from a host-wide infrastructure outage in the first 60 seconds?**  
   *Answer:* Check OS metrics (`vmstat` CPU steal/swap, `iostat -xz` disk latency, `df -h`) alongside other databases on the same host. If OS metrics and sibling databases are healthy, the issue is isolated inside the single database (locks, log full, or bad SQL). If all databases and SSH lag while `iostat` or `vmstat` saturates, the fault is host/SAN/hypervisor-wide.

3. **Why is recording `date -u` essential at the start of every diagnostic bundle?**  
   *Answer:* Different tiers (app servers, proxies, Db2 `db2diag.log`, SAN arrays) often log in different local timezones. Anchoring every bundle with explicit UTC (`date -u`) prevents off-by-N-hours correlation errors during multi-team triage.

---

## 10. Look It Up Later

### Incident Evidence Quick Checklist:
- [ ] Anchor time: `date -u` and `date`.
- [ ] Capture volatile Db2 state: `db2pd -alldbs -applications -transactions -locks -wlocks -logs -edus -latches`.
- [ ] Capture OS state: `vmstat 1 5`, `iostat -xz 1 3`, `df -hT`, `ss -tan`.
- [ ] Filter recent errors: `db2diag -H 1h -level "Severe,Error,Warning"`.
- [ ] Never restart (`db2stop force`) before verifying the bundle is written!

### Related Lessons:
- [E-02: db2diag.log, Notification Logs, and FODC](E-02-db2diag-nfy-diagnostic-signatures-fodc.md)
- [E-03: db2pd, Monitor Table Functions, and Snapshots](E-03-db2pd-mon-get-snapshots.md)
- [K-01: Incident Practicum: Log Full, Locks, Storage, and Connectivity](../11-senior-dba-capstone/K-01-incident-practicum-log-locks-storage-net.md)

### Authoritative References:
- [IBM Documentation: db2pd — Monitor and troubleshoot Db2 database](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2pd-monitor-troubleshoot-database)
- [IBM Documentation: db2diag — db2diag logs analysis tool](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2diag-logs-analysis-tool)
- [IBM Documentation: db2fodc — First occurrence data capture](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2fodc-first-occurrence-data-capture)
