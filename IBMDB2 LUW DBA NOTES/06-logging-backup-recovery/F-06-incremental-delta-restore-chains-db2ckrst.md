# F-06: Automatic/Manual Incremental and Delta Restore Chains

```
Lesson ID: F-06
Domain: 06-logging-backup-recovery
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical `INCREMENTAL AUTOMATIC`, manual target-base-target restore sequence, and `db2ckrst` CLI.
  - DPF / pureScale: In DPF, `db2ckrst` and incremental restore chains must be verified per partition (`DBPART000`..`N`); in pureScale, shared recovery history tracks the chain across members.
Required Authority: SYSADM or SYSCTRL (for `RESTORE DATABASE`); OS read access on `/db2bkp` (for `db2ckrst`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Restore databases protected by **Incremental** or **Delta** backup chains cleanly using either **`RESTORE DATABASE ... INCREMENTAL AUTOMATIC`** (driven by recovery history) or the **Manual Incremental Restore sequence** (computed via **`db2ckrst`**: Target Image first -> Base Full -> intermediate Incrementals/Deltas -> **Target Image a second time**).

**When to use:** Recovering a database when your most recent backup is an `INCREMENTAL` or `INCREMENTAL DELTA` image, or when restoring onto a new host where the target database does not yet exist (`HISTORY` file missing, requiring manual `db2ckrst` ordering!).

**Safest first step:** Always run **`db2ckrst -d LABDB -t <target_ts> -r database`** first whenever `INCREMENTAL AUTOMATIC` cannot locate history (e.g., fresh alternate host), so you execute the exact target-base-target order without hitting `SQL2570N`!

---

## 2. Learn the Concept

### Why Manual Incremental Restore Touches the Target Image Twice!

This is one of the most famous traps in Db2 administration. Why does a manual incremental restore start with the *target* delta image, then restore the *base full* backup, and end with the *target* delta image **again**?

```mermaid
sequenceDiagram
    autonumber
    participant DBA as DBA
    participant Engine as Db2 Restore Engine
    participant Chain as Images: Full(T1) -> Incr(T2) -> Delta(T3)

    Note over DBA,Chain: Target recovery image = Delta(T3)
    DBA->>Engine: 1. RESTORE DB LABDB INCREMENTAL TAKEN AT T3 (First Pass!)
    Engine-->>Engine: Reads Backup Header + Control Metadata from T3 (knows full chain!)
    DBA->>Engine: 2. RESTORE DB LABDB INCREMENTAL TAKEN AT T1 (Base Full)
    Engine-->>Engine: Restores full baseline pages
    DBA->>Engine: 3. RESTORE DB LABDB INCREMENTAL TAKEN AT T2 (Intermediate Incr)
    Engine-->>Engine: Overlays cumulative changes up to T2
    DBA->>Engine: 4. RESTORE DB LABDB INCREMENTAL TAKEN AT T3 (Second Pass!)
    Engine-->>Engine: Overlays final delta pages T3 -> Enters ROLLFORWARD PENDING
```

### Critical Concepts:
1. **`INCREMENTAL AUTOMATIC`:** Reads the local database's recovery history file (`db2rhist.asc`) automatically and restores Base Full -> intermediate Incrementals/Deltas -> Target in one command. **Limitation:** Fails if restoring onto a brand-new host/DB name where no local `db2rhist.asc` exists yet (unless `HISTORY FILE` is extracted from the target image via pass 1 of manual restore!).
2. **`db2ckrst` (Check Incremental Restore Utility):** Queries the recovery history of an existing database (or inspects backups on a path) and prints the **exact ordered list of `RESTORE` commands** needed for a manual chain!
3. **Why Cumulative `INCREMENTAL` Shrinks Chains vs. `DELTA`:**
   - If you took Sunday Full (`T1`), Monday `INCREMENTAL` (`T2`), Tuesday `INCREMENTAL` (`T3`), Wednesday `INCREMENTAL` (`T4`), restoring `T4` **skips `T2` and `T3` completely**! Sequence: `T4` -> `T1` -> `T4`.
   - If `T2`–`T4` were `INCREMENTAL DELTA`, restoring `T4` requires **every single delta**: `T4` -> `T1` -> `T2` -> `T3` -> `T4`!

---

## 3. Choose an Approach

| Restore Scenario | Recommended Method | Required Images | Failure Risk |
|---|---|---|---|
| **Same host, existing DB with intact history** | `RESTORE DB LABDB INCREMENTAL AUTOMATIC FROM /db2bkp TAKEN AT <T_target>` | Full + latest Incr (or Full + Deltas) | Low (Db2 drives sequence automatically) |
| **New host / new DB (`INTO NEWDB`) or missing history** | **Manual sequence** guided by `db2ckrst` + `REDIRECT` if paths differ | Exact list printed by `db2ckrst` | `SQL2570N` if any image applied out of order |
| **Redirected + Incremental Automatic** | `RESTORE DB ... INCREMENTAL AUTOMATIC ... REDIRECT GENERATE SCRIPT` | Base Full + chain on accessible path | Remember `RESTORE DB ... CONTINUE` still drives automatic chain! |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Inventory & Chain Verification ]
   - Run db2ckrst -d LABDB -t <Target_TS> -r database.
   - Verify EVERY required .001 file in the chain exists and passes db2ckbkp!
         │
         ▼
[ Phase 2: Automatic OR Manual Chain Execution ]
   - Automatic: RESTORE DB LABDB INCREMENTAL AUTOMATIC FROM /db2bkp TAKEN AT <Target_TS>.
   - Manual:
       Step A: RESTORE DB LABDB INCREMENTAL FROM /db2bkp TAKEN AT <Target_TS> (Initializes target history/chain)
       Step B: RESTORE DB LABDB INCREMENTAL FROM /db2bkp TAKEN AT <Full_TS>
       Step C: RESTORE DB LABDB INCREMENTAL FROM /db2bkp TAKEN AT <Intermediate_TS>...
       Step D: RESTORE DB LABDB INCREMENTAL FROM /db2bkp TAKEN AT <Target_TS> (Final pass!)
         │
         ▼
[ Phase 3: Rollforward Phase ]
   - DB is in ROLLFORWARD PENDING.
   - Execute ROLLFORWARD DATABASE LABDB TO END OF LOGS AND COMPLETE (Lesson F-07).
```

---

## 5. Do the Work

### Branch 1: Automatic Incremental Restore (Same Host / History Available)
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `SYSCTRL`

#### Step 1: Precheck Chain Order with `db2ckrst`
```bash
db2ckrst -d LABDB -t 20261210140000 -r database
```

#### Step 2: Scoped Execution — Execute Automatic Incremental Restore
```bash
# Deactivate database / ensure no connections
db2 "FORCE APPLICATIONS ALL"
db2 "DEACTIVATE DATABASE LABDB"

# Execute automatic incremental restore
db2 "RESTORE DATABASE LABDB INCREMENTAL AUTOMATIC FROM /db2bkp TAKEN AT 20261210140000 WITHOUT PROMPTING"

# Rollforward to complete recovery
db2 "ROLLFORWARD DATABASE LABDB TO END OF LOGS AND COMPLETE"
```

#### Step 3: Postcheck Verification
```bash
db2 "ACTIVATE DATABASE LABDB"
db2 "LIST HISTORY BACKUP SINCE $(date +%Y%m%d) FOR LABDB"
```

---

### Branch 2: Manual Incremental / Delta Restore Chain (New Host / History Missing)
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `SYSCTRL`

```bash
# Suppose chain is: Full=20261210100000, Incr=20261210120000, Delta=20261210140000
# 1. Precheck: Validate all 3 images with db2ckbkp first!
db2ckbkp -h /db2bkp/LABDB.0.db2inst1.DBPART000.20261210100000.001
db2ckbkp -h /db2bkp/LABDB.0.db2inst1.DBPART000.20261210120000.001
db2ckbkp -h /db2bkp/LABDB.0.db2inst1.DBPART000.20261210140000.001

# 2. Pass 1 — Target Delta image FIRST (reads control metadata & target image header)
db2 "RESTORE DATABASE LABDB INCREMENTAL FROM /db2bkp TAKEN AT 20261210140000 INTO NEWDB WITHOUT PROMPTING"

# 3. Pass 2 — Base Full backup image
db2 "RESTORE DATABASE LABDB INCREMENTAL FROM /db2bkp TAKEN AT 20261210100000 INTO NEWDB WITHOUT PROMPTING"

# 4. Pass 3 — Intermediate Cumulative Incremental image
db2 "RESTORE DATABASE LABDB INCREMENTAL FROM /db2bkp TAKEN AT 20261210120000 INTO NEWDB WITHOUT PROMPTING"

# 5. Pass 4 — Target Delta image AGAIN (completes page overlay!)
db2 "RESTORE DATABASE LABDB INCREMENTAL FROM /db2bkp TAKEN AT 20261210140000 INTO NEWDB LOGTARGET /tmp/ext_logs WITHOUT PROMPTING"

# 6. Rollforward & Verify
db2 "ROLLFORWARD DATABASE NEWDB TO END OF LOGS AND COMPLETE OVERFLOW LOG PATH ('/tmp/ext_logs')"
db2 "CONNECT TO NEWDB"
db2 "SELECT COUNT(*) FROM app.bkp_test"
db2 "CONNECT RESET"
```

#### Step 3: Rollback / Recovery Boundary
- **Out-of-Order Chain (`SQL2570N`):** If you accidentally apply an incremental/delta image out of order (or abort mid-chain), run `RESTORE DATABASE <target_db> ABORT` immediately to clear the incomplete restore chain state before restarting with the exact `db2ckrst` order:
```bash
db2 "RESTORE DATABASE NEWDB ABORT"
```
- **In-Place Overwrite Caution:** Overwriting an existing database in Branch 1 replaces live tablespaces once the restore begins; preserve surviving `/db2log` active logs and validate images with `db2ckbkp` first (or test into `INTO NEWDB`).

---

## 6. Worked Example

### Realistic Scenario: Using `db2ckrst` to Compute a Manual Restore Chain
Before starting a manual restore on `LABDB`, we run `db2ckrst` for target delta `20261210140000`.

```bash
[db2inst1@db2node01 ~]$ db2ckrst -d LABDB -t 20261210140000 -r database

Suggested restore order of images using timestamp 20261210140000 for database LABDB.
====================================================================================
restore db LABDB incremental taken at 20261210140000
restore db LABDB incremental taken at 20261210100000
restore db LABDB incremental taken at 20261210120000
restore db LABDB incremental taken at 20261210140000
====================================================================================
```

**Interpretation:**
- `db2ckrst` automatically excluded any older superseded deltas and printed the exact 4-step sequence: `14:00` (target) -> `10:00` (Full) -> `12:00` (Incr) -> `14:00` (target again).
- Following this exact output guarantees zero `SQL2570N` sequence errors.

---

## 7. Diagnose Problems

### Issue 1: `SQL2570N` Incremental Restore Out of Sequence
- **Symptom:** Running step 2 of a manual incremental restore fails with `SQL2570N An attempt to restore on target database "LABDB" from an incremental backup image failed because the image is out of sequence. Reason code "2". SQLSTATE=57019`.
- **Evidence Collection:**
  ```bash
  db2ckrst -d LABDB -t <target_ts> -r database
  db2 "LIST HISTORY BACKUP ALL FOR LABDB"
  ```
- **Diagnostic Signature:** DBA started directly with the Full image (`10:00`) instead of passing the Target image (`14:00`) first, OR skipped an intermediate Delta in a delta chain!
- **Root Cause:** Manual incremental restore requires the target image first (to initialize the restore chain tracking vector) and every required intermediate image in chronological order, ending with the target image again.
- **Safe Correction:**
  1. Abort the broken chain: `db2 "RESTORE DATABASE LABDB ABORT"`.
  2. Run `db2ckrst` (or inspect `db2ckbkp -h` timestamps) and execute the exact target -> base -> intermediates -> target sequence.
- **Recheck:** Confirm final pass enters `ROLLFORWARD PENDING` cleanly.
- **Unsafe Fix to Avoid:** Never omit the final pass of the target image—without it, the changes in the target delta are never applied!

### Issue 2: `SQL2543N` / `SQL2571N` `INCREMENTAL AUTOMATIC` Fails Because History File Is Missing
- **Symptom:** Restoring onto a newly built DR host (`INTO DRDB`) with `RESTORE ... INCREMENTAL AUTOMATIC` fails because there is no local recovery history file on the DR host.
- **Evidence Collection:**
  ```bash
  db2 "LIST DATABASE DIRECTORY"
  ls -la /db2bkp/
  ```
- **Diagnostic Signature:** Target database `DRDB` does not exist yet on the DR instance, or `db2rhist.asc` was not restored first.
- **Root Cause:** `INCREMENTAL AUTOMATIC` relies on the target database's local history file (`db2rhist.asc`), which does not exist until after Pass 1 of a restore!
- **Safe Correction:**
  1. Option A: Use the **Manual Incremental sequence** (Pass 1 restores the target image header/history, then Base -> Intermediates -> Target).
  2. Option B: Restore only the history file first (`RESTORE DB LABDB HISTORY FILE FROM /db2bkp TAKEN AT <target_ts>`), OR follow `db2ckrst` manually.
- **Recheck:** Verify all chain steps complete and rollforward finishes.
- **Unsafe Fix to Avoid:** Do not copy `db2rhist.asc` manually across servers with `scp` while databases are active.

---

## 8. Practice

### Guided Lab: Validate Incremental Chain with `db2ckrst` and Execute Automatic Restore

#### Lab Objectives:
1. Run `db2ckrst` against the Full + Incremental + Delta images created in Lab F-03.
2. Execute `RESTORE ... INCREMENTAL AUTOMATIC` into a clone or test DB (or inspect exact manual steps).
3. Verify `ROLLFORWARD` and clean up.

#### Step-by-Step Procedure:
```bash
# 1. Find latest delta/incremental timestamp in recovery history
db2 "LIST HISTORY BACKUP ALL FOR LABDB"

# 2. Replace <LATEST_TS> with the timestamp from step 1 and run db2ckrst
LATEST_TS=$(db2 "LIST HISTORY BACKUP ALL FOR LABDB" | awk '/B  D/{ts=$3} END{print substr(ts,1,14)}')
echo "Latest Backup TS: ${LATEST_TS}"
db2ckrst -d LABDB -t "${LATEST_TS}" -r database

# 3. Verify every image listed by db2ckrst exists on disk
ls -lh /tmp/lab_bkp/

# 4. Safe Failure Drill: Run db2ckrst for a non-existent timestamp and verify Pass 2 vs Pass 1 safety
db2ckrst -d LABDB -t 19990101000000 -r database
# Expect db2ckrst to report no valid backup chain for 19990101000000 without touching LABDB!
# (If practicing a manual chain into a clone CLONEDB and applying Full before Target Pass 1,
#  Db2 throws SQL2570N; clear it cleanly via: db2 "RESTORE DATABASE CLONEDB ABORT")

# 5. Cleanup / Reset (Read-only inspection lab; unset temp shell variable and reset CLP)
unset LATEST_TS
db2 "TERMINATE"
```

**Expected Result:** `db2ckrst` prints the exact Target -> Full -> Intermediate -> Target manual restore sequence matching the backup files on disk, and rejects non-existent timestamps safely.

**Explanation:** Manual incremental/delta recovery must touch the target image twice—first to initialize the control metadata and history chain, then after Base Full and intermediate images to apply the final delta page overlay—while `db2ckrst` eliminates ordering mistakes (`SQL2570N`).

---

## 9. Check Understanding

1. **In a manual incremental restore of chain `Full(Sun) -> Incr(Tue) -> Delta(Wed)`, what is the exact order of `RESTORE` commands?**  
   *Answer:* Four commands in this exact order: **(1)** `Delta(Wed)` (target first, reads chain metadata), **(2)** `Full(Sun)` (base), **(3)** `Incr(Tue)` (cumulative intermediate—Monday is skipped!), **(4)** `Delta(Wed)` (target second time to apply final changes).

2. **Why does `RESTORE DATABASE ... INCREMENTAL AUTOMATIC` sometimes fail when building a new clone on a brand-new server?**  
   *Answer:* `INCREMENTAL AUTOMATIC` consults the local database recovery history file (`db2rhist.asc`). On a brand-new server where that database alias has never existed, there is no local history file yet—so you either restore the history file first or execute the manual target-base-target sequence.

3. **How does `db2ckrst` help prevent `SQL2570N` errors during manual recovery?**  
   *Answer:* `db2ckrst -d <DB> -t <target_ts> -r database` inspects the backup chain and outputs the exact, dependency-verified sequence of `RESTORE` commands (automatically pruning redundant superseded backups), eliminating human ordering mistakes under incident pressure.

---

## 10. Look It Up Later

### Incremental & Delta Restore Quick Reference:
- [ ] Check restore chain order: `db2ckrst -d <DB> -t <target_ts> -r database`.
- [ ] Automatic restore: `RESTORE DB <DB> INCREMENTAL AUTOMATIC FROM <dir> TAKEN AT <target_ts>`.
- [ ] Manual restore order: `Target` -> `Base Full` -> `Intermediates` -> `Target` (again!).
- [ ] Abort failed chain: `RESTORE DB <DB> ABORT`.
- [ ] Always follow with: `ROLLFORWARD DB <DB> TO END OF LOGS AND COMPLETE`.

### Related Lessons:
- [F-03: Backup Types (Full, Incremental, Delta, Tablespace)](F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md)
- [F-05: Full and Redirected Restore to Alternate Targets](F-05-full-redirected-restore-alternate-targets.md)
- [F-07: Rollforward, End-of-Logs, PIT, and Missing Logs](F-07-rollforward-end-of-logs-pit-missing-logs.md)
- [K-02: Recovery Practicum: Full, Incremental, PIT, and Tablespace](../11-senior-dba-capstone/K-02-recovery-practicum-full-incr-pit-tbsp.md)

### Authoritative References:
- [IBM Documentation: db2ckrst — Check incremental restore image sequence](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2ckrst-check-restore-command)
- [IBM Documentation: RESTORE DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-restore-database)
