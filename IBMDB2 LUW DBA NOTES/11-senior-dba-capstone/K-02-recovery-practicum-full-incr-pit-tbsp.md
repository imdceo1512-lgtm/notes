# K-02: Recovery Practicum: Full, Incremental, Point-in-Time, and Tablespace Recovery

```
Lesson ID: K-02
Domain: 11-senior-dba-capstone
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (End-to-End DR & Logical Recovery Practicum on LABDB)
Platform/Topology Notes:
  - Integrates Domain F (F-01 through F-09): db2ckbkp, db2ckrst, REDIRECT GENERATE SCRIPT, LOGTARGET, OVERFLOW LOG PATH, PIT, and Online Tablespace Recovery.
  - DPF / pureScale: In DPF, coordinate PIT across all partitions (`ON ALL DBPARTITIONNUMS`); in pureScale, verify shared log stream recovery.
Required Authority: SYSADM, SYSCTRL, or SYSMAINT.
Verification Status: Reference-checked against IBM Db2 12.1 recovery documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Execute four end-to-end disaster recovery scenarios under simulated SLA pressure—**1) Full + Point-in-Time recovery** before an accidental `DROP`/`DELETE`, **2) Incremental + Delta manual chain** ordered via `db2ckrst`, **3) Online single-tablespace recovery** while other schemas stay live, and **4) Redirected restore (`REDIRECT GENERATE SCRIPT`)** onto alternate storage paths—measuring actual end-to-end **RTO**.

**When to use:** DR rehearsal game-days, senior DBA certification drills, and live P1 recovery execution.

**Safest first step:** Always run **`db2ckbkp`** on every required image and **`db2ckrst`** on incremental chains *before* touching any target database—and always run `ROLLFORWARD` **without `COMPLETE`** first to verify `QUERY STATUS`!

---

## 2. Learn the Concept

### End-to-End Recovery Strategy Selector

```mermaid
flowchart TD
    Incident["Recovery Required"] --> Type{"What Failed?"}
    
    Type -->|"Whole Host Lost\n(Hardware / OS Failure)"| FullCrash["Scenario 1: Full / Incr Chain + TO END OF LOGS\n1. db2ckbkp + db2ckrst\n2. RESTORE (Redirect if new paths)\n3. ROLLFORWARD TO END OF LOGS -> Verify -> COMPLETE"]
    
    Type -->|"Accidental DROP TABLE\nor Bad DELETE at T_err"| PIT["Scenario 2: Clone PIT Recovery (ZERO Prod Downtime!)\n1. Restore Full/Incr INTO TEMP_PIT_DB (Redirected)\n2. ROLLFORWARD TO T_err - 1s USING UTC NORETRIEVE\n3. COMPLETE -> EXPORT lost table -> LOAD into Prod!"]
    
    Type -->|"Single Tablespace Disk/Page\nCorruption (Not SYSCATSPACE)"| Tbsp["Scenario 3: Online Tablespace Recovery\n1. Check SYSCAT.TABLES for paired Index/LOB TBSPs\n2. RESTORE TABLESPACE (TS1) ONLINE\n3. ROLLFORWARD TO END OF LOGS TABLESPACE (TS1) ONLINE"]
```

### Senior Recovery Principles:
1. **Never Overwrite Production In-Place for a Single Dropped Table!** If a developer dropped `APP.INVOICES` at `14:30`, restoring production in place destroys 100% of all *other* tables' commits since `14:30`! Instead, restore **into a sidecar clone (`INTO PIT_REC`)** using redirected paths, roll forward to `14:29:59`, `EXPORT` `APP.INVOICES`, and `LOAD` it back into live production!
2. **Isolate Cloned `DB CFG` Immediately:** Whenever restoring into `PIT_REC` or `DR_TEST` on a host with network/mount visibility to Prod, immediately overwrite `LOGARCHMETH1`, `LOGARCHMETH2`, `FAILARCHPATH`, and `HADR_*` before opening the clone!
3. **Never Issue `COMPLETE` Blindly:** Verify `Last committed transaction` in `ROLLFORWARD QUERY STATUS` matches your exact target timestamp or final log before finalizing.

---

## 3. Choose an Approach

| Scenario | Target Database | Rollforward Option | RPO / Downtime Profile |
|---|---|---|---|
| **Single table dropped (`DROP TABLE`)** | Alternate Clone (`INTO PIT_REC`) | `TO <T_err - 1s> USING UTC` | Zero outage for rest of Prod; zero loss on other tables! |
| **Entire DB corrupted, Incr+Delta chain** | Primary or DR (`INTO LABDB`) | `TO END OF LOGS` | Uses `db2ckrst` order; minimal RPO |
| **One non-catalog tablespace damaged** | Live Production (`ONLINE`) | `TO END OF LOGS TABLESPACE (...) ONLINE` | Other tablespaces stay 100% online! |
| **New server with different disk layout** | New Host (`REDIRECT GENERATE SCRIPT`) | `TO END OF LOGS` / `TO END OF BACKUP` | Clean path remapping via `SET STOGROUP PATHS` |

---

## 4. Understand the Lifecycle

```
[ Step 1: Start RTO Clock & Inventory Images ]  -> db2ckbkp + db2ckrst + verify logs
[ Step 2: Preserve Surviving Active Logs ]       -> cp -p /db2log/* /tmp/saved_logs (if in-place!)
[ Step 3: Execute Restore / Redirect / Chain ]   -> Monitor LIST UTILITIES SHOW DETAIL
[ Step 4: Staged Rollforward (NO COMPLETE!) ]    -> Check QUERY STATUS -> Verify Last Committed TS
[ Step 5: Finalize & Re-Isolate ]                -> COMPLETE -> Fix LOGARCHMETH1 if clone -> Validate Data -> Stop RTO Clock
```

---

## 5. Do the Work

### Branch 1: Sidecar Point-in-Time Table Rescue via Redirected + Incremental Chain
*Target:* Linux Host (`db2inst1`)  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `SYSCTRL`

#### Step 1: Precheck — Verify Free Space, Clone Name, RTO Stopwatch & Image Chain
```bash
RTO_T0=$(date -u +%s)
df -h /tmp
db2 list db directory | grep -i "PIT_REC" && echo "ERROR: PIT_REC already exists!" || echo "OK: PIT_REC name is free"

# Suppose chain is Full (10:00) -> Incr (12:00) -> Delta (14:00), and DROP TABLE happened at 14:35:00 UTC!
# Note: Target PIT 14:34:55 UTC is >= Delta (14:00) MRT!
db2ckbkp -h /db2bkp/LABDB.0.db2inst1.DBPART000.20261210100000.001
db2ckbkp -h /db2bkp/LABDB.0.db2inst1.DBPART000.20261210120000.001
db2ckbkp -h /db2bkp/LABDB.0.db2inst1.DBPART000.20261210140000.001
db2ckrst -d LABDB -t 20261210140000 -r database
```

#### Step 2: Scoped Execution — Redirected Manual Incremental Chain into `PIT_REC`
```bash
mkdir -p /tmp/pit_data /tmp/pit_dbp /tmp/pit_logs /tmp/pit_ext /tmp/pit_arch

# Pass 1: Target Delta (14:00) WITH REDIRECT into PIT_REC
db2 "RESTORE DATABASE LABDB INCREMENTAL FROM /db2bkp TAKEN AT 20261210140000 \
     ON '/tmp/pit_data' DBPATH ON '/tmp/pit_dbp' INTO PIT_REC \
     NEWLOGPATH '/tmp/pit_logs' REDIRECT WITHOUT PROMPTING"
db2 "SET STOGROUP PATHS FOR IBMSTOGROUP ON '/tmp/pit_data'"
db2 "RESTORE DATABASE LABDB CONTINUE"

# Pass 2: Base Full (10:00)
db2 "RESTORE DATABASE LABDB INCREMENTAL FROM /db2bkp TAKEN AT 20261210100000 INTO PIT_REC WITHOUT PROMPTING"

# Pass 3: Intermediate Incr (12:00)
db2 "RESTORE DATABASE LABDB INCREMENTAL FROM /db2bkp TAKEN AT 20261210120000 INTO PIT_REC WITHOUT PROMPTING"

# Pass 4: Target Delta (14:00) AGAIN with LOGTARGET
db2 "RESTORE DATABASE LABDB INCREMENTAL FROM /db2bkp TAKEN AT 20261210140000 INTO PIT_REC \
     LOGTARGET '/tmp/pit_ext' WITHOUT PROMPTING"
```

#### Step 3: Two-Step Point-in-Time Rollforward & Safe Export
```bash
# 1. Stage Prod archive logs alongside /tmp/pit_ext (or include Prod archive dir in OVERFLOW LOG PATH)
# 2. Apply logs up to 14:34:55 UTC WITHOUT COMPLETE first:
db2 "ROLLFORWARD DATABASE PIT_REC TO 2026-12-10-14.34.55.000000 USING UTC \
     OVERFLOW LOG PATH ('/tmp/pit_ext', '/db2arch/db2inst1/LABDB/NODE0000/LOGSTREAM0000/C0000000') NORETRIEVE"

# 3. Verify Last Committed Transaction is <= 14:34:55 UTC, then COMPLETE:
db2 "ROLLFORWARD DATABASE PIT_REC QUERY STATUS"
db2 "ROLLFORWARD DATABASE PIT_REC COMPLETE"

# 4. Isolate PIT_REC archive path immediately, export rescued table, and record RTO!
db2 "UPDATE DB CFG FOR PIT_REC USING LOGARCHMETH1 DISK:/tmp/pit_arch HADR_LOCAL_HOST NULL HADR_REMOTE_HOST NULL"
db2 "CONNECT TO PIT_REC"
db2 "EXPORT TO /tmp/rescued_orders.ixf OF IXF SELECT * FROM app.orders"
db2 "CONNECT RESET"

RTO_T1=$(date -u +%s)
echo "Measured Recovery Practicum RTO: $((RTO_T1 - RTO_T0)) seconds"
```

#### Step 4: Rollback / Escalation Boundary
```bash
# Sidecar PIT_REC leaves live LABDB untouched; to abort/clean up PIT_REC:
db2 "ROLLFORWARD DATABASE PIT_REC CANCEL" 2>/dev/null || true
db2 "DROP DATABASE PIT_REC" 2>/dev/null || true
rm -rf /tmp/pit_data /tmp/pit_dbp /tmp/pit_logs /tmp/pit_ext /tmp/pit_arch /tmp/rescued_orders.ixf
```
- **Escalation boundary:** Do **not** issue `ROLLFORWARD ... COMPLETE` if `QUERY STATUS` shows a missing log or unexpected `Last committed transaction` timestamp! If `db2ckbkp` fails CRC checks or required archive logs are missing from both `/tmp/pit_ext` and `/db2arch`, halt and escalate to backup/storage engineering to retrieve earlier backup/log copies.

---

## 6. Worked Example

### Realistic Scenario: Recovering Dropped `APP.ORDERS` in 8 Minutes Without Touching Live Users
At `14:35:00 UTC`, a cleanup script drops `APP.ORDERS` on `LABDB`. All other tables continue taking orders.

```text
Timeline & Evidence:
- 14:38 UTC (T+0m): DBA starts sidecar recovery INTO PIT_REC (redirected onto /tmp/pit_*).
- 14:41 UTC (T+3m): Manual 4-pass incremental chain completes (14:00 -> 10:00 -> 12:00 -> 14:00).
- 14:43 UTC (T+5m): ROLLFORWARD TO 2026-12-10-14.34.55.000000 USING UTC completes -> QUERY STATUS confirms Last committed = 14:34:54 UTC -> COMPLETE!
- 14:45 UTC (T+7m): EXPORT 142,800 rows to IXF -> Recreate APP.ORDERS on LABDB -> LOAD ... COPY YES -> SET INTEGRITY -> RUNSTATS!
- 14:46 UTC (T+8m): Total Measured RTO = 8 minutes; ZERO downtime for other schemas!
```

**Interpretation:**
- Sidecar `INTO PIT_REC` avoided wiping 11 minutes of live transactions on healthy tables!
- Running `QUERY STATUS` before `COMPLETE` guaranteed `Last committed transaction` stopped strictly prior to `14:35:00 UTC`.

---

## 7. Diagnose Problems

### Issue 1: Restoring PIT Backup Fails Because Desired PIT Is Before Latest Delta Backup (`SQL1273N`)
- **Symptom:** Accidental `DROP TABLE` happened at `13:15 UTC` (which is **before** the `14:00` Delta!). Restoring the `14:00` Delta throws `SQL1273N` when rolling forward to `13:14:55`.
- **Evidence Collection:** Compare `T_drop` (`13:15`) against `LIST HISTORY BACKUP` timestamps (`10:00` Full, `12:00` Incr, `14:00` Delta).
- **Root Cause:** Minimum Recovery Time (MRT) of the `14:00` Delta is `14:00`—it already contains the `13:15` drop!
- **Safe Correction:** Restore the **`12:00` Incremental** chain (`12:00` -> `10:00` -> `12:00`) instead, and roll forward using archive logs from `12:00` to `13:14:55 UTC`!
- **Recheck:** `ROLLFORWARD QUERY STATUS` shows `Last committed transaction <= 13:14:55 UTC`.
- **Unsafe Fix to Avoid:** Never delete the `12:00` / `10:00` backups until retention windows safely cover logical recovery needs!

### Issue 2: Sidecar `PIT_REC` Restore Fails with `SQL1051N` or `NEWLOGPATH` Collision
- **Symptom:** Running `RESTORE ... INTO PIT_REC` on the same host overwrites or fails locking `LABDB`'s live `/db2log` directory!
- **Evidence Collection:** Check `NEWLOGPATH` and `DBPATH ON` in the restore command.
- **Root Cause:** Without `NEWLOGPATH '/tmp/pit_logs'` and `DBPATH ON '/tmp/pit_dbp'`, `RESTORE` attempts to reuse the live database's log/storage directories!
- **Safe Correction:** Always pass explicit isolated `ON`, `DBPATH ON`, `NEWLOGPATH`, and `LOGTARGET` directories when restoring a clone on the same host as Production!
- **Recheck:** Inspect `ls /tmp/pit_*` and verify zero files touched in `/db2log` or `/db2data`.
- **Unsafe Fix to Avoid:** Never run `INTO <CLONE>` on the same host without specifying a separate `NEWLOGPATH`!

---

## 8. Practice

### Guided Lab: Full Redirected Sidecar Recovery + Measured RTO Cleanup Drill

#### Lab Objectives:
1. Run `db2ckbkp` and `db2ckrst` prechecks.
2. Execute redirected restore `INTO K02_DRILL` with isolated `NEWLOGPATH` and `LOGTARGET`.
3. Run two-step rollforward, verify data, measure RTO, and clean up safely.

#### Step-by-Step Procedure:
```bash
T0=$(date -u +%s)
IMG=$(ls -t /tmp/lab_bkp/LABDB.0.*.001 | head -n 1)
TS=$(db2ckbkp -h "${IMG}" | awk -F'-- ' '/Timestamp/{gsub(/ /,"",$2); print $2}')
db2ckbkp "${IMG}"

mkdir -p /tmp/k02_data /tmp/k02_dbp /tmp/k02_logs /tmp/k02_ext /tmp/k02_arch
db2 "RESTORE DATABASE LABDB FROM /tmp/lab_bkp TAKEN AT ${TS} \
     ON '/tmp/k02_data' DBPATH ON '/tmp/k02_dbp' INTO K02_DRILL \
     LOGTARGET '/tmp/k02_ext' NEWLOGPATH '/tmp/k02_logs' WITHOUT PROMPTING"

db2 "ROLLFORWARD DATABASE K02_DRILL TO END OF BACKUP OVERFLOW LOG PATH ('/tmp/k02_ext') NORETRIEVE"
db2 "ROLLFORWARD DATABASE K02_DRILL QUERY STATUS"
db2 "ROLLFORWARD DATABASE K02_DRILL COMPLETE"
db2 "UPDATE DB CFG FOR K02_DRILL USING LOGARCHMETH1 DISK:/tmp/k02_arch"

db2 "CONNECT TO K02_DRILL"
db2 "SELECT COUNT(*) FROM SYSCAT.TABLES"
db2 "CONNECT RESET"

T1=$(date -u +%s)
echo "K-02 Drill RTO: $((T1 - T0)) seconds"
```

**Expected Result:** Full redirected restore, two-step rollforward, isolation update, and verification succeed with measured RTO.

#### Safe Failure Drill:
Before issuing `ROLLFORWARD ... COMPLETE` on `K02_DRILL` (right after `TO END OF BACKUP`), test requesting a future timestamp with `NORETRIEVE` to observe how Db2 preserves `ROLLFORWARD PENDING` without corrupting recovery when a log is unavailable:
```bash
# Run BEFORE 'ROLLFORWARD DATABASE K02_DRILL COMPLETE':
db2 "ROLLFORWARD DATABASE K02_DRILL TO 2099-01-01-00.00.00.000000 USING UTC OVERFLOW LOG PATH ('/tmp/k02_ext') NORETRIEVE" || true
db2 "ROLLFORWARD DATABASE K02_DRILL QUERY STATUS"
```
Observe `Rollforward status = DB pending`—because `COMPLETE` was withheld, you can still verify `QUERY STATUS` and finalize cleanly once ready!

#### Cleanup / Reset:
```bash
db2 "DROP DATABASE K02_DRILL"
rm -rf /tmp/k02_*
unset T0 T1 IMG TS
db2 list db directory | grep -i "K02_DRILL" || echo "Verified K02_DRILL removed"
```

#### Explanation:
Running `RESTORE ... INTO K02_DRILL` with dedicated `ON`, `DBPATH ON`, `NEWLOGPATH`, and `LOGTARGET` directories isolates the recovery clone completely from live `LABDB`. Separating `ROLLFORWARD` from `ROLLFORWARD ... COMPLETE` lets you inspect `QUERY STATUS` (and recover from missing-log `NORETRIEVE` errors) before crossing the irreversible `COMPLETE` boundary.

---

## 9. Check Understanding

1. **Why is sidecar recovery (`RESTORE INTO PIT_REC` -> `EXPORT` -> `LOAD`) preferred over in-place PIT restore when a single table is accidentally dropped?**  
   *Answer:* An in-place PIT restore rolls the *entire* database backward to before the drop, destroying every valid transaction committed in all other tables after the error. Restoring into a sidecar clone rescues only the lost table while keeping live production online!

2. **If a table was dropped at `13:15` and backups ran at `10:00` (Full), `12:00` (Incr), and `14:00` (Delta), which backup timestamp must you restore?**  
   *Answer:* The **`12:00` Incremental** (plus the `10:00` Full). The `14:00` Delta was taken *after* the `13:15` drop, so its Minimum Recovery Time is `14:00` (`SQL1273N` blocks rolling it back to `13:15`).

3. **Why must `NEWLOGPATH` and `LOGARCHMETH1` both be isolated when restoring a clone on the same host as Production?**  
   *Answer:* Without an isolated `NEWLOGPATH`, the clone attempts to write into Production's live active logs; without isolating `LOGARCHMETH1`, the clone archives new logs directly into Production's archive chain, polluting Production recovery history!

---

## 10. Look It Up Later

### Recovery Practicum Quick Reference:
- [ ] Precheck: `db2ckbkp <img_file>` & `db2ckrst -d <DB> -t <ts> -r database`.
- [ ] Sidecar Clone: Always specify `ON`, `DBPATH ON`, `INTO <CLONE>`, `NEWLOGPATH`, `LOGTARGET`.
- [ ] Two-step Rollforward: Run `TO <target> OVERFLOW LOG PATH (...) NORETRIEVE` -> `QUERY STATUS` -> `COMPLETE`.
- [ ] Isolate Clone immediately: `UPDATE DB CFG FOR <CLONE> USING LOGARCHMETH1 DISK:<isolated>`.
- [ ] Measure RTO: `T_smoke_test_ok - T_incident_start`.

### Related Lessons:
- [F-05: Full and Redirected Restore to Alternate Targets](../06-logging-backup-recovery/F-05-full-redirected-restore-alternate-targets.md)
- [F-06: Automatic/Manual Incremental and Delta Restore Chains](../06-logging-backup-recovery/F-06-incremental-delta-restore-chains-db2ckrst.md)
- [F-07: Rollforward, End-of-Logs, PIT, and Missing Logs](../06-logging-backup-recovery/F-07-rollforward-end-of-logs-pit-missing-logs.md)
- [F-09: Recovery Failure Drills, Decision Trees, and Measured RTO](../06-logging-backup-recovery/F-09-recovery-failure-drills-decision-trees-rto.md)

### Authoritative References:
- [IBM Documentation: BACKUP DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-backup-database-command)
- [IBM Documentation: RESTORE DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-restore-database)
- [IBM Documentation: ROLLFORWARD DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-rollforward-command)
