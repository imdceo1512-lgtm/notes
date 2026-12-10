# F-09: Recovery Failure Drills, Decision Trees, Legal Next Steps, Evidence, and Measured RTO

```
Lesson ID: F-09
Domain: 06-logging-backup-recovery
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical recovery failure states, `ROLLFORWARD QUERY STATUS`, `db2pd -recovery`, `db2ckbkp`, `db2ckrst`, and legal next-step transitions.
  - DPF / pureScale: In DPF, recovery failures on 1 partition halt global PIT; inspect `QUERY STATUS` across all partitions; in pureScale, inspect per-member log streams (`LOGSTREAM0000`, `LOGSTREAM0001`).
Required Authority: SYSADM, SYSCTRL, or SYSMAINT.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Execute disciplined recovery triage during live restore/rollforward failures using a formal **Recovery Decision Tree**—handling **1) Missing archive log (`SQL1268N`)**, **2) Corrupt backup image (`db2ckbkp` failure)**, **3) Out-of-order incremental (`SQL2570N`)**, **4) PIT earlier than Minimum Recovery Time (`SQL1273N`)**, and **5) Premature `ROLLFORWARD COMPLETE`**—while preserving evidence and measuring actual **RTO**.

**When to use:** During P1 disaster recovery incidents when `RESTORE` or `ROLLFORWARD` throws an error mid-recovery, and during quarterly DR rehearsal game-days.

**Safest first step:** Stop issuing guesses—run **`db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"`** and **`db2pd -db LABDB -recovery`** to inspect the exact legal state before taking your next step!

---

## 2. Learn the Concept

### The Recovery Failure Decision Tree & Legal State Transitions

In a recovery crisis, a panic command (such as issuing `ROLLFORWARD COMPLETE` prematurely or deleting files) often destroys your only shortcut and forces a multi-hour full re-restore. Knowing the **legal next transitions** saves hours of RTO.

```mermaid
flowchart TD
    Fail["Recovery Error Hit"] --> Check{"Check State:\nROLLFORWARD QUERY STATUS\n& db2diag -H 30m"}
    
    Check -->|"SQL2570N (Out-of-Order Incr)"| FixOrder["RESTORE DB ABORT\nRun db2ckrst -> Restart Chain"]
    Check -->|"Corrupt .001 Image (db2ckbkp fail)"| FixImg["Fall back to N-1 Full Backup\n+ Archive Logs up to Crash"]
    Check -->|"SQL1268N (Missing Log in DB working)"| FixLog{"Missing Log\nin FAILARCH/Tape?"}
    
    FixLog -->|"Yes (Found!)"| StageLog["Stage in OVERFLOW LOG PATH\nContinue ROLLFORWARD (NO re-restore!)"]
    FixLog -->|"No (Permanently Lost)"| DecideLoss{"Passed MRT?"}
    DecideLoss -->|"Yes"| AcceptLoss["Issue ROLLFORWARD COMPLETE\n(Explicitly approve RPO gap!)"]
    DecideLoss -->|"No (< MRT)"| OlderBkp["Restore Older N-1 Backup\n+ Logs up to gap"]
    
    Check -->|"Premature COMPLETE Issued"| ReRestore["Irreversible!\nMust Re-Run RESTORE DB"]
```

### Critical Decision Rules:
1. **Legal Next Steps When `Rollforward status = DB working`:**
   - You are in an open, resumable session! **Do NOT re-restore** just because `SQL1268N` stopped at `S0000014.LOG`. Stage `S0000014.LOG` into `OVERFLOW LOG PATH` and resume!
2. **When `COMPLETE` / `STOP` Is Legal vs. Fatal:**
   - If you issue `COMPLETE` **before** finding a missing log in `FAILARCHPATH`, you close the log chain permanently and **must re-restore from scratch**.
   - Conversely, if `S0000019.LOG` was destroyed by a fire and we are already past `MRT` (`S0000018.LOG`), issuing `COMPLETE` is the **only legal way** to open the database immediately with minimal data loss (requiring Incident Commander sign-off for the RPO gap!).
3. **Measuring Real RTO:** True RTO is `T_app_smoke_test_passed - T_incident_declared` (including image copy/transfer, restore, rollforward, `db2rbind`/validation, and app pool reconnect)—not just the `RESTORE` command duration!

---

## 3. Choose an Approach

| Failure Scenario | Legal Fast Action | Forbidden / Destructive Action | RTO Impact |
|---|---|---|---|
| **Missing Log (`SQL1268N`) while `DB working`** | Search `FAILARCHPATH`/`LOGARCHMETH2`/vault -> stage in `OVERFLOW LOG PATH` -> resume | Running `ROLLFORWARD COMPLETE` or re-running `RESTORE` prematurely | Saves full restore time (minutes vs hours) |
| **Corrupt Latest Backup Image** | Verify N-1 Full backup with `db2ckbkp` -> restore N-1 -> rollforward all logs | Trying to force-restore a corrupt `.001` file | Adds extra log replay time |
| **Out-of-order Incremental (`SQL2570N`)** | `RESTORE DB <db> ABORT` -> run `db2ckrst` -> execute exact sequence | Ignoring order or skipping Pass 1 / final Pass | Adds minutes; prevents partial corrupt DB |
| **PIT Target `< MRT` (`SQL1273N`)** | Restore older backup taken *before* desired PIT -> rollforward to PIT | Trying to force `COMPLETE` before MRT | Adds 1 restore cycle |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Fault Detection & State Freeze (T0) ]
   - Record T0 start timestamp for RTO measurement.
   - Run ROLLFORWARD QUERY STATUS, db2pd -db LABDB -recovery, and db2diag -H 30m.
         │
         ▼
[ Phase 2: Legal Transition Selection ]
   - Classify fault: Image? Chain Order? Missing Log? PIT < MRT?
   - Confirm whether state is resumable (DB working / Redirect paused) or requires ABORT/Re-restore.
         │
         ▼
[ Phase 3: Execute Remediation & Finalize ]
   - Stage missing log or switch to N-1 validated image.
   - Verify Last committed transaction timestamp -> Issue ROLLFORWARD COMPLETE.
         │
         ▼
[ Phase 4: Evidence Capture & RTO Sign-Off (T_end) ]
   - Run application smoke test (CONNECT + SELECT + test write).
   - Record T_end - T0 = Measured RTO and RPO loss (if any) in incident log.
```

---

## 5. Do the Work

### Branch 1: Timed Recovery Failure Triage & RTO Measurement Script
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` / `SYSCTRL` / `SYSMAINT`

#### Step 1: Precheck Evidence & Start RTO Stopwatch
```bash
# Record start time in UTC epoch seconds for accurate RTO measurement
RTO_START=$(date -u +%s)
echo "Recovery Started (UTC): $(date -u +%Y-%m-%dT%H:%M:%SZ)"

# Check current recovery status and active utility progress
db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"
db2pd -db LABDB -recovery
```

#### Step 2: Scoped Execution — Check Backup & Log Chain Before Restoring
```bash
# 1. Verify target backup image CRC integrity (prevents wasting hours restoring a corrupt file!)
db2ckbkp /db2bkp/LABDB.0.db2inst1.DBPART000.20261210100000.001

# 2. Verify incremental restore order if using incremental/delta
db2ckrst -d LABDB -t 20261210140000 -r database

# 3. Verify all needed logs from Earliest Log to target exist on archive/failarch/stage
ls -lh /db2arch/db2inst1/LABDB/NODE0000/LOGSTREAM0000/C0000000/
```

#### Step 3: Postcheck Verification & Calculate Measured RTO
```bash
# After RESTORE + ROLLFORWARD COMPLETE succeeds:
db2 "CONNECT TO LABDB"
db2 "SELECT COUNT(*) AS ORDER_CNT FROM app.orders"
db2 "CONNECT RESET"

RTO_END=$(date -u +%s)
RTO_SEC=$((RTO_END - RTO_START))
echo "Recovery Completed (UTC): $(date -u +%Y-%m-%dT%H:%M:%SZ)"
echo "Measured RTO: ${RTO_SEC} seconds"
```

#### Step 4: Rollback / Recovery Boundary
- **Corrupt Backup Image (`db2ckbkp` failure):** Abandon the corrupt `.001` image immediately and fall back to the `N-1` verified Full/Incremental image + archived logs rather than forcing a broken restore.
- **Missing Log (`SQL1268N`) While `DB working`:** **Do not** run `ROLLFORWARD ... STOP` or `COMPLETE` while searching for missing logs; `COMPLETE` is irreversible and forces a full re-restore if the log is later found. Only issue `COMPLETE` with Incident Commander approval of any RPO gap (and only if past Minimum Recovery Time).
- **Out-of-Order Incremental (`SQL2570N`) or Hang During Undo:** Abort misordered incremental chains with `RESTORE DATABASE <DB> ABORT` and re-run `db2ckrst`; if `db2pd -db <DB> -recovery` shows active backward Undo progress, wait for completion rather than running `kill -9`.

---

### Branch 2: Crash Recovery (`AUTORESTART` & `RESTART DATABASE`) vs. Rollforward Recovery
After an ungraceful instance crash (`kill -9`, OOM killer, or power loss), Db2 performs **Crash Recovery** (replaying local active logs forward, then rolling back uncommitted UOWs) rather than media `ROLLFORWARD`:
```bash
# Precheck: Inspect AUTORESTART setting and active recovery progress
db2 "GET DB CFG FOR LABDB" | grep -i AUTORESTART
db2pd -db LABDB -recovery

# If AUTORESTART = ON (default): first CONNECT / ACTIVATE DATABASE triggers crash recovery automatically.
# If AUTORESTART = OFF (returns SQL1015N "database is in an inconsistent state") or after crashed WRITE SUSPEND:
db2 "RESTART DATABASE LABDB"
# Or if database crashed while suspended for SAN snapshot (F-03):
db2 "RESTART DATABASE LABDB WRITE RESUME"

# Postcheck: Confirm database accepts connections cleanly
db2 "CONNECT TO LABDB"
db2 "SELECT CURRENT TIMESTAMP FROM SYSIBM.SYSDUMMY1"
db2 "CONNECT RESET"
```
- **Escalation Boundary:** Never delete active transaction logs (`S*.LOG`) from `LOGPATH` to "clear" `SQL1015N`—if an active log is missing or damaged during crash recovery, escalate to a **Full Restore + Rollforward** (`F-05` + `F-07`).

---

## 6. Worked Example

### Realistic Scenario: Dual-Fault DR Drill (Corrupt Latest Delta + Missing Log)
During a timed DR drill for `LABDB` (Target RTO: 15 minutes), we hit two injected faults:

```bash
# T+00:00 (16:00:00 UTC): Start DR Drill
# Fault 1: Latest Delta (14:00) fails CRC verification!
[db2inst1@db2dr ~]$ db2ckbkp /dr_bkp/LABDB.0.db2inst1.DBPART000.20261210140000.001
ERROR: Unexpected EOF in media file! Image Verification FAILED.

# Legal Decision 1: Abandon corrupt 14:00 Delta; fall back to verified 12:00 Incremental + logs!
[db2inst1@db2dr ~]$ db2ckbkp /dr_bkp/LABDB.0.db2inst1.DBPART000.20261210120000.001
Image Verification Complete - successful.

[db2inst1@db2dr ~]$ db2ckrst -d LABDB -t 20261210120000 -r database
# Sequence: 12:00 -> 10:00 (Full) -> 12:00

# T+04:10: Restore completes. Start rollforward (WITHOUT COMPLETE first!):
[db2inst1@db2dr ~]$ db2 "ROLLFORWARD DATABASE LABDB TO END OF LOGS OVERFLOW LOG PATH ('/dr_arch')"
SQL1268N  Rollforward recovery processing has stopped ... retrieving log file "S0000014.LOG"

# Fault 2: S0000014.LOG was in secondary FAILARCHPATH /dr_failarch, not /dr_arch!
# Legal Decision 2: Because we did NOT issue COMPLETE, DB is still in "DB working" state!
[db2inst1@db2dr ~]$ cp /dr_failarch/S0000014.LOG /dr_arch/
[db2inst1@db2dr ~]$ db2 "ROLLFORWARD DATABASE LABDB TO END OF LOGS OVERFLOW LOG PATH ('/dr_arch') AND COMPLETE"
DB20000I  The ROLLFORWARD command completed successfully.

# T+06:45: App smoke test passes!
# Measured RTO = 6 minutes 45 seconds (Under 15-min SLA!). RPO Loss = 0!
```

**Interpretation:**
- Running `db2ckbkp` upfront prevented wasting restore time on a truncated delta image.
- Omitting `AND COMPLETE` on the first rollforward kept the database in resumable `DB working` state, allowing instant recovery from the missing `S0000014.LOG` without re-restoring!

---

## 7. Diagnose Problems

### Issue 1: Premature `ROLLFORWARD ... COMPLETE` Closes Recovery Before Supplying Found Logs
- **Symptom:** An operator hit `SQL1268N` on `S0000014.LOG`, ran `ROLLFORWARD DB LABDB COMPLETE` hoping to "skip past" or "finish cleanly", and then found `S0000014.LOG` 5 minutes later—now Db2 rejects any further `ROLLFORWARD` with `SQL1260N` (Database not in rollforward pending state)!
- **Evidence Collection:**
  ```bash
  db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"
  db2 "LIST HISTORY ROLLFORWARD ALL FOR LABDB"
  ```
- **Diagnostic Signature:** `SQL1260N` ("not configured for roll-forward" or "not pending"); `LIST HISTORY` shows a new Log Chain (`C0000001`) already started.
- **Root Cause:** Issuing `COMPLETE` / `STOP` is an irreversible commit of the recovery timeline.
- **Safe Correction:**
  1. The **only** legal recovery path to apply `S0000014.LOG` now is to **re-execute `RESTORE DATABASE`** from the backup image and roll forward through `S0000014.LOG` before issuing `COMPLETE`.
- **Recheck:** Verify `Last committed transaction` reaches `S0000014.LOG` before finalizing.
- **Unsafe Fix to Avoid:** Never run `ROLLFORWARD COMPLETE` while searching for missing logs unless an Incident Commander explicitly signs off on stopping at `S0000013.LOG` and abandoning newer transactions!

### Issue 2: `db2pd -recovery` Appears Frozen During Huge Crash/Rollforward Undo Phase
- **Symptom:** `ROLLFORWARD` or crash recovery seems stuck at `100%` of logs read for 10+ minutes.
- **Evidence Collection:**
  ```bash
  db2pd -db LABDB -recovery -repeat 5 4
  db2 "LIST UTILITIES SHOW DETAIL"
  ```
- **Diagnostic Signature:** `Rollforward` completed forward redo phase and is now in the **Backward / Undo Phase** rolling back a massive uncommitted transaction that was open at the crash/PIT boundary.
- **Root Cause:** Rollforward reads logs forward (Redo) and then reverses uncommitted UOWs backward (Undo). The Undo phase does not increment forward log numbers, making it look "stuck" to impatient operators.
- **Safe Correction:**
  1. Watch `Current LSN` / `Undo` progress in `db2pd -db LABDB -recovery -repeat 5 4`.
  2. Wait cleanly for Undo to finish!
- **Recheck:** Confirm `LIST UTILITIES` finishes and `ROLLFORWARD` returns `DB20000I`.
- **Unsafe Fix to Avoid:** **NEVER** issue `kill -9` or reboot the Linux server during the Undo phase of recovery—doing so restarts crash recovery from scratch!

---

## 8. Practice

### Guided Lab: Execute a Timed 3-Scenario Recovery Decision Drill

#### Lab Objectives:
1. Measure actual elapsed RTO from start of `RESTORE` to validated `SELECT`.
2. Practice safe two-step rollforward (`QUERY STATUS` -> verify -> `COMPLETE`).
3. Verify `db2pd -recovery` inspection during recovery.

#### Step-by-Step Procedure:
```bash
# 1. Start RTO timer
T0=$(date -u +%s)
IMG=$(ls -t /tmp/lab_bkp/LABDB.0.*.001 | head -n 1)
TS=$(db2ckbkp -h "${IMG}" | awk -F'-- ' '/Timestamp/{gsub(/ /,"",$2); print $2}')

# 2. Precheck image integrity + Safe Failure Drill (simulate corrupt image detection before restoring)
db2ckbkp "${IMG}"
head -c 1024 "${IMG}" > /tmp/drill_bad.001
db2ckbkp /tmp/drill_bad.001
# Expect db2ckbkp to fail on /tmp/drill_bad.001, validating the decision to use verified ${IMG}!

# 3. Restore to test clone DRILLDB
mkdir -p /tmp/drill_data /tmp/drill_dbp /tmp/drill_logs /tmp/drill_ext
db2 "RESTORE DATABASE LABDB FROM /tmp/lab_bkp TAKEN AT ${TS} \
     ON '/tmp/drill_data' DBPATH ON '/tmp/drill_dbp' \
     INTO DRILLDB LOGTARGET '/tmp/drill_ext' NEWLOGPATH '/tmp/drill_logs' WITHOUT PROMPTING"

# 4. Inspect recovery status & test two-step rollforward
db2 "ROLLFORWARD DATABASE DRILLDB QUERY STATUS"
db2 "ROLLFORWARD DATABASE DRILLDB TO END OF BACKUP OVERFLOW LOG PATH ('/tmp/drill_ext') NORETRIEVE"
db2 "ROLLFORWARD DATABASE DRILLDB QUERY STATUS"
db2 "ROLLFORWARD DATABASE DRILLDB COMPLETE"

# 5. Smoke test & record RTO
db2 "CONNECT TO DRILLDB"
db2 "SELECT CURRENT TIMESTAMP FROM SYSIBM.SYSDUMMY1"
db2 "CONNECT RESET"
T1=$(date -u +%s)
echo "Measured Lab Drill RTO: $((T1 - T0)) seconds"

# 6. Cleanup / Reset
db2 "DROP DATABASE DRILLDB"
rm -rf /tmp/drill_* /tmp/drill_bad.001
unset T0 T1 IMG TS
db2 "TERMINATE"
```

**Expected Result:** `db2ckbkp` catches the truncated drill image while validating the real image, `DRILLDB` restores and opens via two-step rollforward, and exact RTO in seconds is recorded.

**Explanation:** Pre-validating backup CRC checksums (`db2ckbkp`), staging logs via `OVERFLOW LOG PATH`, and inspecting `QUERY STATUS` before issuing `COMPLETE` avoids dead-end restores and measures true end-to-end RTO from incident start to validated SQL smoke test.

---

## 9. Check Understanding

1. **During a restore and rollforward, `SQL1268N` halts processing because `S0000025.LOG` is missing. What is the critical mistake you must NOT make while searching for that log?**  
   *Answer:* Do **not** run `ROLLFORWARD DATABASE ... COMPLETE` (or `STOP`)! As long as the database remains in `DB working` state, you can copy `S0000025.LOG` into `OVERFLOW LOG PATH` and resume instantaneously. Running `COMPLETE` closes the recovery chain irreversibly and forces a full re-restore if the log is found 2 minutes later.

2. **How do you monitor whether a seemingly "hung" `ROLLFORWARD` or Crash Recovery is actually making progress in its Undo phase?**  
   *Answer:* Run `db2pd -db <DB> -recovery -repeat 5 4` and `db2 "LIST UTILITIES SHOW DETAIL"`. They expose the active phase (Redo vs Undo) and moving LSN/work counters without waiting on SQL locks.

3. **Why does a restore rehearsal need to measure end-to-end RTO (`T_app_ready - T_incident`) rather than just `RESTORE DATABASE` duration?**  
   *Answer:* `RESTORE DATABASE` is only one piece of downtime. Real RTO includes locating and staging images/logs from off-host vaults, `RESTORE`, `ROLLFORWARD` (including Undo), `db2rbind`/validation, starting HADR or updating DNS/ACR, and passing application smoke tests.

---

## 10. Look It Up Later

### Recovery Failure Triage Quick Reference:
- [ ] Start timer: `RTO_START=$(date -u +%s)`.
- [ ] Check image CRC before restoring: `db2ckbkp <image_file>`.
- [ ] Check incremental order: `db2ckrst -d <DB> -t <ts> -r database`.
- [ ] Check rollforward state: `db2 "ROLLFORWARD DB <DB> QUERY STATUS"`.
- [ ] Watch live recovery/undo progress: `db2pd -db <DB> -recovery -repeat 5 4`.
- [ ] Supply found missing logs: `ROLLFORWARD DB <DB> TO END OF LOGS OVERFLOW LOG PATH ('<stage_dir>')`.
- [ ] Crash recovery (when `AUTORESTART=OFF` / `SQL1015N`): `db2 "RESTART DATABASE <DB> [WRITE RESUME]"`.
- [ ] Finalize ONLY when ready: `db2 "ROLLFORWARD DB <DB> COMPLETE"`.

### Related Lessons:
- [F-02: RPO/RTO, Backup Design, Retention, and Rehearsal](F-02-rpo-rto-backup-design-retention-rehearsal.md)
- [F-06: Automatic/Manual Incremental and Delta Restore Chains](F-06-incremental-delta-restore-chains-db2ckrst.md)
- [F-07: Rollforward, End-of-Logs, PIT, and Missing Logs](F-07-rollforward-end-of-logs-pit-missing-logs.md)
- [K-02: Recovery Practicum: Full, Incremental, PIT, and Tablespace](../11-senior-dba-capstone/K-02-recovery-practicum-full-incr-pit-tbsp.md)

### Authoritative References:
- [IBM Documentation: Backing up and restoring Db2 databases](https://www.ibm.com/docs/en/db2/12.1?topic=backup-backing-up-restoring-db2)
- [IBM Documentation: db2pd — Monitor and troubleshoot Db2 database](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2pd-monitor-troubleshoot-database)
- [IBM Documentation: ROLLFORWARD DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-rollforward-command)
- [IBM Documentation: RESTART DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-restart-database-command)
