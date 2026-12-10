# K-01: Incident Practicum: Log Full, Locks, Storage, and Connectivity

```
Lesson ID: K-01
Domain: 11-senior-dba-capstone
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Multi-domain P1 Incident Command on LABDB)
Platform/Topology Notes:
  - Integrates Domains A (OS/Storage/Net), D (Auth/TLS), E (db2pd/MON_GET/db2diag), F (Logging), and H (Locks).
  - Applies identically across Standalone, HADR (check Standby impact before forcing), DPF (`-alldbpartitionnums`), and pureScale (`-allmembers`).
Required Authority: `db2inst1` (`SYSADM`/`SYSMON`), OS `root` (for `iostat`, `df`, `ss`, `firewall-cmd`, `/var/log/secure`).
Verification Status: Reference-checked against IBM Db2 12.1 operational procedures; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Triage complex, multi-symptom P1 production incidents—**1) `SQL0964C` Transaction Log Full**, **2) Cascading Lock Wait Storm**, **3) `/db2data` / `/db2arch` Storage Saturation (`SQL0968C`)**, and **4) Sudden `SQL30081N` / `SQL30082N` Connectivity Outage**—without panicking into a destructive `db2stop force` that erases evidence and triggers long crash recovery.

**When to use:** During live P1 incident response, on-call shadowing, or GameDay chaos exercises.

**Safest first step:** Execute the **15-second Non-Destructive Evidence Freeze (`E-01`)** (`db2pd -alldbs -applications -transactions -locks -wlocks -logs -latches`, `vmstat`, `iostat -xz`, `df -hT`, `ss -tan`) *before* touching any connection or instance state!

---

## 2. Learn the Concept

### Multi-Domain P1 Triage Decision Map

In real incidents, symptoms overlap: a `100%` full `/db2arch` looks like a "database hang" to applications; a single idle uncommitted transaction causes both `SQL0964C` *and* a 40-session lock chain; and a PAM/LDAP outage looks like "Db2 stopped accepting logins."

```mermaid
flowchart TD
    Page["P1 Page: App Errors / Latency Spike / Outage"] --> Freeze["Step 1: 15-Sec Evidence Freeze\n(db2pd + vmstat + iostat + df + ss + db2diag -H 30m)"]
    Freeze --> Classify{"Classify Dominant Symptom"}
    
    Classify -->|"Clients Cannot Connect\n(No db2diag entry vs SQL30082N)"| Net["Track A: Connectivity (D-06)\nss/nc/openssl -> PAM/db2diag -> CONNECT priv"]
    Classify -->|"Writes Fail SQL0964C\n(Log Full)"| LogFull["Track B: Log Full (F-01 + E-04)\nCheck df /db2arch + db2diag\nvs APPLID_HOLDING_OLDEST_XACT"]
    Classify -->|"Sessions Blocked / SQL0911N"| Locks["Track C: Lock Chain (H-05)\nMON_GET_LOCKWAITS / db2pd -wlocks\nFind Root Holder -> Inspect UOW -> Act"]
    Classify -->|"SQL0968C / SQL0289N\nor w_await > 20ms"| Storage["Track D: Storage / I/O (A-04 + C-04)\ndf -hT / df -i / multipath -ll / iostat -xz"]
```

### Senior Incident Commander Rules:
1. **Never `db2stop force` During `SQL0964C` or Large Rollbacks:** Stopping the engine mid-transaction forces full Crash Recovery on restart—taking *longer* while keeping healthy read users offline!
2. **Isolate Root Cause Before Mitigation:** If `/db2arch` is 100% full, forcing applications won't clear `SQL0964C`. If `AppHandle 307` holds `APPLID_HOLDING_OLDEST_XACT`, extending `/db2log` only delays the crash by 10 minutes!
3. **Verify Recovery Beyond `SQLCODE=0`:** Confirm `MON_GET_TRANSACTION_LOG` drops below 30%, `MON_GET_LOCKWAITS` clears to 0 rows, `iostat` latency returns to baseline, and application smoke tests succeed.

---

## 3. Choose an Approach

| Incident Signature | Correct Primary Tool | Fast Safe Mitigation | Fatal Mistake to Avoid |
|---|---|---|---|
| **`SQL0964C` + `APPLID_HOLDING_OLDEST_XACT` idle** | `MON_GET_TRANSACTION_LOG` + `MON_GET_UNIT_OF_WORK` | `FORCE APPLICATION (<oldest_handle>)` (watch rollback via `db2pd -transactions`) | Running `db2stop force` or `rm /db2log/S*.LOG`! |
| **`SQL0964C` + `/db2arch` 100% full** | `df -h /db2arch` + `db2diag -g MESSAGE:=SQLP_DISK_FULL` | Extend `/db2arch` (`lvextend`+`xfs_growfs`) or safe `PRUNE HISTORY ... AND DELETE` | Deleting active logs in `/db2log`! |
| **40 sessions blocked in `MON_GET_LOCKWAITS`** | `db2pd -wlocks` / `MON_GET_LOCKWAITS` | Find single Root Holder -> commit/force **only** the Root Holder | Forcing all 39 waiting web workers! |
| **`SQL30081N` vs `SQL30082N` burst** | `ss -tulpn`, `nc -zv`, `openssl s_client`, `db2diag -g sqlcode:=-30082` | Fix exact failing layer (firewall, expired TLS cert, or locked PAM account) | Restarting `db2sysc` blindly on a firewall/PAM outage! |

---

## 4. Understand the Lifecycle

```
[ T+0m: Detect & Freeze ]   Run E-01 15-sec capture bundle (db2pd + OS + db2diag).
[ T+2m: Triage & Isolate ]  Branch into Net (D-06), Log (F-01), Lock (H-05), or Storage (A-04).
[ T+5m: Scoped Fix ]        Apply minimal targeted fix (1 handle / 1 mount / 1 firewall rule).
[ T+8m: Monitor & Verify ]  Watch rollback/drain/catchup -> Confirm SLIs return to baseline.
[ T+15m: Postmortem ]       Preserve /tmp/inc_* bundle; file RCA action items.
```

---

## 5. Do the Work

### Branch 1: Unified 4-Track P1 Triage Command Sequence
*Target:* Affected Db2 Linux Host (`db2node01`)  
*Identity:* `db2inst1` (+ `root` for OS storage/network checks)  
*Required Authority:* `SYSADM` / `SYSMON` + OS read access

#### Step 1: Precheck Access, Scratch Space, and Non-Destructive Stance
```bash
id
df -h /tmp
db2 get instance
# Rule: Freeze evidence BEFORE running FORCE APPLICATION or altering instance state!
```

#### Step 2: Immediate Evidence Freeze (First 30 Seconds)
```bash
INC="/tmp/p1_$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "${INC}"
{ date -u; hostname -f; } > "${INC}/00_meta.txt"
db2pd -alldbs -applications -transactions -locks -wlocks -logs -latches > "${INC}/01_db2pd.txt" 2>&1
vmstat 1 3 > "${INC}/02_vmstat.txt" 2>&1
iostat -xz 1 2 > "${INC}/03_iostat.txt" 2>&1
df -hT > "${INC}/04_df.txt" 2>&1
db2diag -H 30m -level "Severe,Error" > "${INC}/05_diag.txt" 2>&1
```

#### Step 3: Run 4-Track Diagnostic Queries (If SQL Engine Responsive)
```bash
db2 "CONNECT TO LABDB"
# Track B (Logs):
db2 "SELECT TOTAL_LOG_USED/1048576 AS USED_MB, TOTAL_LOG_AVAILABLE/1048576 AS FREE_MB, APPLID_HOLDING_OLDEST_XACT FROM TABLE(MON_GET_TRANSACTION_LOG(-2))"
# Track C (Locks):
db2 "SELECT HLD_APPLICATION_HANDLE, REQ_APPLICATION_HANDLE, LOCK_OBJECT_TYPE, LOCK_MODE FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))"
# Track D (Tablespaces):
db2 "SELECT TBSP_NAME, TBSP_STATE, TBSP_UTILIZATION_PERCENT FROM TABLE(MON_GET_TABLESPACE('', -2)) ORDER BY TBSP_UTILIZATION_PERCENT DESC"
db2 "CONNECT RESET"
```

#### Step 4: Expected Result & Postcheck Verification
- Diagnostic bundle identifies exact culprit (e.g., `APPLID_HOLDING_OLDEST_XACT`, Root Lock Holder, `100%` mount, or `SQL30082N` PAM error).
- After applying targeted fix, verify:
  1. `TOTAL_LOG_AVAILABLE` recovers (`> 50%`).
  2. `MON_GET_LOCKWAITS` returns `0` rows (`CLP rc=1`).
  3. `df -hT` shows `< 85%` across `/db2data`, `/db2log`, `/db2arch`.
  4. Client remote `CONNECT` + smoke `SELECT`/`INSERT` succeeds.

#### Step 5: Rollback / Escalation Boundary
- **Read-only freeze boundary:** Steps 1–3 modify zero database objects or connections. If `CONNECT TO LABDB` hangs, abort the SQL step (`Ctrl-C` + `db2 terminate`) and rely on `db2pd` + `db2fodc -hang`.
- **Before any mitigation:** Never run `db2stop force` during `SQL0964C` or active rollback; check `UOW_LOG_SPACE_USED` before running `FORCE APPLICATION (<handle>)`.
- **Escalation boundary:** Escalate immediately to Storage/Linux SA if `/db2data` or `/db2arch` is `100%` full or `multipath -ll` shows failed paths, or to Network/IAM if `ss`/`nc`/`/var/log/secure` shows firewall drops or PAM lockouts.
- Remove `${INC}` only after copying evidence to your incident ticket/RCA folder.

---

## 6. Worked Example

### Realistic Scenario: Dual-Fault Cascading Outage (`SQL0964C` + Lock Wait Storm)
At `11:15 UTC`, checkout APIs throw `SQL0911N rc=68` and `SQL0964C`.

```text
1. Freeze Bundle (11:16 UTC):
   - df -hT: /db2arch = 22% (Healthy), /db2data = 54% (Healthy), /db2log = 98% (FULL!).
   - MON_GET_TRANSACTION_LOG: USED_MB = 3980, FREE_MB = 20, APPLID_HOLDING_OLDEST_XACT = 514.
   - MON_GET_LOCKWAITS: 28 sessions blocked behind Root Holder = 514!

2. Inspect AppHandle 514 (MON_GET_CONNECTION + MON_GET_UNIT_OF_WORK):
   - CLIENT_APPLNAME = 'adhoc_sql_workbench', SESSION_AUTH_ID = 'DEV_JDOE'
   - UOW_START_TIME = 09:02 UTC (open 2h13m!), UOW_LOG_SPACE_USED = 12 MB.
   - State = UOWWAIT (developer ran an uncommitted UPDATE on app.orders and went to lunch!).

3. Mitigation (11:18 UTC):
   - Confirm UOW_LOG_SPACE_USED is tiny (12 MB -> rolls back in <1 second).
   - Run: db2 "FORCE APPLICATION (514)"
   - Monitor db2pd -transactions: Handle 514 clears in 1 second!

4. Postcheck (11:19 UTC):
   - MON_GET_LOCKWAITS = 0 rows.
   - MON_GET_TRANSACTION_LOG FREE_MB jumps from 20 MB -> 3,890 MB!
   - All 28 checkout threads recover cleanly without restarting Db2!
```

**Interpretation:**
- One uncommitted developer `UPDATE` (`514`) simultaneously created a 28-session lock jam *and* pinned 3.98 GB of active logs!
- Because the DBA froze evidence and inspected `UOW_LOG_SPACE_USED` (`12 MB`) before forcing `514`, the entire crisis resolved in 3 minutes with zero engine downtime.

---

## 7. Diagnose Problems

### Issue 1: `/db2data` Hits 100% During `LOAD` or `REORG`, Freezing Writes (`SQL0968C`)
- **Symptom:** Database rejects inserts with `SQL0968C File system is full`, and `LIST TABLESPACES` shows `USERSPACE1` cannot auto-extend.
- **Evidence Collection:** `df -hT /db2data`, `db2 "LIST UTILITIES SHOW DETAIL"`, `db2 "SELECT TABNAME, (DATA_OBJECT_P_SIZE+INDEX_OBJECT_P_SIZE)/1024 AS MB FROM TABLE(ADMIN_GET_TAB_INFO('APP', NULL)) ORDER BY MB DESC"`.
- **Diagnostic Signature:** `Use% = 100%` on `/db2data` while a `REORG` shadow copy or unexpected batch load runs.
- **Safe Correction:** Extend LVM volume (`lvextend -L +50G ... && xfs_growfs /db2data`) OR pause/stop runaway non-critical `INPLACE REORG`, then verify tablespace state returns to `NORMAL`.
- **Recheck:** `df -hT /db2data` < 80% and test `INSERT`.
- **Unsafe Fix to Avoid:** Never delete `.DAT` or `.TMP` container files inside `/db2data`!

### Issue 2: `SQL30081N` Burst Across All App Servers After OS Patching
- **Symptom:** App servers fail to connect after host reboot (`SQL30081N rc=111` or `110`), even though `db2 get instance` works locally on the DB server!
- **Evidence Collection:**
  ```bash
  ps -ef | grep db2sysc
  ss -tulpn | grep -E "50000|50443"
  firewall-cmd --list-all
  ```
- **Diagnostic Signature:** `db2sysc` wasn't started (`db2fmcd`/systemd disabled), OR temporary firewall rule wasn't saved with `--permanent` before reboot!
- **Safe Correction:** Start instance (`db2start`) / re-apply `firewall-cmd --permanent --add-port=50000/tcp && firewall-cmd --reload`.
- **Recheck:** `nc -zv <host> 50000` from app tier succeeds.
- **Unsafe Fix to Avoid:** Never turn off `firewalld` completely to pass a post-reboot smoke test.

---

## 8. Practice

### Guided Lab: Timed 4-Part Incident Response Checklist Run

#### Lab Objectives:
1. Run the unified P1 evidence-freeze script cleanly against `LABDB`.
2. Verify all 4 diagnostic tracks (Logs, Locks, Storage, Network/Auth) return unambiguous health baselines.
3. Confirm clean artifact cleanup.

#### Step-by-Step Procedure:
```bash
# 1. Execute timed 4-track P1 freeze & diagnostic check
T0=$(date -u +%s)
INC="/tmp/k01_drill_$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "${INC}"
db2pd -alldbs -applications -transactions -locks -wlocks -logs > "${INC}/01_db2pd.txt" 2>&1
vmstat 1 2 > "${INC}/02_vmstat.txt"
df -hT > "${INC}/03_df.txt"
ss -tulpn | grep -E "50000|50443" > "${INC}/04_ports.txt" || true
db2diag -H 1h -level "Severe,Error" > "${INC}/05_diag.txt"
T1=$(date -u +%s)
echo "P1 Freeze completed in $((T1 - T0)) seconds. Files:"
ls -lh "${INC}"
```

**Expected Result:** Complete P1 diagnostic bundle captures in `< 10` seconds without affecting live sessions.

#### Safe Failure Drill:
Verify that a failing sub-check (e.g., querying `db2pd` for a non-existent database `MISSING_DB`) or an empty `MON_GET_LOCKWAITS` result (`CLP rc=1`) does not abort your evidence freeze script:
```bash
rc=0; db2pd -db MISSING_DB -logs > "${INC}/06_missing_db.txt" 2>&1 || rc=$?
echo "Non-existent DB check returned rc=${rc} (bundle preserved)"
db2 "CONNECT TO LABDB" >/dev/null
rc=0; db2 -x "SELECT HLD_APPLICATION_HANDLE FROM TABLE(MON_GET_LOCKWAITS(NULL, -2))" || rc=$?
echo "MON_GET_LOCKWAITS rc=${rc} (1 = healthy 0 lock waits)"
db2 "CONNECT RESET" >/dev/null
```

#### Cleanup / Reset:
```bash
rm -rf "${INC}"
db2 terminate >/dev/null 2>&1 || true
```
*(Read-only incident drill; no database tables, parameters, or application sessions were altered.)*

#### Explanation:
Capturing `db2pd`, `vmstat`, `df`, `ss`, and `db2diag` into a timestamped directory before intervening preserves volatile shared-memory state. Handling non-zero return codes gracefully ensures missing/inactive databases or empty `MON_GET_LOCKWAITS` (`rc=1`) results never abort evidence collection mid-incident.

---

## 9. Check Understanding

1. **In a crisis where `SQL0964C` (Log Full) and a 30-session lock chain occur together, what single `MON_GET_TRANSACTION_LOG` column identifies whether one session is pinning the logs?**  
   *Answer:* `APPLID_HOLDING_OLDEST_XACT`. Combining that handle with `MON_GET_UNIT_OF_WORK` (`UOW_START_TIME` and `UOW_LOG_SPACE_USED`) reveals whether forcing that single session will clear the bottleneck safely and how fast it will roll back.

2. **Before forcing an application handle holding `APPLID_HOLDEST_OLDEST_XACT`, why must you check `UOW_LOG_SPACE_USED`?**  
   *Answer:* If `UOW_LOG_SPACE_USED` is 5 MB, forcing rolls back in under a second. If `UOW_LOG_SPACE_USED` is 20 GB (a massive uncommitted `DELETE`), forcing triggers a multi-minute rollback—you must warn stakeholders and monitor progress via `db2pd -transactions` rather than panicking into `db2stop force`!

3. **When all remote clients fail with `SQL30081N`, how do you immediately determine whether the fault is network/firewall vs. Db2 engine down?**  
   *Answer:* Check `ps -ef | grep db2sysc` and `ss -tulpn | grep 50000` on the DB host. If `db2sysc` is listening on `0.0.0.0:50000` and `db2diag.log` shows zero entries at failure time, the block is firewall/routing between client and server; if `db2sysc` is missing or unbound, the Db2 listener/instance isn't running.

---

## 10. Look It Up Later

### P1 Incident Command Quick Checklist:
- [ ] **Freeze First:** `db2pd -alldbs -applications -transactions -locks -wlocks -logs -latches` + `vmstat` + `iostat -xz` + `df -hT` + `db2diag -H 30m`.
- [ ] **Log Full (`SQL0964C`):** Check `MON_GET_TRANSACTION_LOG` (`APPLID_HOLDING_OLDEST_XACT`) + `df -h /db2arch`.
- [ ] **Locks (`SQL0911N`):** Find Root Holder via `MON_GET_LOCKWAITS` / `db2pd -wlocks`.
- [ ] **Storage (`SQL0968C`):** Check `df -hT`, `df -i`, `multipath -ll`, `iostat -xz`.
- [ ] **Net/Auth (`SQL30081N`/`30082N`):** Walk 6 layers (`ss` -> `nc` -> `openssl` -> `db2diag` -> `AUTH_LIST_*`).

### Related Lessons:
- [E-01: Incident Scope, Timeline, Baseline, and Evidence Quality](../05-monitoring-diagnostics/E-01-incident-scope-timeline-baseline-evidence.md)
- [F-01: Circular/Archive Logging and Log-Full Diagnosis](../06-logging-backup-recovery/F-01-circular-archive-logging-chains-log-full.md)
- [H-05: Locks, Deadlocks, Isolation, and Concurrency](../08-performance-concurrency-maintenance/H-05-locks-deadlocks-isolation-concurrency.md)

### Authoritative References:
- [IBM Documentation: db2pd - Monitor and troubleshoot database command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2pd-monitor-troubleshoot-database)
- [IBM Documentation: db2diag - Logs analysis tool](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2diag-logs-analysis-tool)
- [IBM Documentation: db2fodc - First occurrence data capture command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2fodc-first-occurrence-data-capture)
- [IBM Documentation: MON_GET_LOCKWAITS / LOCKWAITS administrative view](https://www.ibm.com/docs/en/db2/12.1?topic=views-lockwaits)
