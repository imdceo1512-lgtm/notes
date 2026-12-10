# F-05: Full and Redirected Restore, Alternate Targets, Path Changes, and Post-Restore Validation

```
Lesson ID: F-05
Domain: 06-logging-backup-recovery
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: In-place overwrite (`REPLACE EXISTING`), alternate DB (`INTO NEWDB`), automatic storage relocation (`ON /newpath DBPATH ON ...`), and `REDIRECT GENERATE SCRIPT`.
  - AIX / Windows: Identical `RESTORE DATABASE` and `REDIRECT GENERATE SCRIPT` syntax; Windows path syntax (`D:\...`). Remember: cross-endianness binary restore (AIX <-> Linux x86-64) is NOT supported!
  - DPF / pureScale: In DPF, redirected restore scripts must be edited and executed per partition (`DBPART000`, `DBPART001`); in pureScale, shared GPFS paths apply cluster-wide.
Required Authority: SYSADM or SYSCTRL (to restore existing DB); SYSADM/SYSCTRL/DBADM/SYSMAINT on existing DB.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Restore a full Db2 backup image safely across three distinct target patterns—**1) In-place same-host overwrite**, **2) New database name / Automatic Storage path relocation (`ON ... DBPATH ON ... INTO NEWDB`)**, and **3) Full Redirected Restore (`REDIRECT GENERATE SCRIPT` -> `SET STOGROUP PATHS` / `SET TABLESPACE CONTAINERS` -> `RESTORE ... CONTINUE`)**—including extracting embedded logs (`LOGTARGET`) and post-restore validation.

**When to use:** Recovering a corrupted database in place, cloning production to QA/staging with different mount points, or migrating storage layouts during hardware refreshes on the same OS endianness.

**Safest first step:** Always verify the backup image first (`db2ckbkp -h <file>`), confirm target directories exist and are owned by `db2inst1`, and **never** overwrite an active database without double-checking `TAKEN AT` and target alias!

---

## 2. Learn the Concept

### Restore Target Modes & Redirected Restore Architecture

A Db2 backup image stores the **exact storage group paths, DMS container paths, and log paths** of the source database. If the target server has different directory paths (e.g., `/qa_data` instead of `/prod_data`), a plain `RESTORE` fails with `SQL1051N` or `SQL2563N` unless you relocate paths via `ON` / `DBPATH ON` or `REDIRECT`.

```mermaid
sequenceDiagram
    autonumber
    participant DBA as DBA / CLP
    participant Engine as Db2 Restore Engine
    participant Script as redir.clp (Generated Script)
    participant TargetDisk as New Storage / Logs (/qa_data, /qa_logs)

    DBA->>Engine: RESTORE DB LABDB FROM /bkp TAKEN AT ... REDIRECT GENERATE SCRIPT redir.clp
    Engine-->>Script: Writes exact STOGROUP / Container / NEWLOGPATH commands
    Note over DBA,Script: DBA edits paths in redir.clp (SET STOGROUP PATHS, INTO QADB)
    DBA->>Engine: db2 -tvf redir.clp (Runs RESTORE ... REDIRECT)
    Engine-->>Engine: Pauses in RESTORE_PENDING / Redirect State
    DBA->>Engine: SET STOGROUP PATHS FOR IBMSTOGROUP ON '/qa_data'
    DBA->>Engine: RESTORE DB LABDB CONTINUE
    Engine->>TargetDisk: Allocates new containers & restores pages
    Engine-->>DBA: DB20000I (Database enters ROLLFORWARD PENDING if online image)
```

### Critical Restore Concepts:
1. **In-Place (`REPLACE EXISTING`) vs. New Target (`INTO NEWDB`):**
   - Overwriting an existing database requires explicit confirmation (or `WITHOUT PROMPTING`) and forces all connections off first.
   - Restoring `INTO QADB` creates a brand-new database entry on the instance alongside `LABDB`—ideal for clones and rehearsals!
2. **`ON` + `DBPATH ON` vs. `REDIRECT GENERATE SCRIPT`:**
   - If *all* tablespaces use Automatic Storage (`IBMSTOGROUP`), `RESTORE DB LABDB ... ON '/qa_data' DBPATH ON '/qa_dbpath' INTO QADB` often relocates everything in one command without a redirect script!
   - If the database has **multiple Storage Groups**, custom DMS containers, or custom `NEWLOGPATH`, use **`REDIRECT GENERATE SCRIPT /tmp/redir.clp`**, edit the generated `SET STOGROUP PATHS` / `SET TABLESPACE CONTAINERS` / `NEWLOGPATH` statements cleanly, and execute `db2 -tvf /tmp/redir.clp`.
3. **`LOGTARGET` (Extracting Embedded Logs):** On an online backup taken with `INCLUDE LOGS`, passing `LOGTARGET /tmp/ext_logs` extracts the embedded `S*.LOG` files onto disk during restore so `ROLLFORWARD ... OVERFLOW LOG PATH (/tmp/ext_logs)` can replay them cleanly.
4. **Offline vs. Online Image Post-Restore State:**
   - **Offline Backup:** Restores cleanly; you can pass `WITHOUT ROLLING FORWARD` to open the database immediately.
   - **Online Backup:** Enters **`ROLLFORWARD PENDING`** (`SQL1117N`) automatically—you *must* run `ROLLFORWARD DATABASE` (`F-07`) before any user can connect!

---

## 3. Choose an Approach

| Target Scenario | Recommended Restore Command | Post-Restore State | Critical Precaution |
|---|---|---|---|
| **Same host, same paths, offline image** | `RESTORE DB LABDB FROM /db2bkp TAKEN AT <ts> WITHOUT ROLLING FORWARD WITHOUT PROMPTING` | Immediately connectable | Triple-check `<ts>`! Overwrites live DB |
| **Clone to new DB, single auto-storage path** | `RESTORE DB LABDB FROM /db2bkp TAKEN AT <ts> ON '/qa_data' DBPATH ON '/qa_dbpath' INTO QADB LOGTARGET /qa_extlogs` | `ROLLFORWARD PENDING` (if online) | Ensure `NEWLOGPATH /qa_log` if sharing host with `LABDB`! |
| **Different paths, multiple stogroups, or DMS** | `RESTORE DB LABDB ... REDIRECT GENERATE SCRIPT /tmp/redir.clp` -> edit -> `db2 -tvf /tmp/redir.clp` | `ROLLFORWARD PENDING` (if online) | Edit `NEWLOGPATH` & `LOGARCHMETH1` so clone doesn't overwrite Prod archives! |

---

## 4. Understand the Lifecycle

### Internal Restore Phases & State Transitions
```
[ Phase 1: Media Header Validation & Precheck ]
   - Run db2ckbkp -h <image> to verify DB name, endianness, release, and embedded logs.
   - Verify target directories exist and belong to db2inst1:db2iadm1 (df -h).
         │
         ▼
[ Phase 2: Target Allocation & Redirect Phase (Optional) ]
   - Restore reads image header (prompts SQL2539W if overwriting existing DB without WITHOUT PROMPTING).
   - If REDIRECT: pauses for SET STOGROUP PATHS / SET TABLESPACE CONTAINERS -> RESTORE ... CONTINUE.
         │
         ▼
[ Phase 3: Parallel Container Formatting & Page Restore ]
   - db2med reads image buffers; db2bm writes restored data/index/LOB pages to containers.
   - Monitor progress via LIST UTILITIES SHOW DETAIL / MON_GET_UTILITY(-2).
         │
         ▼
[ Phase 4: Log Extraction (LOGTARGET) & History Restore ]
   - Extracts embedded S*.LOG files to LOGTARGET directory (if specified).
   - Restores DB CFG & recovery history; places DB into ROLLFORWARD PENDING (if online).
         │
         ▼
[ Phase 5: Rollforward & Post-Restore Validation ]
   - Run ROLLFORWARD DB <target> TO END OF BACKUP/LOGS AND COMPLETE (Lesson F-07).
   - Isolate LOGARCHMETH1 & HADR_* on clones, connect, verify SYSCAT.TABLES & row counts.
```

---

## 5. Do the Work

### Branch 1: Clone Online Backup to New Database with `REDIRECT GENERATE SCRIPT`
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `SYSCTRL`

#### Step 1: Precheck Image & Target Directories
```bash
# 1. Inspect backup image timestamp and paths
db2ckbkp -h /db2bkp/LABDB.0.db2inst1.DBPART000.20261210100000.001

# 2. Create isolated directories for cloned database QADB
mkdir -p /qa_data /qa_dbpath /qa_logs /qa_extlogs
df -h /qa_data /qa_logs
```

#### Step 2: Scoped Execution — Generate & Run Redirected Restore Script
```bash
# 1. Generate redirect template script (does NOT alter any DB!)
db2 "RESTORE DATABASE LABDB FROM /db2bkp TAKEN AT 20261210100000 \
     ON '/qa_data' DBPATH ON '/qa_dbpath' \
     INTO QADB \
     LOGTARGET '/qa_extlogs' \
     NEWLOGPATH '/qa_logs' \
     REDIRECT GENERATE SCRIPT /tmp/redir_qadb.clp"
```

Review and customize `/tmp/redir_qadb.clp` (excerpt of generated script):
```sql
UPDATE COMMAND OPTIONS USING S ON Z ON QADB_NODE0000.out V ON;
SET CLIENT ATTACH_MEMBER  0;
SET CLIENT CONNECT_MEMBER 0;
RESTORE DATABASE LABDB
  FROM '/db2bkp'
  TAKEN AT 20261210100000
  ON '/qa_data'
  DBPATH ON '/qa_dbpath'
  INTO QADB
  LOGTARGET '/qa_extlogs'
  NEWLOGPATH '/qa_logs'
  REDIRECT
  WITHOUT PROMPTING;
SET STOGROUP PATHS FOR IBMSTOGROUP ON '/qa_data';
RESTORE DATABASE LABDB CONTINUE;
```

Execute the customized script:
```bash
db2 -tvf /tmp/redir_qadb.clp
```

#### Step 3: Expected Result
- `RESTORE DATABASE LABDB CONTINUE` finishes with `DB20000I The RESTORE DATABASE command completed successfully.`
- `QADB` is cataloged in `LIST DB DIRECTORY` and is in `ROLLFORWARD PENDING` state.

#### Step 4: Postcheck Verification — Complete Rollforward & Isolate Archive Path
```bash
# 1. Rollforward using extracted logs to make QADB consistent & connectable
db2 "ROLLFORWARD DATABASE QADB TO END OF LOGS AND COMPLETE OVERFLOW LOG PATH ('/qa_extlogs')"

# 2. CRITICAL CLONE SAFETY: Point QADB archive path away from Prod /db2arch!
db2 "UPDATE DB CFG FOR QADB USING LOGARCHMETH1 DISK:/qa_arch"

# 3. Connect and validate objects
db2 "CONNECT TO QADB"
db2 "SELECT COUNT(*) FROM app.orders"
db2 "LIST TABLESPACES SHOW DETAIL"
db2 "CONNECT RESET"
```

#### Step 5: Rollback / Abort Mid-Redirect Boundary
If a redirected restore fails or you edited the wrong paths *before* `CONTINUE` completed:
```bash
db2 "RESTORE DATABASE LABDB ABORT"
```

---

### Branch 2: In-Place Database Rename & Path Relocation (`db2relocatedb`)
*Use when:* Renaming an existing/cloned database (`DB_NAME`), moving `DB_PATH`, `STORAGE_PATH`, or `LOG_DIR` on disk (e.g., after VM/SAN cloning) **without** reading a backup image.
*Target:* Linux Shell (`db2inst1`, `SYSADM`)

```bash
# Precheck: Database must be cleanly deactivated with zero connections!
db2 "FORCE APPLICATIONS ALL"
db2 "DEACTIVATE DATABASE LABDB"
db2 "LIST ACTIVE DATABASES"   # Expect SQL1611W (no active databases)

# Create relocation configuration file (/tmp/relocate_qadb.cfg)
cat <<'EOF' > /tmp/relocate_qadb.cfg
DB_NAME=LABDB,QADB
DB_PATH=/db2dbpath,/qa_dbpath
INSTANCE=db2inst1,db2inst1
STORAGE_PATH=/db2data,/qa_data
LOG_DIR=/db2logs/NODE0000/LOGSTREAM0000/,/qa_logs/NODE0000/LOGSTREAM0000/
EOF

# Move/copy deactivated files to target paths (if changing paths), then run db2relocatedb:
db2relocatedb -f /tmp/relocate_qadb.cfg

# Postcheck: Verify new catalog entry and connection
db2 "LIST DB DIRECTORY"
db2 "CONNECT TO QADB"
db2 "CONNECT RESET"
```
- **Rollback / Escalation Boundary:** Keep a copy of the original `relocate.cfg` before moving directories; if `db2relocatedb` fails mid-validation before modifying control files, fix the path mismatch in `relocate.cfg` and re-run (never run `db2relocatedb` against an active database).

---

## 6. Worked Example

### Realistic Scenario: Recovering from `SQL1051N` Missing Path During Alternate-Host Restore
A DBA runs a direct restore onto a staging host where `/db2data_prod` does not exist.

```bash
[db2inst1@db2stage ~]$ db2 "RESTORE DATABASE LABDB FROM /stage_bkp TAKEN AT 20261210100000 INTO QADB"
SQL1051N  The path "/db2data" does not exist or is not valid.  SQLSTATE=57011

# Remediate cleanly using REDIRECT GENERATE SCRIPT + target path mapping:
[db2inst1@db2stage ~]$ mkdir -p /stage/data /stage/dbpath /stage/logs /stage/extlogs
[db2inst1@db2stage ~]$ db2 "RESTORE DATABASE LABDB FROM /stage_bkp TAKEN AT 20261210100000 ON '/stage/data' DBPATH ON '/stage/dbpath' INTO QADB LOGTARGET '/stage/extlogs' NEWLOGPATH '/stage/logs' REDIRECT GENERATE SCRIPT /tmp/redir_stage.clp"
DB20000I  The RESTORE DATABASE command completed successfully.

[db2inst1@db2stage ~]$ db2 -tvf /tmp/redir_stage.clp
...
RESTORE DATABASE LABDB CONTINUE
DB20000I  The RESTORE DATABASE command completed successfully.

[db2inst1@db2stage ~]$ db2 "ROLLFORWARD DATABASE QADB TO END OF LOGS AND COMPLETE OVERFLOW LOG PATH ('/stage/extlogs')"
                                 Rollforward Status
 Input database alias                   = QADB
 Rollforward status                     = not pending
DB20000I  The ROLLFORWARD command completed successfully.
```

**Interpretation:**
- `SQL1051N` flagged that the source database's `/db2data` mount was absent on `db2stage`.
- `REDIRECT GENERATE SCRIPT` mapped the storage group and active log paths cleanly to `/stage/*`, and `LOGTARGET` extracted the embedded online logs for `ROLLFORWARD`.

---

## 7. Diagnose Problems

### Issue 1: `SQL2563N` Tablespace Container Error Mid-Redirect
- **Symptom:** After running `SET STOGROUP PATHS` or `SET TABLESPACE CONTAINERS` and `RESTORE ... CONTINUE`, the restore aborts with `SQL2563N The restore process has encountered a problem with one or more containers`.
- **Evidence Collection:**
  ```bash
  db2diag -H 30m -level "Severe,Error"
  ls -ld /qa_data /qa_logs
  ```
- **Diagnostic Signature:** Target path contains leftover files from a previously failed `QADB`, wrong OS ownership (`root`), or a custom DMS container file size smaller than source pages.
- **Root Cause:** Target directory is non-empty, unreadable by `db2inst1`, or DMS container pages specified in `redir.clp` are smaller than the backup's allocated high-water pages.
- **Safe Correction:**
  1. Ensure `RESTORE DATABASE ... ABORT` clears the paused restore state.
  2. Clean leftover container subdirectories under `/qa_data` (carefully verify you are NOT inside a live DB directory!) and `chown db2inst1:db2iadm1 /qa_data`.
  3. Regenerate `redir.clp`, ensure container sizes match or exceed source sizes, and re-run `db2 -tvf`.
- **Recheck:** Verify `RESTORE ... CONTINUE` completes with `DB20000I`.
- **Unsafe Fix to Avoid:** Never run `RESTORE` into the exact same directory as an active database under a different alias without verifying unique `DBPATH` and `NEWLOGPATH`.

### Issue 2: Cloned Database Silently Writes Logs Into Production `/db2arch`!
- **Symptom:** After cloning `LABDB` into `QADB` on the same host (or shared NFS), `db2diag.log` shows archive collisions or missing production log sequences!
- **Evidence Collection:**
  ```bash
  db2 "GET DB CFG FOR QADB" | grep -i LOGARCHMETH1
  ```
- **Diagnostic Signature:** `QADB` inherited `LOGARCHMETH1 = DISK:/db2arch` directly from the `LABDB` backup image!
- **Root Cause:** `RESTORE DATABASE` restores the source `DB CFG` (including `LOGARCHMETH1`, `HADR_*`, and `LOGARCHMETH2`) into the cloned database!
- **Safe Correction:**
  1. Immediately after `ROLLFORWARD COMPLETE` (or before connecting users), reset `LOGARCHMETH1` and `HADR_*` on the clone:
     ```bash
     db2 "UPDATE DB CFG FOR QADB USING LOGARCHMETH1 DISK:/qa_arch HADR_LOCAL_HOST NULL HADR_REMOTE_HOST NULL"
     ```
- **Recheck:** Inspect `db2 "GET DB CFG FOR QADB"` to verify zero shared production paths or HADR hosts.
- **Unsafe Fix to Avoid:** Never activate a cloned production backup on a QA host before verifying `LOGARCHMETH1`, `LOGARCHMETH2`, `FAILARCHPATH`, and `HADR_*` parameters are isolated from production!

### Issue 3: `SQL2539W` Overwrite Warning Halts Unattended Scripts
- **Symptom:** An automated restore script overwriting an existing DB (`INTO LABDB REPLACE EXISTING`) hangs waiting for interactive `y/n` input on `SQL2539W` ("The specified name of the backup image to restore is the same as the name of the target database...").
- **Diagnostic Signature:** Script omits `WITHOUT PROMPTING` or `REPLACE EXISTING`.
- **Safe Correction:** Only after verifying the target alias is explicitly the intended test/recovery target, pass `REPLACE EXISTING WITHOUT PROMPTING` in scripted restores.
- **Unsafe Fix to Avoid:** Never pass `WITHOUT PROMPTING` in a copy-paste template without first echoing and validating target `DB_NAME`!

---

## 8. Practice

### Guided Lab: Perform a Redirected Restore into an Isolated Clone (`CLONEDB`)

#### Lab Objectives:
1. Generate a redirect script from a backup image using `REDIRECT GENERATE SCRIPT`.
2. Inspect and customize storage group, `DBPATH`, `NEWLOGPATH`, and `LOGTARGET` settings.
3. Execute restore, rollforward, post-restore `LOGARCHMETH1` isolation, and cleanup.

#### Step-by-Step Procedure:
```bash
# 1. Identify latest backup timestamp
IMG=$(ls -t /tmp/lab_bkp/LABDB.0.*.001 | head -n 1)
TS=$(db2ckbkp -h "${IMG}" | awk -F'-- ' '/Timestamp/{gsub(/ /,"",$2); print $2}')
echo "Target Timestamp: ${TS}"

# 2. Prepare isolated clone directories
mkdir -p /tmp/clone_data /tmp/clone_dbpath /tmp/clone_logs /tmp/clone_extlogs /tmp/clone_arch

# 3. Safe Failure Drill: Start a redirected restore without CONTINUE and abort cleanly
db2 "RESTORE DATABASE LABDB FROM /tmp/lab_bkp TAKEN AT ${TS} ON '/tmp/clone_data' DBPATH ON '/tmp/clone_dbpath' INTO CLONEDB REDIRECT WITHOUT PROMPTING"
db2 "RESTORE DATABASE LABDB ABORT"
# Verify paused redirect clears cleanly before running the full generated script!

# 4. Generate redirect script
db2 "RESTORE DATABASE LABDB FROM /tmp/lab_bkp TAKEN AT ${TS} \
     ON '/tmp/clone_data' DBPATH ON '/tmp/clone_dbpath' \
     INTO CLONEDB LOGTARGET '/tmp/clone_extlogs' NEWLOGPATH '/tmp/clone_logs' \
     REDIRECT GENERATE SCRIPT /tmp/redir_clone.clp"

# 5. Execute restore script
db2 -tvf /tmp/redir_clone.clp

# 6. Rollforward and isolate archive path
db2 "ROLLFORWARD DATABASE CLONEDB TO END OF LOGS AND COMPLETE OVERFLOW LOG PATH ('/tmp/clone_extlogs') NORETRIEVE"
db2 "UPDATE DB CFG FOR CLONEDB USING LOGARCHMETH1 DISK:/tmp/clone_arch"

# 7. Validate and Cleanup / Reset clone
db2 "CONNECT TO CLONEDB"
db2 "LIST TABLESPACES"
db2 "CONNECT RESET"
db2 "DROP DATABASE CLONEDB"
rm -rf /tmp/clone_* /tmp/redir_clone.clp
unset IMG TS
db2 "TERMINATE"
```

**Expected Result:** Paused redirect aborts cleanly via `RESTORE ... ABORT`, `CLONEDB` restores cleanly to isolated directories via `redir_clone.clp`, rolls forward with `NORETRIEVE`, opens cleanly, and drops safely.

**Explanation:** `REDIRECT GENERATE SCRIPT` maps source storage groups and log paths to new target directories without risking live data, `LOGTARGET` extracts embedded logs from the `INCLUDE LOGS` image, and resetting `LOGARCHMETH1` prevents a same-host clone from archiving into production log paths.

---

## 9. Check Understanding

1. **Why is checking `LOGARCHMETH1` and `HADR_*` parameters mandatory immediately after restoring a production backup into a QA/clone database?**  
   *Answer:* `RESTORE DATABASE` restores the exact `DB CFG` from the source backup image. If left unchanged, the QA clone will try to archive logs into the production NFS/TSM path or attempt to pair with the production HADR standby/primary!

2. **When can you use `RESTORE DB ... ON '/newpath' DBPATH ON '/newdbpath'` without needing `REDIRECT GENERATE SCRIPT`?**  
   *Answer:* When the database uses a single default Automatic Storage group (`IBMSTOGROUP`) and has no custom DMS tablespaces or multiple storage groups. If multiple storage groups, DMS containers, or custom log paths need individual mapping, use `REDIRECT GENERATE SCRIPT`.

3. **How do you cleanly cancel a paused `RESTORE ... REDIRECT` session if you realize you specified the wrong target paths?**  
   *Answer:* Run `db2 "RESTORE DATABASE <source_db> ABORT"`, clean up any partial target directories, fix your script, and restart from the beginning.

---

## 10. Look It Up Later

### Full & Redirected Restore Quick Reference:
- [ ] Verify image first: `db2ckbkp -h <file>`.
- [ ] Simple overwrite (offline): `RESTORE DB <DB> FROM <dir> TAKEN AT <ts> WITHOUT ROLLING FORWARD WITHOUT PROMPTING`.
- [ ] Generate redirect script: `RESTORE DB <SRC> FROM <dir> TAKEN AT <ts> ON '<data>' DBPATH ON '<dbp>' INTO <TGT> LOGTARGET '<ext>' NEWLOGPATH '<logs>' REDIRECT GENERATE SCRIPT <file.clp>`.
- [ ] Run redirect script: `db2 -tvf <file.clp>`.
- [ ] Abort paused redirect: `db2 "RESTORE DB <SRC> ABORT"`.
- [ ] In-place DB rename/path relocation: `db2relocatedb -f <relocate.cfg>`.
- [ ] Isolate cloned DB CFG: `UPDATE DB CFG FOR <TGT> USING LOGARCHMETH1 DISK:<isolated_arch> HADR_LOCAL_HOST NULL HADR_REMOTE_HOST NULL`.

### Related Lessons:
- [F-04: Backup Execution, History, and `db2ckbkp`](F-04-backup-execution-progress-history-db2ckbkp.md)
- [F-06: Automatic/Manual Incremental and Delta Restore Chains](F-06-incremental-delta-restore-chains-db2ckrst.md)
- [F-07: Rollforward, End-of-Logs, PIT, and Missing Logs](F-07-rollforward-end-of-logs-pit-missing-logs.md)
- [I-04: Cross-Platform Migration (Endianness Rules)](../09-change-upgrades-migration-architecture/I-04-cross-platform-migration-endianness-reconciliation.md)

### Authoritative References:
- [IBM Documentation: RESTORE DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-restore-database)
- [IBM Documentation: Backing up and restoring Db2 databases](https://www.ibm.com/docs/en/db2/12.1?topic=backup-backing-up-restoring-db2)
- [IBM Documentation: `db2relocatedb` — Relocate database command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2relocatedb-relocate-database-command)
