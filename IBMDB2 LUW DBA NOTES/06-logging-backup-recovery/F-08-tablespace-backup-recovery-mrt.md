# F-08: Tablespace Backup and Recovery, Online/Offline Behavior, and Consistency Checks

```
Lesson ID: F-08
Domain: 06-logging-backup-recovery
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical `BACKUP DB ... TABLESPACE (...)`, `RESTORE DB ... TABLESPACE (...) ONLINE`, `ROLLFORWARD ... TABLESPACE (...)`, and `RESTORE ... REBUILD`.
  - DPF / pureScale: In DPF, tablespaces across partitioned groups must be rolled forward together if tables span partitions; in pureScale, online tablespace recovery works seamlessly across active cluster members.
Required Authority: SYSADM, SYSCTRL, or SYSMAINT.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Back up, restore, and roll forward **individual tablespaces** online (`TABLESPACE (ts1) ONLINE`) without taking the rest of the database offline, enforce Db2's **Minimum Recovery Time (MRT)** and **multi-tablespace dependency rules** (data/index/LOB splits), and utilize **`REBUILD WITH TABLESPACE`** when rebuilding a database from tablespace-level backups.

**When to use:** Isolated media corruption on a single tablespace/container, targeted recovery of one application module on a multi-TB database while other schemas remain live, or staggered tablespace backup schedules for massive tablespaces.

**Safest first step:** Query `SYSCAT.TABLES` to verify whether any table in the target tablespace splits its **Data (`TBSPACEID`)**, **Indexes (`INDEX_TBSPACE`)**, or **LOB/Long data (`LONG_TBSPACE`)** into separate tablespaces—if split, all paired tablespaces **must** be restored/rolled forward together!

---

## 2. Learn the Concept

### Tablespace Recovery Rules: Dependencies & Minimum Recovery Time

Restoring a single tablespace while the database (`SYSCATSPACE` and other user tablespaces) stays online creates a strict consistency boundary: `SYSCATSPACE` holds the *current* schema definition of tables in `USERSPACE1`.

```mermaid
flowchart TD
    subgraph Dependencies["1. Check Paired Tablespace Dependencies"]
        T["Table: APP.ORDERS"]
        TS_Data["Data TBSP: TS_DATA"]
        TS_Idx["Index TBSP: TS_INDEX"]
        TS_Lob["LOB TBSP: TS_LOB"]
        T --- TS_Data
        T --- TS_Idx
        T --- TS_Lob
        NoteDep["All 3 tablespaces MUST be\nrestored & rolled forward together!"]
    end

    subgraph MRTRule["2. Minimum Recovery Time (MRT) Rule"]
        Catalog["SYSCATSPACE is at Time T_now (Live!)"]
        DDL["DDL / REORG / LOAD on TS_DATA at T_ddl"]
        MRT["Minimum Recovery Time = T_ddl"]
        RestoreTS["Restore TS_DATA from Backup (T_bkp < T_ddl)"]
        RollTS["Must Rollforward >= MRT\n(ONLINE requires TO END OF LOGS!)"]
    end
```

### Critical Architectural Rules:
1. **Online vs. Offline Tablespace Recovery:**
   - **Online Tablespace Restore + Rollforward (`ONLINE`):** Other tablespaces (`SYSCATSPACE`, `TS_OTHER`) stay completely open for live users! **Crucial rule:** An **online** tablespace rollforward **must roll forward `TO END OF LOGS`** (you cannot do Point-in-Time rollforward on a single tablespace while the rest of the database is live at `T_now`, because `SYSCATSPACE` would disagree with past tablespace state!).
   - **Point-in-Time (PIT) Tablespace Rollforward:** Allowed **only offline** (database deactivated, `TO <timestamp>`), **only** for `timestamp >= MRT`, and requires restoring/rolling forward **all** paired data/index/LOB tablespaces together!
2. **`SYSCATSPACE` Cannot Be Restored Online:** Because `SYSCATSPACE` holds the system catalogs required by every active session, restoring `SYSCATSPACE` requires an **offline** database-level or offline tablespace restore.
3. **Tablespace States (`LIST TABLESPACES SHOW DETAIL`):**
   - `0x0000`: Normal
   - `0x0020`: Backup Pending
   - `0x0080`: Rollforward Pending
   - `0x0100`: Restore Pending
   - `0x0200`: Disable Pending / Offline
4. **`RESTORE ... REBUILD`:** Allows building a brand-new or recovered database starting from a subset of tablespaces (e.g., `SYSCATSPACE` + `TS_CRITICAL`) using `REBUILD WITH ALL TABLESPACES IN DATABASE` or `REBUILD WITH TABLESPACE (SYSCATSPACE, TS_CRITICAL)`, skipping unnecessary huge staging tablespaces for rapid RTO!

---

## 3. Choose an Approach

| Recovery Scenario | Required Mode | Rollforward Target | Consistency Constraints |
|---|---|---|---|
| **Single tablespace container damaged; other apps must stay online** | `RESTORE ... TABLESPACE (TS1) ONLINE` | **`TO END OF LOGS AND COMPLETE ... ONLINE`** | Paired index/LOB tablespaces must be included; DB stays live |
| **Accidental `DROP`/`TRUNCATE` in 1 tablespace (need PIT)** | **Offline** (`DEACTIVATE DB` first) -> `RESTORE ... TABLESPACE (TS1)` | `TO <PIT> AND COMPLETE TABLESPACE (TS1)` | PIT **must** be `>= MRT` (if PIT is before `CREATE`/`ALTER`/`REORG`, must restore whole DB!) |
| **Need fast DR clone of only 2 of 20 tablespaces** | `RESTORE DB LABDB REBUILD WITH TABLESPACE (SYSCATSPACE, TS1) ...` | `TO END OF LOGS AND COMPLETE` | `SYSCATSPACE` must be included; omitted tablespaces remain in `Drop Pending` / dropped |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Precheck Dependencies & MRT ]
   - Query SYSCAT.TABLES for TBSPACE, INDEX_TBSPACE, LONG_TBSPACE matching target tablespace.
   - Check LIST TABLESPACES SHOW DETAIL (state hex code) and LIST HISTORY BACKUP.
         │
         ▼
[ Phase 2: Online Tablespace Restore ]
   - Ensure DB stays online (or offline for PIT/SYSCATSPACE).
   - RESTORE DB LABDB TABLESPACE (TS1) ONLINE FROM /db2bkp TAKEN AT <ts> WITHOUT PROMPTING.
   - Target tablespace enters 0x0080 (Rollforward Pending); other tablespaces stay 0x0000 (Normal)!
         │
         ▼
[ Phase 3: Tablespace Rollforward ]
   - ROLLFORWARD DB LABDB TO END OF LOGS AND COMPLETE TABLESPACE (TS1) ONLINE.
         │
         ▼
[ Phase 4: Consistency Validation ]
   - Verify LIST TABLESPACES shows State = 0x0000 (Normal).
   - Run db2dart LABDB /TS /TSI <tbsp_id> or query sample tables.
```

---

## 5. Do the Work

### Branch 1: Online Single-Tablespace Backup, Restore, and Rollforward
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM`, `SYSCTRL`, or `SYSMAINT`

#### Step 1: Precheck Tablespace Dependencies and State
```bash
# 1. Check if any table in USERSPACE1 stores indexes or LOBs in another tablespace!
db2 "SELECT TABSCHEMA, TABNAME, TBSPACE, INDEX_TBSPACE, LONG_TBSPACE \
     FROM SYSCAT.TABLES \
     WHERE TBSPACE = 'USERSPACE1' \
        OR INDEX_TBSPACE = 'USERSPACE1' \
        OR LONG_TBSPACE = 'USERSPACE1'"

# 2. Check current tablespace ID and state
db2 "LIST TABLESPACES SHOW DETAIL"
```

#### Step 2: Scoped Execution — Online Tablespace Backup, Restore & Rollforward
```bash
# 1. Online tablespace backup
db2 "BACKUP DATABASE LABDB TABLESPACE (USERSPACE1) ONLINE TO /db2bkp COMPRESS INCLUDE LOGS"

# 2. Online tablespace restore (while rest of LABDB stays open!)
db2 "RESTORE DATABASE LABDB TABLESPACE (USERSPACE1) ONLINE FROM /db2bkp TAKEN AT 20261210160000 WITHOUT PROMPTING"

# 3. Inspect state mid-recovery (Expect 0x0080 Rollforward Pending ONLY on USERSPACE1)
db2 "LIST TABLESPACES"

# 4. Online tablespace rollforward TO END OF LOGS
db2 "ROLLFORWARD DATABASE LABDB TO END OF LOGS AND COMPLETE TABLESPACE (USERSPACE1) ONLINE"
```

#### Step 3: Expected Result
- `USERSPACE1` restores and rolls forward cleanly while `SYSCATSPACE` and other user tablespaces continue serving reads/writes uninterrupted.
- `LIST TABLESPACES` returns `State = 0x0000` (Normal).

#### Step 4: Postcheck Verification — Check Consistency & Data
```bash
db2 "SELECT TBSP_NAME, TBSP_STATE FROM TABLE(MON_GET_TABLESPACE('USERSPACE1', -2))"
db2 "CONNECT TO LABDB"
db2 "SELECT COUNT(*) FROM app.orders"
db2 "CONNECT RESET"
```

---

### Branch 2: Selective Database Rebuild from Tablespaces (`RESTORE ... REBUILD`)
```bash
# Rebuild a test copy containing ONLY SYSCATSPACE and USERSPACE1 (skipping huge archive tablespaces!)
db2 "RESTORE DATABASE LABDB REBUILD WITH TABLESPACE (SYSCATSPACE, USERSPACE1) \
     FROM /db2bkp TAKEN AT 20261210160000 INTO MINIDB WITHOUT PROMPTING"
db2 "ROLLFORWARD DATABASE MINIDB TO END OF LOGS AND COMPLETE"
```

#### Step 5: Rollback / Escalation Boundary
If an online tablespace PIT rollforward fails because `PIT < MRT` (`SQL1265N`/`SQL2154N`) or because `SYSCATSPACE` was modified incompatibly, escalate immediately to a **full database restore** (`F-05` + `F-07`) into an alternate target (`INTO RECOVERDB`) to extract the lost table cleanly!

---

### Branch 3: Recovering an Accidentally Dropped Table (`DROPPED TABLE RECOVERY`)
*Use when:* A table in a tablespace with `DROPPED TABLE RECOVERY ON` was accidentally `DROP TABLE`d and you want to extract its pre-drop data during tablespace rollforward without rolling back the entire production database.

```bash
# 1. Precheck: Verify DROPPED TABLE RECOVERY was enabled BEFORE the drop, and find Backup ID + DDL
db2 "SELECT TBSP_NAME, DROP_RECOVERY FROM TABLE(MON_GET_TABLESPACE('USERSPACE1', -2))"
db2 "LIST HISTORY DROPPED TABLE ALL FOR DB LABDB"
# Copy the exact 14-char Backup ID (e.g., 000000000000a10000020004) and saved CREATE TABLE DDL!

# 2. Restore the tablespace from a backup taken BEFORE the DROP TABLE (ideally into an isolated clone DB!)
mkdir -p /tmp/dropped_exp
db2 "RESTORE DATABASE LABDB TABLESPACE (USERSPACE1) FROM /db2bkp TAKEN AT 20261210100000 WITHOUT PROMPTING"

# 3. Roll forward and extract the dropped table rows to flat files in /tmp/dropped_exp
db2 "ROLLFORWARD DATABASE LABDB TO END OF LOGS AND STOP TABLESPACE (USERSPACE1) \
     RECOVER DROPPED TABLE 000000000000a10000020004 TO /tmp/dropped_exp"

# 4. Recreate table using the DDL from LIST HISTORY DROPPED TABLE, then reload extracted data
db2 "IMPORT FROM /tmp/dropped_exp/NODE0000/data OF DEL INSERT INTO app.orders"
```
- **Boundary:** If `DROPPED TABLE RECOVERY` was `OFF` when `DROP TABLE` ran, `LIST HISTORY DROPPED TABLE` has no entry—fall back to a **full database PIT restore** (`F-05` + `F-07`) into an alternate database!

---

## 6. Worked Example

### Realistic Scenario: Recovering `TS_ORDERS` Online While `TS_CUSTOMERS` Stays Live
A container disk error places `TS_ORDERS` (ID 4) offline (`0x4000` Offline / `0x0100` Restore Pending). Other tablespaces remain online.

```bash
[db2inst1@db2node01 ~]$ db2 "SELECT TBSP_ID, TBSP_NAME, TBSP_STATE FROM TABLE(MON_GET_TABLESPACE('', -2))"

TBSP_ID  TBSP_NAME       TBSP_STATE
-------- --------------- ------------------------------
       0 SYSCATSPACE     NORMAL
       2 USERSPACE1      NORMAL
       3 TS_CUSTOMERS    NORMAL
       4 TS_ORDERS       OFFLINE

# Check paired tablespaces:
[db2inst1@db2node01 ~]$ db2 "SELECT DISTINCT TBSPACE, INDEX_TBSPACE, LONG_TBSPACE FROM SYSCAT.TABLES WHERE TBSPACE='TS_ORDERS'"
TBSPACE         INDEX_TBSPACE   LONG_TBSPACE
--------------- --------------- ---------------
TS_ORDERS       TS_ORDERS       -              <-- Self-contained! Safe to restore alone!

# Fix underlying disk mount, then restore & rollforward TS_ORDERS online:
[db2inst1@db2node01 ~]$ db2 "RESTORE DATABASE LABDB TABLESPACE (TS_ORDERS) ONLINE FROM /db2bkp TAKEN AT 20261210100000 WITHOUT PROMPTING"
DB20000I  The RESTORE DATABASE command completed successfully.

[db2inst1@db2node01 ~]$ db2 "ROLLFORWARD DATABASE LABDB TO END OF LOGS AND COMPLETE TABLESPACE (TS_ORDERS) ONLINE"
                                 Rollforward Status
 Input database alias                   = LABDB
 Rollforward status                     = not pending
DB20000I  The ROLLFORWARD command completed successfully.

[db2inst1@db2node01 ~]$ db2 "SELECT TBSP_ID, TBSP_NAME, TBSP_STATE FROM TABLE(MON_GET_TABLESPACE('TS_ORDERS', -2))"
TBSP_ID  TBSP_NAME       TBSP_STATE
-------- --------------- ------------------------------
       4 TS_ORDERS       NORMAL
```

**Interpretation:**
- `SYSCAT.TABLES` confirmed `TS_ORDERS` did not split indexes or LOBs into another tablespace.
- `RESTORE ... ONLINE` + `ROLLFORWARD ... TO END OF LOGS ... ONLINE` repaired `TS_ORDERS` with zero interruption to `TS_CUSTOMERS`!

---

## 7. Diagnose Problems

### Issue 1: `SQL2154N` / `SQL1265N` Tablespace Rollforward Fails Due to Minimum Recovery Time (`MRT`) or Split Indexes
- **Symptom:** Attempting `ROLLFORWARD DB LABDB TO <PIT> TABLESPACE (TS_ORDERS)` fails with `SQL2154N` (PIT earlier than Minimum Recovery Time) or `SQL2155N` (paired tablespaces missing).
- **Evidence Collection:**
  ```bash
  db2 "SELECT TABNAME, TBSPACE, INDEX_TBSPACE, LONG_TBSPACE FROM SYSCAT.TABLES WHERE TBSPACE='TS_ORDERS' OR INDEX_TBSPACE='TS_ORDERS'"
  db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"
  ```
- **Diagnostic Signature:** `INDEX_TBSPACE` points to `TS_INDX` (not included in the command!), OR an `ALTER TABLE` / `RUNSTATS` / `REORG` occurred on a table in `TS_ORDERS` after the target PIT, advancing `MRT`.
- **Root Cause:** Tablespace-level PIT cannot roll a tablespace backward past structural catalog changes (`MRT`), and split data/index/LOB tablespaces must be restored/rolled forward together.
- **Safe Correction:**
  1. If recovering from media failure (not logical delete), roll forward **`TO END OF LOGS AND COMPLETE TABLESPACE (...) ONLINE`** (always `>= MRT`).
  2. If recovering from a logical `DROP`/`DELETE` before `MRT`, restore the **full database** into a temporary alternate DB (`INTO TEMP_RECDB`), roll forward to `<PIT>`, and `EXPORT` / `LOAD` the recovered table back into production!
- **Recheck:** Verify `TBSP_STATE = NORMAL`.
- **Unsafe Fix to Avoid:** Never drop an index tablespace blindly to force a data tablespace to roll forward.

### Issue 2: `SQL2549N` Online Tablespace Restore Rejected Because `SYSCATSPACE` Was Included
- **Symptom:** Running `RESTORE DB LABDB TABLESPACE (SYSCATSPACE, USERSPACE1) ONLINE` fails immediately with `SQL2549N`.
- **Evidence Collection:**
  ```bash
  db2 "? SQL2549N"
  ```
- **Diagnostic Signature:** `SYSCATSPACE` included in an `ONLINE` tablespace restore command.
- **Root Cause:** System catalog tablespace `SYSCATSPACE` cannot be restored while the database is online and active.
- **Safe Correction:**
  1. Force/deactivate the database (`FORCE APPLICATIONS ALL && DEACTIVATE DATABASE LABDB`).
  2. Run the restore offline (omit `ONLINE`), then `ROLLFORWARD DATABASE LABDB TO END OF LOGS AND COMPLETE`.
- **Recheck:** Activate database and query `SYSCAT.TABLES`.
- **Unsafe Fix to Avoid:** Do not attempt `db2stop force` before checking if only `USERSPACE1` actually needed restoring.

---

## 8. Practice

### Guided Lab: Verify Tablespace Dependencies and Execute Online Tablespace Backup/Restore

#### Lab Objectives:
1. Check `SYSCAT.TABLES` for paired data/index/LOB tablespaces.
2. Take an online backup of `USERSPACE1`.
3. Perform online restore and rollforward of `USERSPACE1` while `LABDB` stays active.

#### Step-by-Step Procedure:
```bash
# 1. Inspect tablespace dependencies
db2 "CONNECT TO LABDB"
db2 "SELECT TABNAME, TBSPACE, INDEX_TBSPACE, LONG_TBSPACE FROM SYSCAT.TABLES WHERE TABSCHEMA='APP'"
db2 "CONNECT RESET"

# 2. Take online tablespace backup
db2 "BACKUP DATABASE LABDB TABLESPACE (USERSPACE1) ONLINE TO /tmp/lab_bkp COMPRESS INCLUDE LOGS"

# 3. Extract timestamp of the tablespace backup
TS_IMG=$(ls -t /tmp/lab_bkp/LABDB.3.*.001 /tmp/lab_bkp/LABDB.0.*.001 2>/dev/null | head -n 1)
TS_VAL=$(db2ckbkp -h "${TS_IMG}" | awk -F'-- ' '/Timestamp/{gsub(/ /,"",$2); print $2}')

# 4. Restore USERSPACE1 online while LABDB remains activated
db2 "RESTORE DATABASE LABDB TABLESPACE (USERSPACE1) ONLINE FROM /tmp/lab_bkp TAKEN AT ${TS_VAL} WITHOUT PROMPTING"
db2 "LIST TABLESPACES"

# 5. Safe Failure Drill: Attempt to access USERSPACE1 while Rollforward Pending (0x0080)
db2 "CONNECT TO LABDB"
db2 "SELECT COUNT(*) FROM SYSCAT.TABLES"   # SYSCATSPACE stays 100% online!
# Any query touching a table in USERSPACE1 fails with SQL0290N until Step 6 completes!
db2 "CONNECT RESET"

# 6. Rollforward USERSPACE1 online to end of logs
db2 "ROLLFORWARD DATABASE LABDB TO END OF LOGS AND COMPLETE TABLESPACE (USERSPACE1) ONLINE"
db2 "SELECT TBSP_NAME, TBSP_STATE FROM TABLE(MON_GET_TABLESPACE('USERSPACE1', -2))"

# 7. Cleanup / Reset
unset TS_IMG TS_VAL
db2 "TERMINATE"
# Remove /tmp/lab_bkp once all Domain F labs are finished: rm -rf /tmp/lab_bkp
```

**Expected Result:** `USERSPACE1` transitions through `ROLLFORWARD PENDING` (`0x0080`, where `SYSCATSPACE` remains readable while `USERSPACE1` objects return `SQL0290N`) back to `NORMAL` while `LABDB` stays online.

**Explanation:** Online tablespace recovery isolates `ROLLFORWARD PENDING` strictly to the restored tablespace (plus any paired index/LOB tablespaces), allowing the rest of the database to remain open while requiring `TO END OF LOGS` so catalog definitions in `SYSCATSPACE` stay consistent.

---

## 9. Check Understanding

1. **Why can you NOT perform a Point-in-Time (`TO <timestamp>`) rollforward on a single tablespace `ONLINE` while the rest of the database stays live?**  
   *Answer:* Because `SYSCATSPACE` and all other tablespaces are live at `T_now`. Rolling a single tablespace backward to an earlier timestamp while keeping the database online would cause data in that tablespace to become inconsistent with foreign keys, indexes, and catalog definitions at `T_now`. Online tablespace recovery must roll forward `TO END OF LOGS`.

2. **Before restoring `TS_DATA`, why must you query `SYSCAT.TABLES` for `INDEX_TBSPACE` and `LONG_TBSPACE`?**  
   *Answer:* If a table in `TS_DATA` places its indexes in `TS_INDEX` or LOBs in `TS_LOB`, restoring `TS_DATA` alone breaks physical row-to-index/LOB pointers. All paired tablespaces must be restored and rolled forward together in the same recovery operation.

3. **When is `RESTORE DATABASE ... REBUILD WITH TABLESPACE (SYSCATSPACE, TS_CRITICAL)` useful?**  
   *Answer:* When you need to extract or recover one critical schema from a multi-terabyte database backup rapidly (meeting tight RTO) without wasting hours restoring 10 other huge archive/staging tablespaces.

---

## 10. Look It Up Later

### Tablespace Recovery Quick Reference:
- [ ] Check paired tablespaces: `SELECT TABNAME, TBSPACE, INDEX_TBSPACE, LONG_TBSPACE FROM SYSCAT.TABLES`.
- [ ] Online tablespace backup: `BACKUP DB <DB> TABLESPACE (<TS>) ONLINE TO <dir> COMPRESS INCLUDE LOGS`.
- [ ] Online tablespace restore: `RESTORE DB <DB> TABLESPACE (<TS>) ONLINE FROM <dir> TAKEN AT <ts> WITHOUT PROMPTING`.
- [ ] Online tablespace rollforward: `ROLLFORWARD DB <DB> TO END OF LOGS AND COMPLETE TABLESPACE (<TS>) ONLINE`.
- [ ] Check states: `SELECT TBSP_ID, TBSP_NAME, TBSP_STATE FROM TABLE(MON_GET_TABLESPACE('', -2))`.
- [ ] Dropped table recovery: `ALTER TABLESPACE <TS> DROPPED TABLE RECOVERY ON` -> `LIST HISTORY DROPPED TABLE ALL` -> `ROLLFORWARD ... RECOVER DROPPED TABLE <id> TO <dir>`.
- [ ] Selective DB rebuild: `RESTORE DB <DB> REBUILD WITH TABLESPACE (SYSCATSPACE, <TS>) FROM <dir> TAKEN AT <ts>`.

### Related Lessons:
- [C-04: Tablespaces, Storage Groups, and Space Reclamation](../03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md)
- [F-03: Backup Types and Command Selection](F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md)
- [F-07: Rollforward, End-of-Logs, PIT, and Missing Logs](F-07-rollforward-end-of-logs-pit-missing-logs.md)

### Authoritative References:
- [IBM Documentation: RESTORE DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-restore-database)
- [IBM Documentation: MON_GET_TABLESPACE table function](https://www.ibm.com/docs/en/db2/12.1?topic=functions-mon-get-tablespace)
- [IBM Documentation: ROLLFORWARD DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-rollforward-command)
- [IBM Documentation: Recovering a dropped table](https://www.ibm.com/docs/en/db2/12.1?topic=data-recovering-dropped-table)
