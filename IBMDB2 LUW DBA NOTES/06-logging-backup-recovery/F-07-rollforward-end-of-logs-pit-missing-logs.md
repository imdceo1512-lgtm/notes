# F-07: Rollforward, End-of-Logs, Point-in-Time Recovery, STOP/COMPLETE Decisions, and Missing Logs

```
Lesson ID: F-07
Domain: 06-logging-backup-recovery
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical `ROLLFORWARD DATABASE` syntax, `QUERY STATUS`, `OVERFLOW LOG PATH`, `NORETRIEVE`, `USING LOCAL TIME` / `UTC`, and `STOP`/`COMPLETE` gate.
  - DPF / pureScale: In DPF, PIT rollforward automatically coordinates across all partitions (`ON ALL DBPARTITIONNUMS`) to ensure global transactional consistency; in pureScale, merges log streams from all members by LSN/timestamp.
Required Authority: SYSADM, SYSCTRL, or SYSMAINT.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Replay transaction logs after an online restore using **`ROLLFORWARD DATABASE`**—choosing accurately between **`TO END OF LOGS`** (maximum data recovery), **`TO END OF BACKUP`** (consistent point right at online backup end), and **Point-in-Time (`TO <timestamp> USING LOCAL TIME` or `UTC`)** (recovering to 1 second before an accidental `DROP`/`DELETE`), staging missing logs via **`OVERFLOW LOG PATH`**, and gating the **irreversible `STOP`/`COMPLETE` decision**.

**When to use:** Completing any online or incremental restore, undoing accidental logical data destruction via Point-in-Time recovery, or resolving `SQL1268N` / `SQL1273N` rollforward stalls.

**Safest first step:** Always run **`ROLLFORWARD DATABASE LABDB QUERY STATUS`** before issuing `STOP` or `COMPLETE`—and run `ROLLFORWARD` **without `STOP`/`COMPLETE`** first if you are unsure whether more logs exist or whether the timestamp is right!

---

## 2. Learn the Concept

### Rollforward States, Minimum Recovery Time & the Irreversible `COMPLETE` Gate

After restoring an online backup, the database sits in `ROLLFORWARD PENDING` (`SQL1117N`). Notice that `ROLLFORWARD` has **two phases**: applying logs (which leaves the DB still open for *additional* logs!) and issuing **`STOP` / `COMPLETE`** (which rolls back any uncommitted UOWs at that point, opens the database for users, and **starts a new Log Chain**!).

```mermaid
stateDiagram-v2
    [*] --> RollforwardPending: Online Restore Completes (SQL1117N)
    RollforwardPending --> InProgress: ROLLFORWARD DB LABDB TO <target> (NO STOP yet!)
    InProgress --> InProgress: Supply extra logs via OVERFLOW LOG PATH
    InProgress --> MissingLogStop: SQL1268N (Log missing -> stage log & retry!)
    InProgress --> Complete: Issue ROLLFORWARD ... COMPLETE / STOP
    Complete --> NormalDB: New Log Chain (C0000001) Starts! CANNOT apply more logs!
```

### Critical Concepts:
1. **`STOP` vs. `COMPLETE` (Synonyms, Both Irreversible!):**
   - Running `ROLLFORWARD DB LABDB TO END OF LOGS` *without* `STOP` or `COMPLETE` applies every available log and leaves the database in **`Rollforward in progress`**—you can still copy missing logs into `OVERFLOW LOG PATH` and continue!
   - The instant you pass **`AND COMPLETE`** (or `AND STOP`), Db2 rolls back open uncommitted transactions, closes the recovery window, increments the **Log Chain** (`C0000000` -> `C0000001`), and opens the database. **If you forgot one log file and already ran `COMPLETE`, you must `RESTORE` from scratch!**
2. **End of Logs vs. Point-in-Time (`PIT`) vs. End of Backup:**
   - **`TO END OF LOGS`:** Replays everything in active + archive + overflow logs up to the crash/present. Use for hardware failures.
   - **`TO END OF BACKUP`:** Replays only up to the end of the online backup window (needs only embedded `INCLUDE LOGS`).
   - **`TO 2026-12-10-14.29.59.000000 USING LOCAL TIME` (or `USING UTC`):** Replays up to a specific second (e.g., 1 second before an accidental `DROP TABLE`). **Warning:** PIT cannot stop *earlier* than the backup's **Minimum Recovery Time (`MRT`)** (the end of the online backup itself)!
3. **`OVERFLOW LOG PATH` & `NORETRIEVE`:**
   - `OVERFLOW LOG PATH (/db2arch_stage)` tells Db2 where manually staged or `LOGTARGET`-extracted logs live.
   - Adding `NORETRIEVE` prevents Db2 from pulling newer production archive logs from `LOGARCHMETH1` (crucial when restoring a QA clone on a host that can see prod archives!).

---

## 3. Choose an Approach

| Recovery Target | Exact Command Clause | When to Use | Critical Constraint |
|---|---|---|---|
| **Maximum Data (Hardware Crash)** | `TO END OF LOGS` | Disk crash / server loss where all archive + surviving active logs must replay | Do not overwrite surviving `/db2log` active logs before copying them aside! |
| **Logical Corruption (`DROP`/`DELETE`)** | `TO 2026-12-10-14.29.59.000000 USING UTC` (or `USING LOCAL TIME`) | Accidental `DROP TABLE` / `DELETE` without `WHERE` at `14:30:00` | Must be `>= Minimum Recovery Time` (`QUERY STATUS`) of the restored backup |
| **Consistent Clone (No post-backup logs)** | `TO END OF BACKUP` | Cloning Prod online backup into QA with `LOGTARGET` embedded logs | Add `NORETRIEVE` so QA doesn't read Prod's live archive path |
| **Uncertain Log Availability** | Run **without** `STOP`/`COMPLETE` first -> inspect `QUERY STATUS` -> then `COMPLETE` | Whenever log chain completeness is uncertain | Prevents irreversible premature `COMPLETE`! |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Inspect Post-Restore Status ]
   - ROLLFORWARD DB LABDB QUERY STATUS.
   - Note: Next log to be read, Last committed transaction time, Minimum recovery time (MRT).
         │
         ▼
[ Phase 2: Stage Logs & Test Apply (NO STOP!) ]
   - Stage extracted/missing logs in /db2arch_stage.
   - Run ROLLFORWARD DB LABDB TO <target> OVERFLOW LOG PATH ('/db2arch_stage') NORETRIEVE.
   - Inspect QUERY STATUS again to verify exact Next log & Last committed timestamp!
         │
         ▼
[ Phase 3: Finalize Gate (COMPLETE / STOP) ]
   - Only after verifying Last committed transaction matches goal:
   - Run ROLLFORWARD DB LABDB COMPLETE.
         │
         ▼
[ Phase 4: Post-Recovery Baseline ]
   - Verify CONNECT TO LABDB succeeds and data is intact.
   - Note new Log Chain (C0000001) and take a fresh backup if PIT branched history!
```

---

## 5. Do the Work

### Branch 1: Safe Two-Step Point-in-Time (PIT) Rollforward with `OVERFLOW LOG PATH`
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM`, `SYSCTRL`, or `SYSMAINT`

#### Step 1: Precheck `QUERY STATUS` and Minimum Recovery Time (MRT)
```bash
# Inspect exact rollforward pending status before applying any logs
db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"
```

#### Step 2: Scoped Execution — Stage Logs & Apply PIT Without `COMPLETE` First
```bash
# 1. Suppose accidental DELETE happened at 2026-12-10 14:30:05 UTC.
#    Target 14:30:00 UTC (verify target >= MRT shown in QUERY STATUS!).
#    Apply logs WITHOUT COMPLETE first so we can verify status safely:
db2 "ROLLFORWARD DATABASE LABDB TO 2026-12-10-14.30.00.000000 USING UTC \
     OVERFLOW LOG PATH ('/db2arch_stage') NORETRIEVE"

# 2. Inspect exact Last Committed Transaction timestamp reached:
db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"
```

#### Step 3: Finalize Irreversible Gate (`COMPLETE`)
```bash
# 3. Once verified, finalize recovery and open database:
db2 "ROLLFORWARD DATABASE LABDB COMPLETE"
```

#### Step 4: Postcheck Verification
```bash
db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"
db2 "CONNECT TO LABDB"
db2 "SELECT COUNT(*) FROM app.orders"
db2 "CONNECT RESET"
```
*Expected Output:* `Rollforward status = not pending`, `app.orders` retains pre-delete rows!

#### Step 5: Rollback / Recovery Boundary (`STOP`/`COMPLETE` Irreversibility)
- **Resumable Before `STOP`/`COMPLETE`:** If `QUERY STATUS` after Step 2 shows you stopped 5 minutes *too early* (e.g., `14:25:00` instead of `14:30:00`) or missed a log file (`SQL1268N`), because you did **not** issue `STOP` or `COMPLETE` yet, the database remains in `DB working` state and you can simply stage the missing logs in `OVERFLOW LOG PATH` or run `ROLLFORWARD DB LABDB TO 2026-12-10-14.30.00.000000 USING UTC` to move forward.
- **Irreversible After `STOP`/`COMPLETE`:** Issuing `ROLLFORWARD ... STOP` or `COMPLETE` is **irreversible**—it rolls back open uncommitted transactions, closes the recovery branch, increments the Log Chain (`C0000000` -> `C0000001`), and opens the database. Once executed, no additional pre-recovery logs can be applied without starting `RESTORE DATABASE` over from scratch.

---

## 6. Worked Example

### Realistic Scenario: Resolving `SQL1268N` (Missing Log File) Using `OVERFLOW LOG PATH`
During `ROLLFORWARD DATABASE LABDB TO END OF LOGS`, Db2 halts with `SQL1268N` on log `S0000014.LOG`.

```bash
[db2inst1@db2node01 ~]$ db2 "ROLLFORWARD DATABASE LABDB TO END OF LOGS"
SQL1268N  Rollforward recovery processing has stopped because of error "SQL1042C" while retrieving log file "S0000014.LOG" for database "LABDB" on database partition "0" and log stream "0".

[db2inst1@db2node01 ~]$ db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"
                                 Rollforward Status
 Input database alias                   = LABDB
 Number of database partitions          = 1
 Rollforward status                     = DB  working
 Next log file to be read               = S0000014.LOG
 Log files processed                    = S0000010.LOG - S0000013.LOG
 Last committed transaction             = 2026-12-10-14.18.22.000000 UTC

# Locate S0000014.LOG in FAILARCHPATH or off-host tape/S3 vault and copy to /tmp/stage_logs:
[db2inst1@db2node01 ~]$ cp /db2failarch/db2inst1/LABDB/NODE0000/LOGSTREAM0000/C0000000/S0000014.LOG /tmp/stage_logs/

# Continue rollforward pointing OVERFLOW LOG PATH to staged log:
[db2inst1@db2node01 ~]$ db2 "ROLLFORWARD DATABASE LABDB TO END OF LOGS OVERFLOW LOG PATH ('/tmp/stage_logs') AND COMPLETE"
                                 Rollforward Status
 Input database alias                   = LABDB
 Rollforward status                     = not pending
 Log files processed                    = S0000010.LOG - S0000014.LOG
DB20000I  The ROLLFORWARD command completed successfully.
```

**Interpretation:**
- `Rollforward status = DB working` proved the recovery had not been finalized (`COMPLETE` was not issued yet!).
- `Next log file to be read = S0000014.LOG` pinpointed the exact missing log file.
- Copying `S0000014.LOG` from `FAILARCHPATH` into `/tmp/stage_logs` and passing `OVERFLOW LOG PATH` resumed seamlessly without re-restoring the entire database!

---

## 7. Diagnose Problems

### Issue 1: `SQL1273N` Point-in-Time Target Earlier Than Minimum Recovery Time
- **Symptom:** Running `ROLLFORWARD DB LABDB TO 2026-12-10-09.55.00.000000 USING UTC AND COMPLETE` fails with `SQL1273N An operation reading the logs on database "LABDB" cannot continue because of a missing log file or an invalid point-in-time` (or `SQL1276N` / `SQL4970N` database cannot be rolled forward to a timestamp earlier than `MRT`).
- **Evidence Collection:**
  ```bash
  db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"
  db2 "LIST HISTORY BACKUP ALL FOR LABDB"
  ```
- **Diagnostic Signature:** Target timestamp (`09:55:00`) is earlier than the online backup's completion timestamp (`10:02:15` = Minimum Recovery Time).
- **Root Cause:** An online backup cannot be rolled forward to a timestamp *earlier* than when the backup itself finished (`End Backup` log record)—the database pages inside the image are inconsistent prior to that point!
- **Safe Correction:**
  1. To recover to `09:55:00`, you must restore an **older** backup image taken *before* `09:55:00` (e.g., yesterday's backup) and roll forward to `09:55:00`.
  2. Otherwise, adjust PIT forward to `>= MRT` (`TO END OF BACKUP` or later).
- **Recheck:** Verify `ROLLFORWARD QUERY STATUS` shows clean `not pending`.
- **Unsafe Fix to Avoid:** Never try to bypass MRT by issuing `COMPLETE` at `09:55`—Db2 rightly blocks it to prevent physical page corruption.

### Issue 2: `SQL1268N` Missing Log Because Active Log Was Overwritten Before Recovery
- **Symptom:** Restoring a backup in place (`REPLACE EXISTING`) overwrote surviving active logs `/db2log` if the DBA didn't back them up first, or an unarchived active log was lost.
- **Evidence Collection:**
  ```bash
  db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"
  ls -la /db2arch/.../C0000000/ /db2log/.../LOGSTREAM0000/
  ```
- **Diagnostic Signature:** `Next log file to be read = S0000019.LOG`, and only `S0000010.LOG`–`S0000018.LOG` exist in `/db2arch`.
- **Root Cause:** `S0000019.LOG` was the active log at crash time and had not yet been archived before `RESTORE` reinitialized active logs.
- **Safe Correction:**
  1. Always `cp -p` surviving active logs from `/db2log` to `/tmp/saved_active_logs` **before** running an in-place `RESTORE`!
  2. If `S0000019.LOG` is truly gone forever, you can only roll forward up to the end of `S0000018.LOG`: issue `ROLLFORWARD DATABASE LABDB COMPLETE` (accepting RPO loss of transactions inside `S0000019.LOG`)—*only* if `S0000018.LOG` is already past Minimum Recovery Time!
- **Recheck:** Verify `Rollforward status = not pending` and validate business data consistency.
- **Unsafe Fix to Avoid:** Never rename `S0000018.LOG` to `S0000019.LOG`—log sequence headers are checksummed and this fails immediately.

---

## 8. Practice

### Guided Lab: Perform Two-Step Rollforward with `OVERFLOW LOG PATH` and `QUERY STATUS`

#### Lab Objectives:
1. Observe `ROLLFORWARD PENDING` state after restoring an online backup into `CLONEDB`.
2. Inspect `QUERY STATUS` (`Next log file to be read` and `Last committed transaction`).
3. Apply logs without `COMPLETE`, inspect status again, then finalize with `COMPLETE`.

#### Step-by-Step Procedure:
```bash
# 1. Restore latest online backup into temporary lab DB RF_LAB
IMG=$(ls -t /tmp/lab_bkp/LABDB.0.*.001 | head -n 1)
TS=$(db2ckbkp -h "${IMG}" | awk -F'-- ' '/Timestamp/{gsub(/ /,"",$2); print $2}')
mkdir -p /tmp/rf_data /tmp/rf_dbp /tmp/rf_logs /tmp/rf_ext
db2 "RESTORE DATABASE LABDB FROM /tmp/lab_bkp TAKEN AT ${TS} ON '/tmp/rf_data' DBPATH ON '/tmp/rf_dbp' INTO RF_LAB LOGTARGET '/tmp/rf_ext' NEWLOGPATH '/tmp/rf_logs' WITHOUT PROMPTING"

# 2. Check initial status (Expect: DB pending)
db2 "ROLLFORWARD DATABASE RF_LAB QUERY STATUS"

# 3. Apply extracted logs WITHOUT COMPLETE
db2 "ROLLFORWARD DATABASE RF_LAB TO END OF BACKUP OVERFLOW LOG PATH ('/tmp/rf_ext') NORETRIEVE"

# 4. Inspect status (Expect: DB working)
db2 "ROLLFORWARD DATABASE RF_LAB QUERY STATUS"

# 5. Finalize recovery (Irreversible gate)
db2 "ROLLFORWARD DATABASE RF_LAB COMPLETE"
db2 "ROLLFORWARD DATABASE RF_LAB QUERY STATUS"

# 6. Safe Failure Drill: Attempt another ROLLFORWARD after COMPLETE (Irreversibility proof)
db2 "ROLLFORWARD DATABASE RF_LAB TO END OF LOGS"
# Expect SQL1260N ("not configured for roll-forward" / not pending) proving COMPLETE permanently closed the chain!

# 7. Cleanup / Reset
db2 "DROP DATABASE RF_LAB"
rm -rf /tmp/rf_*
unset IMG TS
db2 "TERMINATE"
```

**Expected Result:** Status transitions cleanly: `DB pending` -> `DB working` -> `not pending`, and post-`COMPLETE` rollforward attempts fail predictably with `SQL1260N`.

**Explanation:** Separating log replay (`ROLLFORWARD` without `STOP`/`COMPLETE`) from finalization (`COMPLETE`/`STOP`) keeps the recovery timeline open in `DB working` state so you can verify `Last committed transaction` and supply missing logs before irreversibly starting a new log chain.

---

## 9. Check Understanding

1. **Why is running `ROLLFORWARD DB ... TO END OF LOGS` *without* `AND COMPLETE` safer during complex disaster recoveries?**  
   *Answer:* Leaving off `AND COMPLETE` / `AND STOP` keeps the database in `DB working` state after applying available logs. You can inspect `QUERY STATUS` to confirm the exact `Last committed transaction` timestamp reached and supply any missing logs via `OVERFLOW LOG PATH`. Once `COMPLETE` is issued, the recovery branch closes permanently and no additional pre-recovery logs can ever be applied without starting `RESTORE` over from scratch.

2. **What is the Minimum Recovery Time (MRT) rule for Point-in-Time (PIT) rollforward?**  
   *Answer:* When restoring an online backup, the database pages within the image were read asynchronously while transactions ran. Therefore, you cannot roll forward to a timestamp earlier than the completion timestamp of that online backup (`MRT`). To recover to an earlier timestamp, you must restore an older backup taken *before* the desired PIT.

3. **What does the `NORETRIEVE` keyword prevent during a clone or staging rollforward?**  
   *Answer:* `NORETRIEVE` tells Db2 **not** to fetch archived logs from the configured `LOGARCHMETH1`/`LOGARCHMETH2` destination, restricting rollforward exclusively to the logs manually staged in `OVERFLOW LOG PATH`. This prevents a cloned QA restore from accidentally pulling newer production logs or contending with production archive storage.

---

## 10. Look It Up Later

### Rollforward Quick Reference:
- [ ] Check status anytime: `db2 "ROLLFORWARD DB <DB> QUERY STATUS"`.
- [ ] Rollforward (keep open for more logs): `ROLLFORWARD DB <DB> TO END OF LOGS OVERFLOW LOG PATH ('<dir>')`.
- [ ] Rollforward PIT (UTC): `ROLLFORWARD DB <DB> TO 2026-12-10-14.30.00.000000 USING UTC OVERFLOW LOG PATH ('<dir>') NORETRIEVE`.
- [ ] Rollforward to end of online backup: `ROLLFORWARD DB <DB> TO END OF BACKUP OVERFLOW LOG PATH ('<dir>') NORETRIEVE`.
- [ ] Finalize recovery (irreversible): `ROLLFORWARD DB <DB> COMPLETE` (or append `AND COMPLETE`).

### Related Lessons:
- [F-01: Circular/Archive Logging, Log Chains, and Log-Full Diagnosis](F-01-circular-archive-logging-chains-log-full.md)
- [F-05: Full and Redirected Restore to Alternate Targets](F-05-full-redirected-restore-alternate-targets.md)
- [F-08: Tablespace Backup and Recovery (MRT)](F-08-tablespace-backup-recovery-mrt.md)
- [F-09: Recovery Failure Drills, Decision Trees, and Measured RTO](F-09-recovery-failure-drills-decision-trees-rto.md)

### Authoritative References:
- [IBM Documentation: ROLLFORWARD DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-rollforward-command)
- [IBM Documentation: Backing up and restoring Db2 databases](https://www.ibm.com/docs/en/db2/12.1?topic=backup-backing-up-restoring-db2)
