# F-03: Backup Types and Command Selection

```
Lesson ID: F-03
Domain: 06-logging-backup-recovery
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Disk paths (`/db2bkp`), SAN snapshots (`SET WRITE SUSPEND`), vendor shared libraries (`LOAD /usr/lib/...`).
  - AIX / Windows: Identical `BACKUP DATABASE` syntax; Windows uses drive paths (`E:\db2bkp`) or vendor DLLs.
  - DPF / pureScale: In DPF, `BACKUP DB ... ON ALL DBPARTITIONNUMS` (or `db2_all`); in pureScale, single online backup captures shared GPFS data + logs across all active members.
Required Authority: SYSADM, SYSCTRL, or SYSMAINT.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Select and execute the right Db2 backup type for every operational scenario—**Offline Full**, **Online Full (`INCLUDE LOGS` / `EXCLUDE LOGS`)**, **Incremental** (cumulative since last Full), **Delta** (since last any backup), **Tablespace**, **`LOAD ... COPY YES`**, **SAN Storage Snapshot (`SET WRITE SUSPEND`)**, and **Vendor Media (`LOAD <lib>` / `TSM`)**—with distinct commands, prerequisites, and failure handling.

**When to use:** Scheduling daily/weekly backups, preparing pre-upgrade offline backups, protecting huge tablespaces independently, integrating SAN storage snapshots, or ensuring `LOAD` operations remain recoverable.

**Safest first step:** Verify `LOGARCHMETH1` (archive logging required for online/incremental/tablespace) and `TRACKMOD YES` (required for incremental/delta) in `DB CFG` before running non-offline backups.

---

## 2. Learn the Concept

### Comparing All 8 Db2 Backup Mechanisms

Not all backups work the same way. Choosing between Incremental and Delta changes restore chains; omitting `INCLUDE LOGS` on an online backup makes it unrecoverable without separate archive logs; and running `LOAD` without `COPY YES` breaks tablespace recoverability.

```mermaid
flowchart TD
    Root["Select Backup Method"]
    Root --> Off["1. Offline Full\nDB Closed; NO logs needed to restore;\nWorks on Circular or Archive"]
    Root --> Onl["2. Online Full\nRequires LOGARCHMETH1;\nINCLUDE LOGS embeds active logs"]
    Root --> Incr["3. Online Incremental\nRequires TRACKMOD YES;\nCumulative changes since last FULL"]
    Root --> Delta["4. Online Delta\nRequires TRACKMOD YES;\nChanges since last ANY backup"]
    Root --> Tbsp["5. Tablespace Backup\nRequires LOGARCHMETH1;\nProtects 1+ tablespaces online"]
    Root --> LoadCopy["6. LOAD ... COPY YES\nCaptures unlogged LOAD pages\nduring bulk load"]
    Root --> Snap["7. SAN Snapshot\nSET WRITE SUSPEND -> SAN Snap ->\nSET WRITE RESUME"]
    Root --> Vendor["8. Vendor Media\nLOAD /usr/lib64/lib... or TSM\nStreams direct to enterprise backup server"]
```

### Key Architectural Distinctions:
1. **Offline Full vs. Online Full (`INCLUDE LOGS`):**
   - **Offline Full:** Requires zero connections (`QUIESCE` / `DEACTIVATE`). Produces a consistent point-in-time snapshot that can be restored and opened *without* rollforward (`WITHOUT ROLLING FORWARD`). Mandatory after enabling `LOGARCHMETH1` or before `UPGRADE DATABASE`.
   - **Online Full:** Runs concurrently with live OLTP traffic (requires `LOGARCHMETH1`). Always add **`INCLUDE LOGS`** (default in modern Db2, explicit for clarity) so the backup image embeds the exact log files spanning the backup window, making the `.001` image self-contained for `TO END OF BACKUP` restore!
2. **Incremental vs. Delta (Requires `TRACKMOD YES`):**
   - **Incremental (`INCREMENTAL`):** Cumulative—backs up all pages modified since the **most recent Full backup**. Faster restore (needs only Full + latest Incremental), larger daily backup files.
   - **Delta (`INCREMENTAL DELTA`):** Differential—backs up only pages modified since the **most recent backup of ANY type** (Full, Incremental, or Delta). Smallest daily backup files, longer restore chain!
3. **`LOAD ... COPY YES`:** Because `LOAD` bypasses transaction logging, `COPY YES TO /db2bkp` saves a copy of the loaded pages so subsequent tablespace/database rollforward can replay the load cleanly.
4. **SAN Snapshot (`SET WRITE SUSPEND`):** Freezes all Db2 disk writes (`I/O suspended`) while bufferpools remain readable for seconds so a storage array can take an atomic hardware snapshot (`FLASHCOPY`), followed immediately by `SET WRITE RESUME`.

---

## 3. Choose an Approach

| Backup Type | Logging Prerequisite | `TRACKMOD` Needed? | DB Online? | Rollforward Required on Restore? | Best Suited For |
|---|---|---|---|---|---|
| **Offline Full** | Circular or Archive | No | **No** | Optional (`WITHOUT ROLLING FORWARD` allowed) | Pre-upgrade baseline, clearing `SQL1116N`, cold clones |
| **Online Full (`INCLUDE LOGS`)** | **Archive** (`LOGARCHMETH1`) | No | **Yes** | **Yes** (at least to end of backup logs) | Weekly full production baseline with zero downtime |
| **Online Incremental** | **Archive** | **`YES`** | **Yes** | **Yes** (Full + Incr + logs) | Mid-size DBs wanting fast restore (2 images max) |
| **Online Delta** | **Archive** | **`YES`** | **Yes** | **Yes** (Full + Incr + all Deltas) | Large DBs with tight nightly backup windows |
| **Tablespace Online** | **Archive** | No | **Yes** | **Yes** (at least to Minimum Recovery Time) | Multi-TB DBs isolating huge/hot tablespaces |
| **SAN Snapshot** | **Archive** (or cold) | No | **Yes** (brief write pause) | **Yes** (`RESTORE ... USE SNAPSHOT`) | Multi-TB DBs requiring <5 minute backup/restore RTO |

---

## 4. Understand the Lifecycle

```
[ Offline Full ]          QUIESCE/DEACTIVATE -> BACKUP DB -> Consistent image -> ACTIVATE DB
[ Online Full ]           Verify LOGARCHMETH1 -> BACKUP DB ONLINE INCLUDE LOGS -> Embeds logs -> History updated
[ Incr / Delta ]          Enable TRACKMOD YES -> Take Full Base -> Daily INCREMENTAL [DELTA]
[ Tablespace ]            Verify LOGARCHMETH1 -> BACKUP DB TABLESPACE (TS1) ONLINE
[ LOAD Copy ]             LOAD ... COPY YES TO /dir -> Writes load copy image -> Sets normal/check pending
[ SAN Snapshot ]          SET WRITE SUSPEND -> Storage Snapshot -> SET WRITE RESUME (keep <60s!)
[ Vendor Media ]          Configure vendor lib/opt -> BACKUP DB ONLINE LOAD /path/libvendor.so
```

---

## 5. Do the Work

### Precheck: Verify Archive Logging, `TRACKMOD`, and Target Space
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM`, `SYSCTRL`, or `SYSMAINT`
```bash
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -iE "LOGARCHMETH1|TRACKMOD|BACKUP_PENDING"
df -h /db2bkp
```

### Branch 1: Offline Full & Online Full (`INCLUDE LOGS` vs `EXCLUDE LOGS`)

```bash
# 1a. Offline Full Backup (Database must be deactivated / zero connections)
db2 "QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS"
db2 "UNQUIESCE DATABASE"
db2 "DEACTIVATE DATABASE LABDB"
db2 "BACKUP DATABASE LABDB TO /db2bkp COMPRESS"
db2 "ACTIVATE DATABASE LABDB"

# 1b. Online Full Backup (Self-contained with embedded spanning logs)
db2 "BACKUP DATABASE LABDB ONLINE TO /db2bkp COMPRESS INCLUDE LOGS"

# 1c. Online Full Backup EXCLUDE LOGS (Only when logs are separately archived to reliable vault/TSM)
db2 "BACKUP DATABASE LABDB ONLINE TO /db2bkp COMPRESS EXCLUDE LOGS"
```

---

### Branch 2: Incremental & Delta Backups (Requires `TRACKMOD YES` + Base Full)
```bash
# Precheck: Enable TRACKMOD YES (deferred; requires DB reactivation + new Full baseline!)
db2 "UPDATE DB CFG FOR LABDB USING TRACKMOD YES"
db2 "DEACTIVATE DATABASE LABDB"
db2 "ACTIVATE DATABASE LABDB"

# Mandatory Base Full after enabling TRACKMOD:
db2 "BACKUP DATABASE LABDB ONLINE TO /db2bkp COMPRESS INCLUDE LOGS"

# Day 1..N Cumulative Incremental (since last Full):
db2 "BACKUP DATABASE LABDB ONLINE INCREMENTAL TO /db2bkp COMPRESS INCLUDE LOGS"

# Day 1..N Non-Cumulative Delta (since last Full/Incr/Delta):
db2 "BACKUP DATABASE LABDB ONLINE INCREMENTAL DELTA TO /db2bkp COMPRESS INCLUDE LOGS"
```

---

### Branch 3: Tablespace Backup, `LOAD COPY`, SAN Snapshot, and Vendor Media
```bash
# 3a. Online Tablespace Backup (single or multiple tablespaces)
db2 "BACKUP DATABASE LABDB TABLESPACE (USERSPACE1) ONLINE TO /db2bkp COMPRESS INCLUDE LOGS"

# 3b. LOAD with COPY YES (keeps tablespace recoverable in archive mode)
db2 "LOAD FROM /tmp/orders.ixf OF IXF INSERT INTO app.orders COPY YES TO /db2bkp/load_copy"

# 3c. SAN Storage Snapshot (MUST run SET WRITE RESUME immediately after array snap!)
db2 "CONNECT TO LABDB"
db2 "SET WRITE SUSPEND FOR DATABASE"
# ---> Trigger storage array snapshot / LVM / ZFS snapshot here <---
db2 "SET WRITE RESUME FOR DATABASE"
db2 "CONNECT RESET"

# 3c-post (On cloned/DR target host after mounting snapshot): Initialize snapshot/mirror clone
# Choose AS SNAPSHOT (keeps clone in rollforward-pending if logs needed) or AS MIRROR (for split-mirror recovery)
db2inidb LABDB AS SNAPSHOT
# Or on an HADR standby initialized from split-mirror snapshot: db2inidb LABDB AS STANDBY

# 3d. Vendor Media Backup (e.g. IBM Storage Protect / NetBackup / Rubrik shared library)
db2 "BACKUP DATABASE LABDB ONLINE LOAD /usr/tivoli/tsm/tdp_db2/libtdpdb264.so OPEN 4 SESSIONS OPTIONS '@tsm.opt' INCLUDE LOGS"
```

#### Rollback / Recovery Boundary
- **SAN Snapshot Failure (`SET WRITE SUSPEND`):** If the storage snapshot command fails or aborts after `SET WRITE SUSPEND FOR DATABASE`, **immediately** run `db2 "SET WRITE RESUME FOR DATABASE"` (ideally via a shell `trap ... EXIT`) so client writes do not stay frozen indefinitely.
- **Aborted Backup Image:** If an online, incremental, or tablespace backup fails mid-flight (e.g., disk full), delete the incomplete `.001` file from `/db2bkp`—never attempt to restore a partial backup image—and verify `TRACKMOD` / `LOGARCHMETH1` before retrying.
- **Parameter Revert:** If `TRACKMOD YES` must be reverted in a test environment, run `UPDATE DB CFG FOR LABDB USING TRACKMOD NO` followed by `DEACTIVATE`/`ACTIVATE`.

---

## 6. Worked Example

### Realistic Scenario: Running a Weekly Full + Mid-Week Incremental + Daily Delta Schedule
We execute three distinct backups on `LABDB` and verify each image type in `LIST HISTORY BACKUP`.

```bash
[db2inst1@db2node01 ~]$ db2 "BACKUP DATABASE LABDB ONLINE TO /db2bkp COMPRESS INCLUDE LOGS"
Backup successful. The timestamp for this backup image is : 20261210100000

[db2inst1@db2node01 ~]$ db2 "BACKUP DATABASE LABDB ONLINE INCREMENTAL TO /db2bkp COMPRESS INCLUDE LOGS"
Backup successful. The timestamp for this backup image is : 20261210120000

[db2inst1@db2node01 ~]$ db2 "BACKUP DATABASE LABDB ONLINE INCREMENTAL DELTA TO /db2bkp COMPRESS INCLUDE LOGS"
Backup successful. The timestamp for this backup image is : 20261210140000

[db2inst1@db2node01 ~]$ db2 "LIST HISTORY BACKUP SINCE 20261210 FOR LABDB"
 Op Obj Timestamp+Sequence Type Dev Earliest Log Current Log  Backup ID
 -- --- ------------------ ---- --- ------------ ------------ --------------
  B  D  20261210100000001   N    D  S0000010.LOG S0000011.LOG
  B  D  20261210120000001   I    D  S0000012.LOG S0000012.LOG
  B  D  20261210140000001   E    D  S0000013.LOG S0000013.LOG
```

**Interpretation:**
- `Op = B`, `Obj = D` (Database).
- `Type` column distinguishes every branch clearly: **`N`** = Online Full (`10:00`), **`I`** = Online Incremental (`12:00`), **`E`** = Online Delta (`14:00`)! (Offline Full shows **`F`**; Tablespace shows `Obj = P`).

---

## 7. Diagnose Problems

### Issue 1: `SQL2413N` Online Backup Rejected Under Circular Logging
- **Symptom:** Running `BACKUP DATABASE LABDB ONLINE TO /db2bkp` fails immediately with `SQL2413N Online backup is not allowed because the database is not recoverable or a backup pending condition is in effect. SQLSTATE=57019`.
- **Evidence Collection:**
  ```bash
  db2 "GET DB CFG FOR LABDB" | grep -iE "LOGARCHMETH|BACKUP_PENDING"
  ```
- **Diagnostic Signature:** `LOGARCHMETH1 = OFF`, or `BACKUP_PENDING = YES`.
- **Root Cause:** Online backups require transaction log archiving to replay changes occurring while pages are read asynchronously. Circular logging cannot support online backups.
- **Safe Correction:**
  1. Set `LOGARCHMETH1 DISK:/db2arch`, reactivate, and run one **offline** full backup first (`SQL1116N`).
  2. Subsequent backups can run `ONLINE`.
- **Recheck:** Run `db2 "BACKUP DATABASE LABDB ONLINE TO /db2bkp COMPRESS INCLUDE LOGS"`.
- **Unsafe Fix to Avoid:** Do not attempt to bypass online backup errors by running `cp` on `/db2data` files while Db2 is online—copying live container files without `SET WRITE SUSPEND` yields a torn, corrupt image!

### Issue 2: `SQL2426N` Incremental / Delta Backup Fails (`TRACKMOD` Not Enabled)
- **Symptom:** Running `BACKUP DATABASE LABDB ONLINE INCREMENTAL TO /db2bkp` fails with `SQL2426N Incremental backup is not allowed because tracking of modified pages is not enabled. SQLSTATE=57019`.
- **Evidence Collection:**
  ```bash
  db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -i TRACKMOD
  ```
- **Diagnostic Signature:** `Track modified pages (TRACKMOD) = NO` (or `Current Value = NO`, `Delayed Value = YES`).
- **Root Cause:** `TRACKMOD` is `NO`, or was updated without reactivating the database and taking a new Full baseline backup.
- **Safe Correction:**
  1. `db2 "UPDATE DB CFG FOR LABDB USING TRACKMOD YES"`.
  2. `DEACTIVATE DATABASE LABDB && ACTIVATE DATABASE LABDB`.
  3. Take a **Full** backup (`ONLINE` or `OFFLINE`) to initialize the dirty-page tracking bitmaps.
- **Recheck:** Run `BACKUP DATABASE LABDB ONLINE INCREMENTAL DELTA TO /db2bkp`.
- **Unsafe Fix to Avoid:** Never assume enabling `TRACKMOD` allows an incremental immediately; Db2 requires a fresh Full backup *after* `TRACKMOD` activates.

### Issue 3: Database Hung Because `SET WRITE RESUME` Was Forgotten After SAN Snapshot
- **Symptom:** After a storage snapshot script runs, all client writes hang forever while reads still work!
- **Evidence Collection:**
  ```bash
  db2pd -db LABDB -dbcfg | grep -i SUSPEND
  db2diag -H 30m -g "WRITE SUSPEND"
  ```
- **Diagnostic Signature:** Database is in `WRITE SUSPEND` state (`SQL1552N` if another backup/write utility runs).
- **Root Cause:** Snapshot script failed or exited before calling `SET WRITE RESUME FOR DATABASE`.
- **Safe Correction:**
  1. Connect and resume writes immediately:
     ```bash
     db2 "CONNECT TO LABDB"
     db2 "SET WRITE RESUME FOR DATABASE"
     ```
- **Recheck:** Test an `INSERT` / `COMMIT` and confirm writes complete.
- **Unsafe Fix to Avoid:** Always wrap `SET WRITE SUSPEND` in a shell `trap ... EXIT` so `SET WRITE RESUME` runs even if the storage CLI fails!

---

## 8. Practice

### Guided Lab: Execute Full, Incremental, Delta, and Tablespace Backups

#### Lab Objectives:
1. Enable `TRACKMOD YES` and establish a baseline Full online backup.
2. Insert synthetic changes and run an Incremental, a Delta, and a Tablespace backup.
3. Inspect distinct type codes (`N`, `I`, `E`, `P`) in `LIST HISTORY BACKUP`.

#### Step-by-Step Procedure:
```bash
# 1. Safe Failure Drill (if TRACKMOD is currently NO): Attempt incremental backup to observe SQL2426N
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -i TRACKMOD
# If TRACKMOD = NO, running the next command cleanly fails with SQL2426N:
# db2 "BACKUP DATABASE LABDB ONLINE INCREMENTAL TO /tmp/lab_bkp"

# 2. Verify archive logging and enable TRACKMOD YES
db2 "UPDATE DB CFG FOR LABDB USING TRACKMOD YES"
db2 "FORCE APPLICATIONS ALL"
db2 "DEACTIVATE DATABASE LABDB"
db2 "ACTIVATE DATABASE LABDB"

# 3. Take Online Full baseline
db2 "BACKUP DATABASE LABDB ONLINE TO /tmp/lab_bkp COMPRESS INCLUDE LOGS"

# 4. Modify data and run Online Incremental
db2 "CONNECT TO LABDB"
db2 "CREATE TABLE app.bkp_test (id INT)"
db2 "INSERT INTO app.bkp_test VALUES (1)"
db2 "CONNECT RESET"
db2 "BACKUP DATABASE LABDB ONLINE INCREMENTAL TO /tmp/lab_bkp COMPRESS INCLUDE LOGS"

# 5. Modify more data and run Online Delta
db2 "CONNECT TO LABDB"
db2 "INSERT INTO app.bkp_test VALUES (2)"
db2 "CONNECT RESET"
db2 "BACKUP DATABASE LABDB ONLINE INCREMENTAL DELTA TO /tmp/lab_bkp COMPRESS INCLUDE LOGS"

# 6. Run Online Tablespace Backup
db2 "BACKUP DATABASE LABDB TABLESPACE (USERSPACE1) ONLINE TO /tmp/lab_bkp COMPRESS INCLUDE LOGS"

# 7. Inspect history types (N, I, E, and Obj=P)
db2 "LIST HISTORY BACKUP ALL FOR LABDB"

# 8. Cleanup / Reset
db2 "CONNECT TO LABDB"
db2 "DROP TABLE app.bkp_test"
db2 "CONNECT RESET"
db2 "TERMINATE"
# Keep /tmp/lab_bkp images if proceeding directly to Labs F-04..F-09; otherwise remove with: rm -rf /tmp/lab_bkp
```

**Expected Result:** Four distinct backup images appear in `/tmp/lab_bkp`, tagged `N` (Online Full), `I` (Incremental), `E` (Delta), and `Obj=P` (Tablespace).

**Explanation:** `TRACKMOD YES` activates page-modification bitmaps after reactivation and a Full baseline backup (`SQL2426N` otherwise), allowing `INCREMENTAL` (`I`) to capture cumulative changes since the last Full and `INCREMENTAL DELTA` (`E`) to capture changes since the last backup of any type.

---

## 9. Check Understanding

1. **What is the exact difference between an `INCREMENTAL` backup and an `INCREMENTAL DELTA` backup?**  
   *Answer:* An **`INCREMENTAL`** backup is cumulative: it backs up every page modified since the last **Full** backup. An **`INCREMENTAL DELTA`** backup backs up only pages modified since the last backup of **any type** (Full, Incremental, or Delta). Incremental backups grow larger over the week but restore in just 2 steps (Full + latest Incremental); Delta backups stay small but require replaying the entire chain of deltas during restore.

2. **Why should `INCLUDE LOGS` always be specified on `BACKUP DATABASE ... ONLINE`?**  
   *Answer:* During an online backup, pages are copied concurrently while transactions modify data. To recover the database to a consistent state, `ROLLFORWARD` must replay at least the transaction logs active during the backup window. `INCLUDE LOGS` embeds those spanning log files directly inside the `.001` backup image so the image is self-contained even if the external archive directory has issues.

3. **Which two `DB CFG` parameters are prerequisites for running an Online Incremental Delta backup?**  
   *Answer:* `LOGARCHMETH1` must be set to an archive destination (not `OFF`), and `TRACKMOD` must be `YES` (followed by reactivation and an initial Full backup).

---

## 10. Look It Up Later

### Backup Selection Quick Reference:
- [ ] Offline Full: `db2 "BACKUP DATABASE <DB> TO <path> COMPRESS"`.
- [ ] Online Full: `db2 "BACKUP DATABASE <DB> ONLINE TO <path> COMPRESS INCLUDE LOGS"`.
- [ ] Online Incremental: `db2 "BACKUP DATABASE <DB> ONLINE INCREMENTAL TO <path> COMPRESS INCLUDE LOGS"`.
- [ ] Online Delta: `db2 "BACKUP DATABASE <DB> ONLINE INCREMENTAL DELTA TO <path> COMPRESS INCLUDE LOGS"`.
- [ ] Online Tablespace: `db2 "BACKUP DATABASE <DB> TABLESPACE (<TS>) ONLINE TO <path> COMPRESS INCLUDE LOGS"`.
- [ ] Snapshot Freeze/Resume: `SET WRITE SUSPEND FOR DATABASE` -> Snap -> `SET WRITE RESUME FOR DATABASE`.
- [ ] Initialize Mounted Snapshot Clone: `db2inidb <DB> AS SNAPSHOT | MIRROR | STANDBY`.
- [ ] History type codes: `F`=Offline Full, `N`=Online Full, `I`=Incremental, `E`=Delta, `Obj=P`=Tablespace.

### Related Lessons:
- [F-01: Circular/Archive Logging, Log Chains, and Log-Full Diagnosis](F-01-circular-archive-logging-chains-log-full.md)
- [F-04: Backup Execution, Progress, History, and `db2ckbkp`](F-04-backup-execution-progress-history-db2ckbkp.md)
- [F-06: Automatic/Manual Incremental and Delta Restore Chains](F-06-incremental-delta-restore-chains-db2ckrst.md)
- [F-08: Tablespace Backup and Recovery (MRT)](F-08-tablespace-backup-recovery-mrt.md)

### Authoritative References:
- [IBM Documentation: BACKUP DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-backup-database-command)
- [IBM Documentation: Backing up and restoring Db2 databases](https://www.ibm.com/docs/en/db2/12.1?topic=backup-backing-up-restoring-db2)
- [IBM Documentation: `db2inidb` — Initialize a mirrored database command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2inidb-initialize-mirrored-database-command)
