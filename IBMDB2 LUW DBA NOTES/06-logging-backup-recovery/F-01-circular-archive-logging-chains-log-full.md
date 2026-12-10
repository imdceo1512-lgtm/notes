# F-01: Circular/Archive Logging, Log Paths, Sizing, Log Chains, and Log-Full Diagnosis

```
Lesson ID: F-01
Domain: 06-logging-backup-recovery
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Dedicated XFS mount for active logs (/db2log) and separate mount for archive logs (/db2arch).
  - AIX / Windows: Identical LOGARCHMETH1/2, LOGPRIMARY, LOGSECOND, NEWLOGPATH, and MIRRORLOGPATH DB CFG parameters.
  - DPF / pureScale: Each DPF partition / pureScale member maintains its own independent active log stream and archive log path (`NODE0000` / `C0000000` chains).
Required Authority: SYSADM, SYSCTRL, or DBADM (to update logging DB CFG); SYSADM/SYSCTRL for mandatory offline backup when switching to archive mode.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Configure transaction logging (`LOGPRIMARY`, `LOGSECOND`, `LOGFILSIZ`, `NEWLOGPATH`, `MIRRORLOGPATH`, `FAILARCHPATH`), transition safely from **Circular Logging** (`LOGARCHMETH1=OFF`) to **Archive Logging** (`DISK:/db2arch`), understand **Log Chains**, and diagnose/resolve **`SQL0964C` (Transaction log full)** without crashing the database.

**When to use:** Provisioning recoverable production databases, enabling online backups and point-in-time recovery, relocating log directories off slow disks, or resolving `SQL0964C` / `SQL1116N` errors.

**Safest first step:** Inspect current logging settings and live log utilization via `db2 get db cfg for LABDB show detail | grep -i LOG` and `SELECT * FROM TABLE(MON_GET_TRANSACTION_LOG(-2))` before modifying log sizing or forcing applications.

---

## 2. Learn the Concept

### Circular vs. Archive Logging & Log Chains

Every change to data or index pages is recorded sequentially in Db2 transaction logs (`S0000000.LOG`, `S0000001.LOG`, ...) before the change hits tablespace files (Write-Ahead Logging).

```mermaid
flowchart TD
    subgraph Circular["Circular Logging (LOGARCHMETH1 = OFF)"]
        C_Active["Fixed Ring of Primary Logs\n(S0000000 -> S0000001 -> S0000002 -> Reuse S0000000)"]
        C_Limit["Crash Recovery ONLY\nNO Online Backups! NO Point-in-Time Recovery!"]
    end

    subgraph Archive["Archive Logging (LOGARCHMETH1 = DISK:/db2arch)"]
        A_Active["Active Log Path (/db2log)\nLOGPRIMARY + LOGSECOND"]
        A_Arch["Archive Daemon (db2logmgr)\nCopies Closed Logs -> /db2arch/db2inst1/LABDB/NODE0000/C0000000/"]
        A_Fail["FAILARCHPATH (Safety Valve if /db2arch Full)"]
        A_Mirror["MIRRORLOGPATH (Hardware Mirror for Active Logs)"]
        A_Active -->|"Log Full & Closed"| A_Arch
        A_Active -.->|"Archive Error"| A_Fail
        A_Active <-->|"Synchronous Dual Write"| A_Mirror
    end
```

### Critical Architectural Concepts:
1. **Circular vs. Archive Logging:**
   - **Circular (`LOGARCHMETH1=OFF`):** Default after `CREATE DATABASE`. Reuses log files in a ring once transactions commit and dirty pages flush to disk. Supports **only offline backups** and crash recovery.
   - **Archive (`LOGARCHMETH1=DISK:/path` or `VENDOR:`/`TSM`):** Retains closed logs permanently in an archive directory. Mandatory prerequisite for **online backups, incremental/delta backups, HADR, and point-in-time rollforward recovery**.
   - **Backup Pending Gate (`SQL1116N`):** The moment you switch `LOGARCHMETH1` from `OFF` to `DISK:...` and reactivate, Db2 places the database in **BACKUP PENDING** (`SQL1116N`) until you take an offline full backup!
2. **Primary vs. Secondary Logs (`LOGPRIMARY`, `LOGSECOND`, `LOGFILSIZ`):**
   - `LOGPRIMARY`: Pre-allocated active log files kept ready on `/db2log` (e.g., `20` files × `LOGFILSIZ 16384` [64 MB each] = 1.28 GB).
   - `LOGSECOND`: On-demand overflow log files allocated only during bursts. Setting `LOGSECOND = -1` enables **infinite active logging** (relies on archive retrieval for rollbacks—use cautiously, as rolling back a massive uncommitted job becomes very slow!).
3. **Log Chains (`C0000000`, `C0000001`, ...):** A Log Chain identifies a unique contiguous recovery timeline. Whenever you perform a point-in-time rollforward or `RESTORE ... REPLACE EXISTING` and `ROLLFORWARD STOP`, Db2 increments the chain (`C0000000` -> `C0000001`) so new `S0000010.LOG` files never overwrite old recovery branches!

---

## 3. Choose an Approach

| Logging Parameter / Option | Production Recommendation | Antipattern | Operational Rationale |
|---|---|---|---|
| **`LOGARCHMETH1`** | `DISK:/db2arch` (or `VENDOR:` / `TSM`) | `OFF` (Circular) | Production databases require online backups and PIT recovery |
| **`LOGARCHMETH2`** | Secondary off-host / NFS archive path | Unset | Dual-archiving ensures a single archive disk failure cannot break PIT recovery |
| **`FAILARCHPATH`** | Separate local emergency directory | Unset | Prevents active log disk exhaustion (`SQL0964C`) if primary archive target goes offline |
| **`MIRRORLOGPATH`** | Dedicated secondary physical LUN | Unset or same LUN as `NEWLOGPATH` | Protects against single-disk corruption of an active transaction log |
| **`LOGSECOND`** | `10` to `40` (bounded safety buffer) | `-1` (Infinite) in OLTP | `-1` lets a runaway uncommitted query run for hours, causing huge rollback times |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Configure Archive & Safety Paths ]
   - Create /db2log, /db2arch, /db2failarch owned by db2inst1:db2iadm1.
   - Update DB CFG: LOGARCHMETH1, FAILARCHPATH, LOGPRIMARY, LOGSECOND, LOGFILSIZ.
         │
         ▼
[ Phase 2: Reactivate & Clear Backup Pending ]
   - DEACTIVATE DATABASE LABDB -> ACTIVATE DATABASE LABDB (places DB in BACKUP PENDING).
   - Execute mandatory offline backup: BACKUP DATABASE LABDB TO /db2bkp COMPRESS.
         │
         ▼
[ Phase 3: Active Logging & Archiving ]
   - db2loggw writes sequential records to active log S0000000.LOG.
   - When full, db2logmgr asynchronously copies S0000000.LOG to /db2arch/.../C0000000/.
   - Active log slot is renamed/reused ONLY after oldest uncommitted transaction clears it.
         │
         ▼
[ Phase 4: Log-Full Triage (If SQL0964C Occurs) ]
   - Check MON_GET_TRANSACTION_LOG for APPLID_HOLDING_OLDEST_XACT and archive status.
   - Remediate root cause (force blocker or free archive mount), never delete active logs!
```

---

## 5. Do the Work

### Branch 1: Enable Archive Logging, Size Logs, and Clear Backup Pending
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `SYSCTRL`

#### Step 1: Precheck Current Logging Mode & Filesystems
```bash
# Inspect current log settings
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -iE "LOGARCHMETH|LOGPRIMARY|LOGSECOND|LOGFILSIZ|PATH TO LOG"

# Verify directories exist and belong to db2inst1
mkdir -p /db2arch /db2failarch /db2bkp
ls -ld /db2arch /db2failarch /db2bkp
```

#### Step 2: Scoped Execution — Update Logging Parameters & Reactivate
```bash
# 1. Configure archive logging, failover path, and log sizing (e.g., 16384 * 4KB = 64 MB per log)
#    Also tune LOGBUFSZ (in-memory log buffer), PAGE_AGE_TRGT_MCR (recovery checkpoint target),
#    MAX_LOG / NUM_LOG_SPAN (kill single runaway transaction before it fills all logs!), and BLOCKNONLOGGED YES!
db2 "UPDATE DB CFG FOR LABDB USING \
     LOGARCHMETH1 DISK:/db2arch \
     FAILARCHPATH /db2failarch \
     LOGFILSIZ 16384 \
     LOGPRIMARY 15 \
     LOGSECOND 15 \
     LOGBUFSZ 2048 \
     PAGE_AGE_TRGT_MCR 120 \
     MAX_LOG 80 \
     NUM_LOG_SPAN 12 \
     BLOCKNONLOGGED YES"

# 2. Recycle database activation so deferred log size/archive parameters take effect
db2 "FORCE APPLICATIONS ALL"
db2 "DEACTIVATE DATABASE LABDB"
```

#### Step 3: Mandatory Offline Backup to Clear `BACKUP_PENDING`
```bash
# Attempting CONNECT/ACTIVATE now returns SQL1116N (Backup Pending)
# Take mandatory offline full backup:
db2 "BACKUP DATABASE LABDB TO /db2bkp COMPRESS"
db2 "ACTIVATE DATABASE LABDB"
```

#### Step 4: Postcheck Verification
```bash
# Verify archive mode, active log chain, and zero pending flags
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -iE "BACKUP_PENDING|LOGARCHMETH1|LOGPRIMARY|LOGFILSIZ"
db2pd -db LABDB -logs
```

#### Step 5: Rollback / Safe Change Boundary
If you need to relocate active logs (`NEWLOGPATH`):
```bash
db2 "UPDATE DB CFG FOR LABDB USING NEWLOGPATH /db2log_new"
# Takes effect on next DEACTIVATE/ACTIVATE (moves logs cleanly at startup)
```
*(If a lab/dev database must revert to circular logging, run `UPDATE DB CFG FOR LABDB USING LOGARCHMETH1 OFF` followed by `DEACTIVATE`/`ACTIVATE`; never do this on recoverable production databases, and never manually `rm` active `S*.LOG` files from `/db2log`.)*

---

## 6. Worked Example

### Realistic Scenario: Diagnosing and Clearing `SQL0964C` (Transaction Log Full)
Applications receive `SQL0964C The transaction log for the database is full`. We diagnose why log space ran out.

```bash
[db2inst1@db2node01 ~]$ db2 "SELECT TOTAL_LOG_USED/1048576 AS USED_MB, TOTAL_LOG_AVAILABLE/1048576 AS AVAIL_MB, SEC_LOGS_ALLOCATED, APPLID_HOLDING_OLDEST_XACT FROM TABLE(MON_GET_TRANSACTION_LOG(-2))"

USED_MB              AVAIL_MB             SEC_LOGS_ALLOCATED   APPLID_HOLDING_OLDEST_XACT
-------------------- -------------------- -------------------- --------------------------
                1915                    5                   15                        307

# Check if log archiving is healthy or failing in db2diag.log:
[db2inst1@db2node01 ~]$ db2 "SELECT LOG_ARCHIVE_STATUS, LOG_ARCHIVE_FAIL_COUNT FROM TABLE(MON_GET_TRANSACTION_LOG(-2))"
# Also check archive directory free space:
[db2inst1@db2node01 ~]$ df -h /db2arch
Filesystem                 Size  Used Avail Use% Mounted on
/dev/mapper/vg_db2-lv_arch  50G   12G   38G  24% /db2arch  <-- Archive disk is healthy!

# Inspect AppHandle 307 holding oldest transaction:
[db2inst1@db2node01 ~]$ db2 "SELECT APPLICATION_HANDLE, APPLICATION_NAME, UOW_START_TIME, UOW_LOG_SPACE_USED/1048576 AS UOW_MB FROM TABLE(MON_GET_UNIT_OF_WORK(307, -2)) U JOIN TABLE(MON_GET_CONNECTION(307, -2)) C USING (APPLICATION_HANDLE)"
# Shows idle developer SQL session open for 4 hours uncommitted!

[db2inst1@db2node01 ~]$ db2 "FORCE APPLICATION (307)"
DB20000I  The FORCE APPLICATION command completed successfully.
```

**Interpretation:**
- `SEC_LOGS_ALLOCATED = 15` matched `LOGSECOND = 15` (all primary and secondary logs were exhausted).
- Checking `/db2arch` proved log archiving was *not* stuck—instead, `APPLID_HOLDING_OLDEST_XACT = 307` had pinned the oldest active log file for 4 hours.
- Forcing handle `307` immediately freed the pinned log chain for archiving and reuse.

---

## 7. Diagnose Problems

### Issue 1: `SQL1116N` Database Connection Rejected (`Backup Pending` State)
- **Symptom:** After configuring `LOGARCHMETH1 = DISK:/db2arch` and reactivating, clients fail with `SQL1116N A connection to or activation of database "LABDB" cannot be made because of BACKUP PENDING. SQLSTATE=57019`.
- **Evidence Collection:**
  ```bash
  db2 "GET DB CFG FOR LABDB" | grep -i "Backup pending"
  ```
- **Diagnostic Signature:** `Backup pending = YES`.
- **Root Cause:** Switching from circular (`OFF`) to archive logging invalidates recoverability until a baseline offline full backup is taken on the new archive log chain.
- **Safe Correction:**
  1. Execute an offline full backup (no connections allowed yet):
     ```bash
     db2 "BACKUP DATABASE LABDB TO /db2bkp COMPRESS"
     ```
- **Recheck:** `Backup pending` resets to `NO`, and `db2 "ACTIVATE DATABASE LABDB"` succeeds.
- **Unsafe Fix to Avoid:** Never revert `LOGARCHMETH1` back to `OFF` on a production database just to bypass taking the baseline backup—you lose online backup and PIT recovery capability!

### Issue 2: `SQL0964C` Caused by Archive Destination Full (`/db2arch` 100%)
- **Symptom:** `MON_GET_TRANSACTION_LOG` shows zero long-running `UOW_LOG_SPACE_USED`, yet `TOTAL_LOG_USED` keeps climbing until `SQL0964C`.
- **Evidence Collection:**
  ```bash
  df -h /db2arch /db2failarch
  db2diag -H 1h -g "MESSAGE:=SQLP_DISK_FULL"
  ```
- **Diagnostic Signature:** `/db2arch` is `100%`, and `db2diag.log` shows `sqlpgarl` failing to archive closed log files (`ZRC=0x86100026`).
- **Root Cause:** Because Db2 cannot safely delete/reuse an active log file on `/db2log` until `db2logmgr` confirms it has been archived to `/db2arch`, active logs accumulate on `/db2log` until `LOGPRIMARY + LOGSECOND` fills up.
- **Safe Correction:**
  1. **Prune old archived logs ONLY via `PRUNE HISTORY ... AND DELETE`** (after verifying backups cover older chains) OR extend `/db2arch` LVM volume (`lvextend` + `xfs_growfs`).
  2. Db2 automatically retries archiving within minutes (`ARCHRETRYDELAY`, default 20s) and reclaims active log space.
- **Recheck:** Watch `ls /db2arch/...` and `MON_GET_TRANSACTION_LOG` until `TOTAL_LOG_USED` drops.
- **Unsafe Fix to Avoid:** **NEVER** run `rm` inside `/db2log` (the active log directory `NODE0000/LOGSTREAM0000/`)! Deleting an active `S*.LOG` file corrupts the live database and breaks crash recovery!

---

## 8. Practice

### Guided Lab: Configure Archive Logging, Inspect Log Chains, and Simulate `SQL0964C`

#### Lab Objectives:
1. Verify current logging mode and `LOGPRIMARY`/`LOGSECOND`/`LOGFILSIZ`.
2. Switch `LABDB` to archive logging (`DISK:/db2arch`) and clear `BACKUP PENDING`.
3. Inspect `db2pd -logs` to verify the active `S*.LOG` file and `C0000000` chain.

#### Step-by-Step Procedure:
```bash
# 1. Prepare directories
mkdir -p /tmp/lab_arch /tmp/lab_failarch /tmp/lab_bkp

# 2. Configure archive logging on LABDB
db2 "UPDATE DB CFG FOR LABDB USING LOGARCHMETH1 DISK:/tmp/lab_arch FAILARCHPATH /tmp/lab_failarch"
db2 "FORCE APPLICATIONS ALL"
db2 "DEACTIVATE DATABASE LABDB"

# 3. Safe Failure Drill: Attempt ACTIVATE before taking baseline offline backup (SQL1116N)
db2 "ACTIVATE DATABASE LABDB"
# Expect SQL1116N (BACKUP PENDING) because LOGARCHMETH1 changed from OFF to DISK!

# 4. Take mandatory baseline offline backup to clear SQL1116N
db2 "BACKUP DATABASE LABDB TO /tmp/lab_bkp COMPRESS"
db2 "ACTIVATE DATABASE LABDB"

# 5. Inspect active log stream and archive chain
db2pd -db LABDB -logs
db2 "SELECT TOTAL_LOG_USED, TOTAL_LOG_AVAILABLE, APPLID_HOLDING_OLDEST_XACT FROM TABLE(MON_GET_TRANSACTION_LOG(-2))"

# 6. Trigger manual log switch to observe archive file creation
db2 "CONNECT TO LABDB"
db2 "ARCHIVE LOG FOR DATABASE LABDB"
db2 "CONNECT RESET"
ls -laR /tmp/lab_arch/

# 7. Cleanup / Reset
# Keep /tmp/lab_bkp and archive mode active if continuing directly to Labs F-03..F-09;
# otherwise point LOGARCHMETH1 to permanent storage (or OFF in disposable lab), reactivate, then remove /tmp/lab_*:
# db2 "UPDATE DB CFG FOR LABDB USING LOGARCHMETH1 OFF FAILARCHPATH OFF"
# db2 "DEACTIVATE DATABASE LABDB" && db2 "ACTIVATE DATABASE LABDB"
# rm -rf /tmp/lab_arch /tmp/lab_failarch /tmp/lab_bkp
db2 "TERMINATE"
```

**Expected Result:** `ACTIVATE` before backup hits `SQL1116N`, offline backup clears `BACKUP PENDING`, and `ARCHIVE LOG` forces immediate closure and archiving of `S0000000.LOG` into `/tmp/lab_arch/.../C0000000/`.

**Explanation:** Transitioning from circular (`OFF`) to archive logging requires a baseline offline full backup before the database can open (`SQL1116N`), ensuring future archived logs in chain `C0000000` have a recoverable starting image.

---

## 9. Check Understanding

1. **Why does Db2 put a database into `BACKUP PENDING` (`SQL1116N`) immediately after switching `LOGARCHMETH1` from `OFF` to `DISK:/db2arch`?**  
   *Answer:* Circular logs cannot be rolled forward after a restore, and no recoverable backup exists prior to enabling archive logging. Taking an initial offline full backup establishes the baseline recovery image from which future archived logs (`C0000000`) can roll forward.

2. **Why is deleting an active `S0000012.LOG` file in `NEWLOGPATH` (`/db2log`) catastrophic, and what happens if `/db2arch` fills up instead?**  
   *Answer:* Active logs contain uncommitted transaction undo records and un-flushed committed redo records. Deleting an active log crashes the engine and makes crash recovery impossible (corrupting the database). If `/db2arch` fills up, Db2 refuses to overwrite unarchived active logs until you extend `/db2arch` or safely prune obsolete historical archives covered by newer full backups.

3. **What is the operational risk of setting `LOGSECOND = -1` (infinite active logging) in an OLTP database?**  
   *Answer:* While `LOGSECOND = -1` prevents `SQL0964C` for long transactions by archiving and reusing log slots dynamically, if a bug leaves a huge transaction open for hours and then rolls back (or crashes), Db2 must retrieve and replay gigabytes of archived logs from disk—causing minutes or hours of rollback/crash-recovery outage.

---

## 10. Look It Up Later

### Logging & Log-Full Quick Reference:
- [ ] Check log config: `db2 "GET DB CFG FOR <DB> SHOW DETAIL" | grep -i LOG`.
- [ ] Enable archive logging: `UPDATE DB CFG FOR <DB> USING LOGARCHMETH1 DISK:/db2arch FAILARCHPATH /db2failarch` -> `BACKUP DB <DB> TO /db2bkp`.
- [ ] Check live log usage & blocker: `SELECT * FROM TABLE(MON_GET_TRANSACTION_LOG(-2))`.
- [ ] Inspect log files & chain: `db2pd -db <DB> -logs`.
- [ ] Force manual log switch: `db2 "ARCHIVE LOG FOR DATABASE <DB>"`.
- [ ] Never delete files from active log path (`/db2log`)!

### Related Lessons:
- [E-04: Connections, Applications, Agents, and Long-Running Work](../05-monitoring-diagnostics/E-04-connections-applications-uow-long-running.md)
- [F-02: RPO/RTO, Backup Design, Retention, and Rehearsal](F-02-rpo-rto-backup-design-retention-rehearsal.md)
- [F-07: Rollforward, End-of-Logs, PIT, and Missing Logs](F-07-rollforward-end-of-logs-pit-missing-logs.md)

### Authoritative References:
- [IBM Documentation: logarchmeth1 — Primary log archive method configuration parameter](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-logarchmeth1-primary-log-archive-method-configuration-parameter)
- [IBM Documentation: Backing up and restoring Db2 databases](https://www.ibm.com/docs/en/db2/12.1?topic=backup-backing-up-restoring-db2)
