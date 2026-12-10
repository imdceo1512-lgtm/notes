# F-02: RPO/RTO, Backup Design, Retention, Capacity, Encryption, and Restore Rehearsal

```
Lesson ID: F-02
Domain: 06-logging-backup-recovery
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: DB CFG retention parameters (`NUM_DB_BACKUPS`, `REC_HIS_RETENTN`, `AUTO_DEL_REC_OBJ`); backup encryption; cron/systemd rehearsal.
  - AIX / Windows: Identical DB CFG retention pruning logic and `LIST HISTORY` / `PRUNE HISTORY` commands.
  - DPF / pureScale: In DPF, retention and history pruning must be coordinated across all partitions (`db2_all`); in pureScale, shared recovery history file tracks all member backups/logs.
Required Authority: DBADM or SYSADM / SYSCTRL (DB CFG retention updates, `PRUNE HISTORY`, `BACKUP DATABASE`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Engineer a verifiable backup and retention strategy grounded in explicit business **RPO (Recovery Point Objective)** and **RTO (Recovery Time Objective)** targets, configuring automated Db2 recovery object pruning (`NUM_DB_BACKUPS`, `REC_HIS_RETENTN`, `AUTO_DEL_REC_OBJ`), storage capacity sizing, backup encryption, and periodic restore rehearsals.

**When to use:** Designing backup schedules for new production databases, preventing `/db2bkp` or `/db2arch` storage exhaustion from unpruned backups, hardening backup images at rest, or auditing DR compliance.

**Safest first step:** Inspect current backup retention policies and recovery history using `db2 "GET DB CFG FOR LABDB" | grep -iE "NUM_DB_BACKUPS|REC_HIS_RETENTN|AUTO_DEL_REC_OBJ"` and `db2 "LIST HISTORY BACKUP ALL FOR LABDB"`.

---

## 2. Learn the Concept

### RPO/RTO Engineering & Automated Retention Pruning

Backups and archive logs sit on a timeline. **RPO** measures how much recent data (time) you can afford to lose before recovery stops; **RTO** measures how long it takes to restore the backup image and replay archived logs back to service.

```mermaid
flowchart LR
    Full1["Sun 02:00 Full Backup\n(Base Image)"] --> Incr1["Mon-Sat 02:00 Incr/Delta"]
    Incr1 --> Logs["Continuous Archive Logs\n(Every N mins / ARCHIVE_LOG)"]
    Logs --> Incident["Crash / Logical Corruption\n(RPO Window)"]
    
    subgraph RecoveryTime["RTO Window (Elapsed Recovery Duration)"]
        R_Rest["1. Restore Full + Incr/Delta\n(Driven by Disk/Tape MB/s)"]
        R_Roll["2. Rollforward Logs\n(Driven by Log Volume & Parallelism)"]
        R_Val["3. App Smoke Test & Reopen"]
        R_Rest --> R_Roll --> R_Val
    end
```

### Critical Design Concepts:
1. **RPO Mechanics:** With archive logging (`LOGARCHMETH1`), RPO depends on how frequently active logs are archived (`LOGFILSIZ` + `ARCHIVE LOG` interval or `LOGARCHCOMPR1`). To achieve **sub-minute RPO** against storage loss, pair `LOGARCHMETH1` with HADR (`SYNC`/`NEARSYNC`) or periodic `ARCHIVE LOG` cron triggers (e.g. every 5–15 minutes) so partially filled logs are shipped off-host!
2. **RTO Mechanics:** RTO is dominated by **Restore Time** (`Database Size / Read-Write Throughput`) + **Rollforward Time** (`Log GB between last backup and crash / Replay Rate`). Taking weekly Full + daily Incremental/Delta backups shrinks **Rollforward Time** dramatically compared to replaying 6 days of logs!
3. **Retention Trio (`NUM_DB_BACKUPS`, `REC_HIS_RETENTN`, `AUTO_DEL_REC_OBJ`):**
   - `NUM_DB_BACKUPS`: Number of full database backups to keep in recovery history (e.g. `4`).
   - `REC_HIS_RETENTN`: Minimum number of days to retain recovery history entries (e.g. `30`).
   - `AUTO_DEL_REC_OBJ`: When `OFF` (default!), Db2 **only prunes metadata** from `db2rhist.asc` and leaves the massive physical `.001` backup files and `.LOG` archives sitting on disk forever! Setting **`AUTO_DEL_REC_OBJ ON`** tells Db2 to automatically delete expired physical backup images, load copies, and obsolete archive logs from disk whenever a new full backup finishes!

---

## 3. Choose an Approach

| Design Dimension | Recommended Production Choice | Antipattern | Operational Impact |
|---|---|---|---|
| **Backup Cadence** | Weekly Online Full + Daily Incremental/Delta | Monthly Full + 30 days of logs | 30 days of rollforward logs breaks RTO SLA during outages |
| **Pruning Strategy** | `NUM_DB_BACKUPS 4`, `REC_HIS_RETENTN 30`, `AUTO_DEL_REC_OBJ ON` | Manual `find ... -mtime +30 -delete` | OS `find -delete` can accidentally delete logs still needed by the oldest valid full backup! |
| **Backup Security** | Encrypted (`ENCRYPT` DB or `BACKUP ... ENCRYPT`) | Unencrypted images on shared NFS | Unencrypted backup files expose entire database if NAS/tape is breached |
| **Verification** | Scheduled automated **Restore Rehearsal** to isolated host | Relying solely on `DB20000I` backup exit code | Only a tested restore + rollforward proves the backup + log chain + keystore actually work |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Define RPO/RTO & Retention Policy ]
   - Set NUM_DB_BACKUPS, REC_HIS_RETENTN, and AUTO_DEL_REC_OBJ ON.
   - Size /db2bkp for >= (N+1) full backups + delta/incr growth; /db2arch for retention window.
         │
         ▼
[ Phase 2: Automated Backup & Off-Host Shipping ]
   - Run scheduled Full/Incr/Delta backups with COMPRESS (+ ENCRYPT).
   - Replicate /db2bkp and /db2arch to immutable off-host vault / S3 / tape.
         │
         ▼
[ Phase 3: Automatic History & Physical Object Pruning ]
   - On completion of each Full backup, Db2 evaluates NUM_DB_BACKUPS & REC_HIS_RETENTN.
   - Expired backup images and orphaned logs prior to oldest retained full are deleted.
         │
         ▼
[ Phase 4: Quarterly Restore Rehearsal ]
   - Restore latest chain into isolated sandbox host (INTO REHEARSEDB).
   - Measure actual elapsed RTO, run db2dart / row checks, and document evidence.
```

---

## 5. Do the Work

### Branch 1: Configure Automated Retention, Pruning, and Capacity Sizing
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `DBADM` or `SYSADM`

#### Step 1: Precheck Current Retention Settings & Recovery History
```bash
# Inspect retention parameters
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -iE "NUM_DB_BACKUPS|REC_HIS_RETENTN|AUTO_DEL_REC_OBJ"

# List recorded backups in recovery history file
db2 "LIST HISTORY BACKUP ALL FOR LABDB"
```

#### Step 2: Scoped Execution — Enable Safe Automatic Retention Pruning
```bash
# Retain at least 4 full backups and 30 days of history; auto-delete expired physical files
db2 "UPDATE DB CFG FOR LABDB USING \
     NUM_DB_BACKUPS 4 \
     REC_HIS_RETENTN 30 \
     AUTO_DEL_REC_OBJ ON IMMEDIATE"
```
*(Note: Db2 will never delete a backup or archive log that is still required to restore any retained backup within `NUM_DB_BACKUPS` / `REC_HIS_RETENTN`.)*

#### Step 3: Expected Result
- `UPDATE DB CFG` returns `DB20000I`.
- Next full backup automatically triggers safe pruning of entries older than both 4 backups AND 30 days.

#### Step 4: Postcheck Verification — Manual Prune & History Audit
```bash
# Verify updated parameters
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -iE "NUM_DB_BACKUPS|REC_HIS_RETENTN|AUTO_DEL_REC_OBJ"

# Optional manual prune up to a specific safe timestamp (e.g. 20261101000000) WITH FORCE:
# db2 "PRUNE HISTORY 20261101000000 AND DELETE"
```

#### Step 5: Rollback / Escalation Boundary
If you need to temporarily halt automatic deletion (e.g. during a compliance legal hold):
```bash
db2 "UPDATE DB CFG FOR LABDB USING AUTO_DEL_REC_OBJ OFF IMMEDIATE"
```

---

## 6. Worked Example

### Realistic Scenario: Capacity & Retention Calculation for a 500 GB OLTP Database
We size `/db2bkp` and `/db2arch` for `LABDB` (500 GB raw data, 40% compression ratio -> ~200 GB compressed full backup, 15 GB/day archive logs, 20 GB/day delta growth).

```
Requirement:
- RPO: <= 15 minutes (LOGARCHMETH1 + 15-min ARCHIVE LOG cron)
- RTO: <= 2 hours (Weekly Online Full + Daily Delta)
- Retention: 2 weeks locally (NUM_DB_BACKUPS = 2, REC_HIS_RETENTN = 14, AUTO_DEL_REC_OBJ = ON)

Capacity Math:
- /db2bkp:
  - 2 Full Backups * 200 GB        = 400 GB
  - + 1 In-flight Full (N+1)       = 200 GB (needed while pruning runs AFTER new full completes!)
  - 12 Daily Deltas * 20 GB        = 240 GB
  - 20% Headroom                   = 168 GB
  -> Minimum /db2bkp Size          = ~1,008 GB (1 TB)

- /db2arch:
  - 14 Days * 15 GB/day            = 210 GB
  - + 7 Days overlap before prune  = 105 GB
  - 25% Spike Headroom (REORG/LOAD)=  80 GB
  -> Minimum /db2arch Size         = ~395 GB (400 GB)
```

**Interpretation:**
- Notice the **N+1 Full Backup rule**: `AUTO_DEL_REC_OBJ` only deletes the oldest full backup *after* the new full backup finishes successfully, so `/db2bkp` must always hold `(NUM_DB_BACKUPS + 1)` full images concurrently!

---

## 7. Diagnose Problems

### Issue 1: `/db2bkp` and `/db2arch` Grow Without Bound Despite `NUM_DB_BACKUPS = 2`
- **Symptom:** `LIST HISTORY BACKUP` only shows 2 recent backups, yet `/db2bkp` and `/db2arch` are 95% full of 6-month-old `.001` and `.LOG` files!
- **Evidence Collection:**
  ```bash
  db2 "GET DB CFG FOR LABDB" | grep -iE "NUM_DB_BACKUPS|REC_HIS_RETENTN|AUTO_DEL_REC_OBJ"
  ls -lt /db2bkp/
  ```
- **Diagnostic Signature:** `AUTO_DEL_REC_OBJ = OFF`.
- **Root Cause:** By default in Db2, `AUTO_DEL_REC_OBJ` is `OFF`. Pruning only removes metadata entries from the recovery history file (`db2rhist.asc`) and leaves physical backup files and archive logs on disk indefinitely.
- **Safe Correction:**
  1. Enable physical deletion:
     ```bash
     db2 "UPDATE DB CFG FOR LABDB USING AUTO_DEL_REC_OBJ ON IMMEDIATE"
     ```
  2. Manually prune safely up to a known good timestamp older than your retention window:
     ```bash
     db2 "PRUNE HISTORY 20261110000000 AND DELETE"
     ```
- **Recheck:** Inspect `ls -lt /db2bkp` and `df -h /db2bkp /db2arch`.
- **Unsafe Fix to Avoid:** Never run `PRUNE HISTORY ... WITH FORCE OPTION AND DELETE` carelessly on recent timestamps—`WITH FORCE OPTION` bypasses Db2's safety check and can delete logs required by your *only* remaining full backup!

### Issue 2: Restore Rehearsal Fails Due to Missing Encryption Keystore
- **Symptom:** A scheduled quarterly restore rehearsal onto an isolated sandbox host fails immediately with `SQL1728N` / keystore error.
- **Evidence Collection:**
  ```bash
  db2ckbkp -h /db2bkp/LABDB.0.*.001 | grep -i -E "Encrypt|Master"
  ```
- **Diagnostic Signature:** Backup image header shows `Encrypted: YES`, while the sandbox host lacks the source instance's `.p12` keystore and Master Key label.
- **Root Cause:** Backup encryption was enabled, but the DR/rehearsal runbook copied `.001` images without securely transferring or sharing the KMIP/PKCS#12 keystore custody.
- **Safe Correction:**
  1. Include encrypted keystore backup/KMIP access verification in every quarterly DR restore rehearsal.
  2. Validate that the target sandbox instance has `KEYSTORE_LOCATION` configured with the required Master Key label before running `RESTORE`.
- **Recheck:** Complete full rehearsal restore + `ROLLFORWARD` + row-count verification on sandbox host.
- **Unsafe Fix to Avoid:** Never disable backup encryption (`ENCRYPT`) on production off-host backups to simplify DR scripts—protect keystore custody properly instead.

---

## 8. Practice

### Guided Lab: Configure Retention Policy and Inspect History Entries

#### Lab Objectives:
1. Inspect current recovery history and retention parameters.
2. Enable `NUM_DB_BACKUPS`, `REC_HIS_RETENTN`, and `AUTO_DEL_REC_OBJ ON`.
3. Verify backup history timestamps and calculate N+1 capacity.

#### Step-by-Step Procedure:
```bash
# 1. Inspect current retention parameters
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -iE "NUM_DB_BACKUPS|REC_HIS_RETENTN|AUTO_DEL_REC_OBJ"

# 2. Configure automated retention and physical deletion
db2 "UPDATE DB CFG FOR LABDB USING NUM_DB_BACKUPS 3 REC_HIS_RETENTN 14 AUTO_DEL_REC_OBJ ON IMMEDIATE"

# 3. Inspect recovery history entries (Backups & Logs)
db2 "LIST HISTORY BACKUP ALL FOR LABDB"
db2 "LIST HISTORY ARCHIVE LOG ALL FOR LABDB" | tail -n 30

# 4. Verify database encryption/compression attributes in DB CFG
db2 "GET DB CFG FOR LABDB" | grep -iE "ENCROPTS|ENCRLIB|LOGARCHCOMPR1"

# 5. Safe Failure Drill: Run PRUNE HISTORY without WITH FORCE OPTION on a future/recent timestamp (without deleting)
db2 "PRUNE HISTORY 20990101000000"
# Observe Db2's safety behavior: without WITH FORCE OPTION, Db2 protects the active recovery chain and never deletes required logs/backups!

# 6. Cleanup / Reset (Restore original DB CFG retention values recorded in Step 1 if running on a shared lab DB)
# Example: db2 "UPDATE DB CFG FOR LABDB USING NUM_DB_BACKUPS <orig> REC_HIS_RETENTN <orig> AUTO_DEL_REC_OBJ <orig> IMMEDIATE"
db2 "TERMINATE"
```

**Expected Result:** Retention policy parameters report `3`, `14`, and `ON`, `LIST HISTORY` displays valid backup and archive log chains, and `PRUNE HISTORY` without `FORCE` protects the latest recovery chain.

**Explanation:** `AUTO_DEL_REC_OBJ ON` instructs Db2 to delete expired physical `.001` backup files and obsolete logs only *after* a newer full backup satisfies both `NUM_DB_BACKUPS` and `REC_HIS_RETENTN`, which is why backup mounts require `N+1` full-image capacity.

---

## 9. Check Understanding

1. **Why is `AUTO_DEL_REC_OBJ = ON` critical when relying on `NUM_DB_BACKUPS` and `REC_HIS_RETENTN` to manage disk space?**  
   *Answer:* When `AUTO_DEL_REC_OBJ` is `OFF` (the default), Db2 only removes metadata lines from the history file (`db2rhist.asc`) during pruning and leaves the physical backup images and archive logs untouched on disk, eventually causing `/db2bkp` and `/db2arch` to fill to 100%.

2. **Why must backup storage be sized for `NUM_DB_BACKUPS + 1` full images instead of just `NUM_DB_BACKUPS`?**  
   *Answer:* Db2 only prunes the oldest backup image *after* the newest full backup completes successfully. While the new full backup is being written, all `NUM_DB_BACKUPS` previous full images plus the new in-progress image must coexist simultaneously on disk.

3. **Why can't `db2 "BACKUP DATABASE LABDB ..."` exit code `0` alone guarantee your RTO/RPO SLA?**  
   *Answer:* A successful backup exit code does not prove that the archive log chain is unbroken, that the encryption keystore is accessible on your recovery host, that `RESTORE REDIRECT` paths fit target hardware, or that total restore + rollforward duration actually finishes inside your RTO window. Only periodic **restore rehearsals** prove recoverability.

---

## 10. Look It Up Later

### Retention & Rehearsal Quick Reference:
- [ ] Configure retention: `UPDATE DB CFG FOR <DB> USING NUM_DB_BACKUPS 4 REC_HIS_RETENTN 30 AUTO_DEL_REC_OBJ ON IMMEDIATE`.
- [ ] Inspect backup history: `db2 "LIST HISTORY BACKUP ALL FOR <DB>"`.
- [ ] Manual safe prune: `db2 "PRUNE HISTORY <YYYYMMDDHHMMSS> AND DELETE"`.
- [ ] Size `/db2bkp`: `(NUM_DB_BACKUPS + 1) * Compressed_Full + Incremental/Delta_Sum + 20%`.
- [ ] Rehearse restore quarterly into isolated host and record measured RTO.

### Related Lessons:
- [D-04: TLS, Certificates, Keystores, and Encryption](../04-security-connectivity/D-04-tls-certificates-keystores-native-backup-encryption.md)
- [F-01: Circular/Archive Logging, Log Chains, and Log-Full Diagnosis](F-01-circular-archive-logging-chains-log-full.md)
- [F-03: Backup Types and Command Selection](F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md)
- [F-09: Recovery Failure Drills, Decision Trees, and Measured RTO](F-09-recovery-failure-drills-decision-trees-rto.md)

### Authoritative References:
- [IBM Documentation: Backing up and restoring Db2 databases](https://www.ibm.com/docs/en/db2/12.1?topic=backup-backing-up-restoring-db2)
- [IBM Documentation: BACKUP DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-backup-database-command)
