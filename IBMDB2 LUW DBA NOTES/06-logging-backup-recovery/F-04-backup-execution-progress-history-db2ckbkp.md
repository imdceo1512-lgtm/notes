# F-04: Backup Execution, Progress, History, Image Verification, and Failure Handling

```
Lesson ID: F-04
Domain: 06-logging-backup-recovery
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: `UTIL_IMPACT_LIMIT` throttling, `PARALLELISM` & `BUFFERS`, `LIST UTILITIES SHOW DETAIL`, `MON_GET_UTILITY`, `db2ckbkp`, `db2adutl` (TSM).
  - AIX / Windows: Identical backup monitoring and `db2ckbkp` image validation syntax.
  - DPF / pureScale: In DPF, `db2ckbkp` checks per-partition backup files (`DBPART000`, `DBPART001`); `MON_GET_UTILITY(-2)` tracks progress across all members.
Required Authority: SYSADM, SYSCTRL, or SYSMAINT (backup execution/throttling); SYSMON (`LIST UTILITIES` / `MON_GET_UTILITY`); OS read access on image (`db2ckbkp`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Execute and tune backups safely under live workload using **`UTIL_IMPACT_LIMIT` / `UTIL_IMPACT_PRIORITY`**, monitor real-time byte progress via **`LIST UTILITIES SHOW DETAIL`** and **`MON_GET_UTILITY`**, verify image integrity and embedded logs offline with **`db2ckbkp`** (`-h`, `-l`, `-a`), inspect vendor/TSM images (`db2adutl`), and handle backup I/O or space failures cleanly.

**When to use:** Running production backups during business hours without starving OLTP I/O, tracking stuck or slow backup jobs, validating backup images before copying off-site or deleting source servers, or diagnosing `SQL2036N` / `SQL2059W`.

**Safest first step:** Always verify image integrity immediately after critical backups (or before a restore) using `db2ckbkp -h <backup_file>`—never trust a `.001` file by filename alone!

---

## 2. Learn the Concept

### Backup Execution Engine, Throttling & Image Verification

When `BACKUP DATABASE` runs, Db2 spawns buffer manipulator EDUs (`db2bm`) to read tablespace pages in parallel (`PARALLELISM`), compress them in memory (`UTIL_HEAP_SZ`), and pass buffers to media writer EDUs (`db2med`).

```mermaid
flowchart LR
    TS[("Tablespaces\n(Data / Index / LOB)")] -->|"PARALLELISM N\n(db2bm Readers)"| Buffers["Backup Buffers\n(BUFFERS x BUFFER_SIZE\nin UTIL_HEAP_SZ)"]
    Throttle["Adaptive Throttling\n(DBM: UTIL_IMPACT_LIMIT\n+ PRIORITY N)"] -.->|"Paces I/O when\nOLTP busy"| Buffers
    Buffers -->|"db2med Writers"| Image[("Backup Image (.001)\nHeader + Pages + Embedded Logs")]
    Image -->|"Offline Integrity Check"| CKBKP["db2ckbkp -h / -l / -a\nValidates Checksums & Headers"]
```

### Critical Operational Concepts:
1. **Adaptive Throttling (`UTIL_IMPACT_LIMIT` + `UTIL_IMPACT_PRIORITY`):**
   - `UTIL_IMPACT_LIMIT` (in `DBM CFG`, 1–100; default `100` = unthrottled) sets the maximum % performance impact throttled utilities may impose on OLTP queries.
   - A backup only throttles if invoked with **`UTIL_IMPACT_PRIORITY <1..100>`** (e.g. `UTIL_IMPACT_PRIORITY 50`)! You can adjust priority dynamically while the backup is running using `SET UTIL_IMPACT PRIORITY FOR <utility_id> TO 20`.
2. **`PARALLELISM` & `BUFFERS`:** By default, Db2 auto-tunes `PARALLELISM`, `BUFFERS`, and buffer size (`UTIL_HEAP_SZ`). Overriding to `PARALLELISM 4` speeds up multi-LUN SAN backups, while setting excessive `BUFFERS` without raising `UTIL_HEAP_SZ` triggers `SQL2009C`.
3. **`db2ckbkp` (Check Backup Tool):**
   - Reads the binary `.001` file directly on OS disk *without* touching any running database!
   - `-h`: Prints media header (DB name, release, timestamp, backup type, compression, encryption, log range).
   - `-l`: Lists embedded log files (`INCLUDE LOGS`).
   - Full page-by-page validation (default with no flags or `-a`): Reads every compressed/uncompressed page and verifies CRC checksums (`Image Verification Complete - successful`).

---

## 3. Choose an Approach

| Operational Need | Recommended Command / Setting | Why | Avoid |
|---|---|---|---|
| **Prevent OLTP I/O starvation during online backup** | `DBM: UTIL_IMPACT_LIMIT 20` + `BACKUP ... UTIL_IMPACT_PRIORITY 20` | Dynamically slows backup if OLTP latency rises | Running unthrottled `PARALLELISM 16` during peak trading hours |
| **Monitor live backup % & MB copied** | `MON_GET_UTILITY(-2)` or `LIST UTILITIES SHOW DETAIL` | Shows exact `UTILITY_ID`, bytes completed, and estimated remaining work | Guessing progress from `ls -lh` file growth alone |
| **Verify backup image before restoring** | `db2ckbkp /db2bkp/<image>.001` | Proves zero bit-rot/truncation and verifies exact `INCLUDE LOGS` range | Deleting old backups before checking the new image with `db2ckbkp` |
| **Query TSM/IBM Storage Protect backups** | `db2adutl QUERY DB LABDB` | Queries vendor media catalog directly | Only checking local `LIST HISTORY` (may drift from TSM server retention) |

---

## 4. Understand the Lifecycle

### Internal Backup Engine Phases (`db2bm` & `db2med`)
```
[ Phase 1: Initialization & Metadata Lock ]
   - Verify DB CFG prerequisites (LOGARCHMETH1 for online; TRACKMOD for incremental).
   - Record start timestamp & minimum recovery point (online backup).
         │
         ▼
[ Phase 2: Buffer Read & Compression (db2bm EDUs) ]
   - Read tablespace extents in parallel (PARALLELISM N) into UTIL_HEAP_SZ buffers.
   - Compress pages in RAM (if COMPRESS enabled).
         │
         ▼
[ Phase 3: Media Write (db2med EDUs) ]
   - Stream buffers to disk (.001), pipe, or vendor shared library (LOAD lib...so).
   - Monitor live MB/bytes via MON_GET_UTILITY(-2) or LIST UTILITIES SHOW DETAIL.
         │
         ▼
[ Phase 4: Log Inclusion (Online INCLUDE LOGS) & History Commit ]
   - Copy spanning active/archived S*.LOG files into the backup image trailer.
   - Write final image entry to recovery history (db2rhist.asc) & return timestamp.
   - Run db2ckbkp -h / full CRC verification -> Confirm "Image Verification Complete - successful".
```

---

## 5. Do the Work

### Branch 1: Execute Throttled Backup, Monitor Progress, and Verify with `db2ckbkp`
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` / `SYSMAINT`

#### Step 1: Precheck Destination Space and Utility Throttling Config
```bash
# Check free space on backup target
df -h /db2bkp

# Check DBM UTIL_IMPACT_LIMIT (set to 25% max impact if unconfigured)
db2 "GET DBM CFG" | grep -i UTIL_IMPACT_LIMIT
db2 "UPDATE DBM CFG USING UTIL_IMPACT_LIMIT 25 IMMEDIATE"
```

#### Step 2: Scoped Execution — Run Throttled Online Backup & Monitor from 2nd Session
```bash
# Session 1: Run throttled online backup
db2 "BACKUP DATABASE LABDB ONLINE TO /db2bkp COMPRESS UTIL_IMPACT_PRIORITY 25 INCLUDE LOGS"

# Session 2 (While running): Monitor live utility progress
db2 "LIST UTILITIES SHOW DETAIL"
db2 "SELECT UTILITY_ID, UTILITY_TYPE, UTILITY_STATE, \
            PROGRESS_COMPLETED_UNITS, PROGRESS_TOTAL_UNITS, \
            DEC(100.0 * PROGRESS_COMPLETED_UNITS / NULLIF(PROGRESS_TOTAL_UNITS, 0), 5, 2) AS PCT_DONE \
     FROM TABLE(MON_GET_UTILITY(-2))"
```

#### Step 3: Postcheck Verification — Check History & Run `db2ckbkp`
```bash
# 1. Verify entry in recovery history
db2 "LIST HISTORY BACKUP SINCE $(date +%Y%m%d) FOR LABDB"

# 2. Verify header, embedded logs, and full page checksums of the image
IMG=$(ls -t /db2bkp/LABDB.0.*.001 | head -n 1)
db2ckbkp -h -l "${IMG}"
db2ckbkp "${IMG}"
```

#### Step 4: Expected Result
- `db2ckbkp "${IMG}"` outputs: `Image Verification Complete - successful.`
- `-l` lists embedded `S*.LOG` filenames spanning the backup window.

#### Step 5: Rollback / Recovery Boundary
- **Live Throttling Adjustment:** If a running throttled backup still degrades OLTP latency, lower its priority dynamically without killing the job (`db2 "SET UTIL_IMPACT PRIORITY FOR <utility_id> TO 5"`), or cancel the utility's agent (`FORCE APPLICATION (<utility_handle>)`) only if an emergency P1 outage demands immediate I/O relief.
- **Failed or Unverified Images:** If a backup fails mid-flight (e.g. `SQL2036N` disk full) or fails `db2ckbkp` verification, immediately remove the incomplete `.001` file from `/db2bkp` (Db2 marks failed entries `F`/`X` in `LIST HISTORY`), never attempt to restore it, and fall back to the newest `db2ckbkp`-verified image before re-running a fresh backup.

---

## 6. Worked Example

### Realistic Scenario: Verifying Header, Embedded Logs, and Integrity with `db2ckbkp`
Before copying a production backup to DR, we validate the `.001` file using `db2ckbkp`.

```bash
[db2inst1@db2node01 ~]$ db2ckbkp -h -l /db2bkp/LABDB.0.db2inst1.DBPART000.20261210100000.001

=====================
MEDIA HEADER REACHED:
=====================
        Server Database Name           -- LABDB
        Server Database Alias          -- LABDB
        Client Database Alias          -- LABDB
        Timestamp                      -- 20261210100000
        Database Partition Number      -- 0
        Instance                       -- db2inst1
        Sequence Number                -- 1
        Database Member ID             -- 0
        Release ID                     -- 0x1600
        AL Version                     -- V:12 R:1 M:0 F:0 I:0 SB:0
        Backup Type                    -- Online Database
        Compression Mode               -- Compressed
        Backup Mode                    -- Online
        Includes Logs                  -- Yes

        Log Files Included:
        -------------------
        S0000010.LOG
        S0000011.LOG

Image Verification Complete - successful.
```

**Interpretation:**
- `Release ID 0x1600` / `V:12 R:1` confirms Db2 12.1 image format.
- `Backup Type: Online Database`, `Compression Mode: Compressed`, `Includes Logs: Yes` (`S0000010.LOG`–`S0000011.LOG`).
- `Image Verification Complete - successful.` confirms zero corruption across every page and checksum in the image.

---

## 7. Diagnose Problems

### Issue 1: `SQL2036N` Backup Path Inaccessible or Device Full
- **Symptom:** Backup aborts mid-run with `SQL2036N The path for the file, named pipe, or device "/db2bkp/..." is not valid` or `SQL2059W` media full.
- **Evidence Collection:**
  ```bash
  df -h /db2bkp
  ls -ld /db2bkp
  db2diag -H 30m -level "Severe,Error"
  ```
- **Diagnostic Signature:** `/db2bkp` hit `100%`, OR directory ownership belongs to `root` instead of `db2inst1:db2iadm1`.
- **Root Cause:** Target directory lacked write permissions for instance owner `db2inst1`, or expired backups filled `/db2bkp` before the new full completed.
- **Safe Correction:**
  1. Remove only the failed incomplete `.001` file from the aborted timestamp.
  2. Fix permissions (`chown db2inst1:db2iadm1 /db2bkp`) or prune obsolete backups (`PRUNE HISTORY ... AND DELETE`) / extend `/db2bkp`.
  3. Re-run `BACKUP DATABASE LABDB ...`.
- **Recheck:** Verify new backup finishes and passes `db2ckbkp`.
- **Unsafe Fix to Avoid:** Never run `chmod 777` on backup directories, and never keep/ignore a truncated `.001` file in `/db2bkp` (rename/remove failed partial files immediately).

### Issue 2: `SQL2009C` Insufficient Memory for Backup Buffers (`UTIL_HEAP_SZ`)
- **Symptom:** Parallel backup fails at start with `SQL2009C There is not enough memory available to run the utility. SQLSTATE=57011`.
- **Evidence Collection:**
  ```bash
  db2 "GET DB CFG FOR LABDB" | grep -i UTIL_HEAP_SZ
  ```
- **Diagnostic Signature:** `UTIL_HEAP_SZ` is fixed at a small value (e.g. `5000` 4KB pages = 20 MB) while `PARALLELISM 8` and `BUFFERS 16` request >64 MB.
- **Root Cause:** Utility heap memory cannot satisfy the requested buffer count/size.
- **Safe Correction:**
  1. Set `UTIL_HEAP_SZ` to `AUTOMATIC` (or increase sufficiently):
     ```bash
     db2 "UPDATE DB CFG FOR LABDB USING UTIL_HEAP_SZ AUTOMATIC IMMEDIATE"
     ```
  2. Or let Db2 auto-tune `BUFFERS` and `PARALLELISM` by omitting manual buffer overrides.
- **Recheck:** Re-run `BACKUP DATABASE` and monitor via `MON_GET_UTILITY(-2)`.
- **Unsafe Fix to Avoid:** Do not slash `PARALLELISM` to `1` on multi-TB databases when `UTIL_HEAP_SZ AUTOMATIC` cleanly solves buffer allocation.

### Issue 3: `SQL2062N` Vendor Media / TSM Shared Library Error During Backup
- **Symptom:** Vendor-targeted backup (`BACKUP DB LABDB ... LOAD /usr/.../libtdpdb264.so`) fails with `SQL2062N An error occurred while accessing media "...". Reason code: "<rc>"`.
- **Evidence Collection:**
  ```bash
  db2diag -H 30m -g "sqlcode:=-2062"
  db2adutl QUERY DB LABDB
  ```
- **Diagnostic Signature:** Vendor API return code (e.g. `rc=106`/`rc=406` TSM `dsm.opt` missing, expired password, or unreachable backup server).
- **Root Cause:** Vendor client config (`DSMI_CONFIG`, `DSMI_DIR`), expired node password, or SAN/network block to enterprise backup media server.
- **Safe Correction:** Verify `DSMI_*` environment variables in `db2inst1` session, test vendor client connectivity (`dsmc query session` / `db2adutl`), and fall back temporarily to local `/db2bkp` disk if vendor outage threatens archive retention!
- **Recheck:** Re-run `BACKUP ... LOAD ...` and confirm `db2adutl QUERY DB LABDB` lists the new timestamp.
- **Unsafe Fix to Avoid:** Never skip scheduled backups indefinitely waiting on a vendor server ticket—take compressed local disk backups to `/db2bkp` or secondary NFS in the interim.

---

## 8. Practice

### Guided Lab: Run Throttled Backup, Monitor `MON_GET_UTILITY`, and Validate with `db2ckbkp`

#### Lab Objectives:
1. Configure `UTIL_IMPACT_LIMIT` throttling.
2. Execute a compressed online backup with `UTIL_IMPACT_PRIORITY`.
3. Inspect the resulting image using `db2ckbkp -h -l` and full CRC validation.

#### Step-by-Step Procedure:
```bash
# 1. Set DBM throttling limit
db2 "UPDATE DBM CFG USING UTIL_IMPACT_LIMIT 30 IMMEDIATE"

# 2. Execute throttled compressed online backup
db2 "BACKUP DATABASE LABDB ONLINE TO /tmp/lab_bkp COMPRESS UTIL_IMPACT_PRIORITY 30 INCLUDE LOGS"

# 3. Inspect MON_GET_UTILITY (or run in parallel terminal during step 2)
db2 "SELECT UTILITY_ID, UTILITY_TYPE, UTILITY_STATE FROM TABLE(MON_GET_UTILITY(-2))"

# 4. Validate header, embedded logs, and full CRC integrity
LATEST_IMG=$(ls -t /tmp/lab_bkp/LABDB.0.*.001 | head -n 1)
db2ckbkp -h -l "${LATEST_IMG}"
db2ckbkp "${LATEST_IMG}"

# 5. Confirm recovery history entry
db2 "LIST HISTORY BACKUP ALL FOR LABDB" | tail -n 15

# 6. Safe Failure Drill: Create a 1 KB truncated copy and verify db2ckbkp catches corruption
head -c 1024 "${LATEST_IMG}" > /tmp/lab_bkp/corrupt_test.001
db2ckbkp /tmp/lab_bkp/corrupt_test.001
# Expect db2ckbkp to fail verification immediately on the truncated image!

# 7. Cleanup / Reset
rm -f /tmp/lab_bkp/corrupt_test.001
unset LATEST_IMG
db2 "UPDATE DBM CFG USING UTIL_IMPACT_LIMIT 100 IMMEDIATE"
db2 "TERMINATE"
```

**Expected Result:** `db2ckbkp` prints `Image Verification Complete - successful.` and lists embedded logs on the valid image, while immediately rejecting `corrupt_test.001`.

**Explanation:** `db2ckbkp -h -l` reads only the media header and embedded log list, whereas full `db2ckbkp` reads every page and CRC checksum to guarantee an image is not truncated or silently corrupted before relying on it for recovery.

---

## 9. Check Understanding

1. **If `UTIL_IMPACT_LIMIT` is set to `20` in `DBM CFG`, why might a `BACKUP DATABASE` command still run at 100% unthrottled speed?**  
   *Answer:* `UTIL_IMPACT_LIMIT` only governs utilities started *with throttling enabled* via the **`UTIL_IMPACT_PRIORITY <N>`** clause! A `BACKUP` (or `RUNSTATS`) run without `UTIL_IMPACT_PRIORITY` runs completely unthrottled regardless of `UTIL_IMPACT_LIMIT`.

2. **What is the difference between `db2ckbkp -h <file>` and `db2ckbkp <file>`?**  
   *Answer:* `db2ckbkp -h` reads only the media header metadata (timestamp, type, compression, DB release) in milliseconds. Running `db2ckbkp <file>` without `-h` performs a full page-by-page read and CRC verification across the entire image to prove zero silent disk corruption or truncation.

3. **How can you query live backup progress remotely over SQL without logging into the Linux server CLI?**  
   *Answer:* Query `SELECT * FROM TABLE(MON_GET_UTILITY(-2))` (which exposes `UTILITY_ID`, `UTILITY_STATE`, `PROGRESS_COMPLETED_UNITS`, and `PROGRESS_TOTAL_UNITS`), or check `SYSIBMADM.SNAPUTIL_PROGRESS`.

---

## 10. Look It Up Later

### Backup Execution & Verification Quick Reference:
- [ ] Throttle limit (`DBM CFG`): `UPDATE DBM CFG USING UTIL_IMPACT_LIMIT 25 IMMEDIATE`.
- [ ] Run throttled backup: `BACKUP DATABASE <DB> ONLINE TO <dir> COMPRESS UTIL_IMPACT_PRIORITY 25 INCLUDE LOGS`.
- [ ] Monitor CLI: `db2 "LIST UTILITIES SHOW DETAIL"`.
- [ ] Monitor SQL: `SELECT * FROM TABLE(MON_GET_UTILITY(-2))`.
- [ ] Dynamic reprioritize: `db2 "SET UTIL_IMPACT PRIORITY FOR <utility_id> TO 10"`.
- [ ] Verify image header + logs: `db2ckbkp -h -l <image_file>`.
- [ ] Full CRC verification: `db2ckbkp <image_file>`.

### Related Lessons:
- [F-02: RPO/RTO, Backup Design, Retention, and Rehearsal](F-02-rpo-rto-backup-design-retention-rehearsal.md)
- [F-03: Backup Types and Command Selection](F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md)
- [F-05: Full and Redirected Restore to Alternate Targets](F-05-full-redirected-restore-alternate-targets.md)

### Authoritative References:
- [IBM Documentation: db2ckbkp — Check backup command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2ckbkp-check-backup-command)
- [IBM Documentation: BACKUP DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-backup-database-command)
