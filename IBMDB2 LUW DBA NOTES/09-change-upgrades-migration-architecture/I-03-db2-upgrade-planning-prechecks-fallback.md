# I-03: Db2 Upgrade Planning, Prechecks, Execution, Application Tests, and Fallback Limits

```
Lesson ID: I-03
Domain: 09-change-upgrades-migration-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Upgrading from Db2 11.5 -> Db2 12.1)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical `db2ckupgrade`, `db2iupgrade`, and `UPGRADE DATABASE` workflow (Windows uses Upgrade Wizard / `db2iupgrade` via admin prompt).
  - DPF / pureScale: In DPF, `db2ckupgrade` checks all partitions and `db2iupgrade` runs from catalog partition 0; in pureScale, **offline upgrade** (`db2iupgrade` across members/CFs) is required for major version jumps (11.5 -> 12.1).
  - HADR: Cannot do rolling major-version upgrade via HADR! Must upgrade Primary and reinitialize Standby from new 12.1 backup (or use Q Replication / CDC for zero-downtime blue/green!).
Required Authority: OS `root` (install 12.1 + `db2iupgrade`); `SYSADM` (`db2ckupgrade`, `UPGRADE DATABASE`, `db2rbind`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Plan and execute a major Db2 version upgrade (e.g., Db2 11.5 -> Db2 12.1) cleanly using **`db2ckupgrade`** (mandatory precheck), a verified **pre-upgrade offline full backup**, **`db2iupgrade`**, **`UPGRADE DATABASE`**, and **`db2rbind`**, while enforcing the critical **One-Way Fallback Boundary** (`UPGRADE DATABASE` cannot be downgraded in place!).

**When to use:** Major Db2 release upgrades (11.5 -> 12.1) on Standalone, DPF, or pureScale environments.

**Safest first step:** Run **`db2ckupgrade`** days or weeks *before* the upgrade window to fix every flagged invalid view, deprecated data type, or tight `SYSCATSPACE` limit—and **never** run `db2iupgrade` / `UPGRADE DATABASE` without a verified pre-upgrade offline backup!

---

## 2. Learn the Concept

### Major Upgrade Workflow & The One-Way Fallback Boundary

Unlike Fix Packs (`I-02`), a **major version upgrade changes internal system catalog tables (`SYSIBM.*`) and log record headers (`LFS`/`LSN`) permanently**.

```mermaid
flowchart TD
    Pre["1. Prechecks (Weeks Before)\n- Install 12.1 in /opt/ibm/db2/V12.1\n- Run 12.1/bin/db2ckupgrade (Resolve all DBT55xx warnings/errors!)\n- Check SYSCATSPACE & TEMPSPACE free space"]
    Bak["2. Point-of-No-Return Gate\n- Save db2look + DB/DBM CFG\n- Stop HADR / Apps\n- Take OFFLINE FULL BACKUP on 11.5 + Verify db2ckbkp!"]
    Inst["3. Instance & DB Upgrade (ONE-WAY!)\n- db2stop -> 12.1/instance/db2iupgrade\n- db2start -> UPGRADE DATABASE LABDB"]
    Post["4. Post-Upgrade & App Validation\n- db2rbind + RUNSTATS on system catalogs\n- App Smoke & Perf Test"]
    
    Pre --> Bak --> Inst --> Post
    Post -.->|"CRITICAL FALLBACK LIMIT:\nCannot downgrade 12.1 DB to 11.5!\nMust RESTORE 11.5 Offline Backup!"| Bak
```

### Critical Upgrade Concepts:
1. **Why `db2ckupgrade` Is Mandatory:** `db2ckupgrade` (run from the **new 12.1 install media/directory** while the 11.5 DB is still online!) checks for:
   - Tables in `Load Pending` / `Set Integrity Pending` / `Backup Pending`.
   - Indoubt transactions (`LIST INDOUBT TRANSACTIONS`).
   - Insufficient free pages in `SYSCATSPACE`, `TEMPSPACE`, or active logs (`LOGPRIMARY`/`LOGFILSIZ`).
   - Invalid views/MQTs/triggers or deprecated 11.5 features/types.
2. **The Strict Fallback Limit:**
   - **Before `UPGRADE DATABASE`:** If `db2iupgrade` fails, you can still fall back quickly by running `11.5/instance/db2iupgrade` / `db2imigr` (or `db2idrop` + recreate 11.5 instance and recatalog).
   - **After `UPGRADE DATABASE` starts:** The database is **permanently 12.1**. You **cannot** downgrade a 12.1 database back to 11.5 via `db2iupdt` or `RESTORE`! Fallback requires dropping the 12.1 instance/DB, restoring the 11.5 instance, and **restoring the pre-upgrade 11.5 offline backup** (losing any transactions committed *after* the upgrade unless captured via Q Rep/CDC!).
3. **Zero-Downtime Alternative (Blue/Green):** When a 30-minute outage or risky one-way fallback isn't acceptable, build a brand-new 12.1 server in parallel and use **Q Replication (`G-05`)** to keep 11.5 -> 12.1 synced until cutover—keeping 11.5 live as an instant zero-data-loss fallback!

---

## 3. Choose an Approach

| Upgrade Strategy | Downtime Required | Fallback Speed & Data Loss | Best Suited For |
|---|---|---|---|
| **In-Place Instance + DB Upgrade (`db2iupgrade` + `UPGRADE DB`)** | 15–90 minutes (plus restore time if fallback needed) | Slow fallback (must restore 11.5 offline backup; loses post-upgrade writes) | Standard enterprise apps with approved maintenance windows |
| **Backup/Restore Upgrade (`RESTORE` 11.5 image onto 12.1 host)** | 30–180 minutes (copy + restore + upgrade) | **Very fast & safe!** Original 11.5 server stays completely untouched! | Single-host hardware migrations + version upgrade together |
| **Blue/Green via Q Replication / CDC (`G-05`)** | Seconds (DNS/app cutover only) | Instant cutback if reverse replication configured | Tier-0 24/7 systems with near-zero downtime & zero-loss fallback SLAs |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Install 12.1 Side-by-Side & Run db2ckupgrade ]
   - Install Db2 12.1 into /opt/ibm/db2/V12.1 (11.5 stays running in /opt/ibm/db2/V11.5).
   - Run /opt/ibm/db2/V12.1/bin/db2ckupgrade LABDB -l /tmp/ckupg.log -u db2inst1.
   - Fix every error until DBT5508I ("completed successfully") is logged!
         │
         ▼
[ Phase 2: Pre-Upgrade Backup & Config Export ]
   - Export cfg: db2cfexp /tmp/115_cfg.txt backup.
   - Stop apps -> Take 11.5 OFFLINE FULL BACKUP -> Verify with db2ckbkp!
         │
         ▼
[ Phase 3: Execute Upgrade (One-Way Gate) ]
   - As 11.5 db2inst1: db2stop.
   - As root: /opt/ibm/db2/V12.1/instance/db2iupgrade -u db2fenc1 db2inst1.
   - As 12.1 db2inst1: db2start -> db2 "UPGRADE DATABASE LABDB".
         │
         ▼
[ Phase 4: Rebind, Catalog Stats & App Certification ]
   - db2rbind LABDB -l /tmp/upg_rbind.log all.
   - RUNSTATS on catalog tables (or SYSIBM.*).
   - Run full app test suite (SQLCODE, latency, plans); take first 12.1 backup immediately!
```

---

## 5. Do the Work

### Branch 1: Execute Precheck (`db2ckupgrade`) and Upgrade Instance/Database (11.5 -> 12.1)
*Target:* Linux Host (`db2inst1` + `root`)  
*Identity:* `db2inst1` (`db2ckupgrade`, `UPGRADE DB`, `db2rbind`) / `root` (`db2iupgrade`)  
*Required Authority:* OS `root` + `SYSADM`

#### Step 1: Precheck — Run `db2ckupgrade` While Source DB Is Online
```bash
# Run db2ckupgrade from the NEW 12.1 install path against source DB!
# Note: Never pass password on CLI (-p) in production; omit -p to prompt safely!
/opt/ibm/db2/V12.1/bin/db2ckupgrade LABDB -l /tmp/ckupg.log -u db2inst1

# Inspect log for DBT5508I or any DBT55xx warnings/errors
cat /tmp/ckupg.log
```

#### Step 2: Mandatory Offline Backup & Config Export Gate (Before One-Way Upgrade!)
```bash
# 1. Export instance/DB catalog and configuration profile
db2cfexp /tmp/pre_upg_profile.txt backup

# 2. Stop HADR (if paired) & all apps, take verified offline full backup on source version!
db2 "FORCE APPLICATIONS ALL"
db2 "DEACTIVATE DATABASE LABDB"
db2 "BACKUP DATABASE LABDB TO /db2bkp COMPRESS"
db2ckbkp /db2bkp/LABDB.0.db2inst1.DBPART000.*.001
```

#### Step 3: Scoped Execution — Upgrade Instance & Database
```bash
# 1. Stop source instance and clean IPC
db2stop
ipclean

# 2. As root: Upgrade instance to 12.1
/opt/ibm/db2/V12.1/instance/db2iupgrade -u db2fenc1 db2inst1

# 3. As db2inst1 (now on 12.1!): Apply 12.1 license if needed, start, and upgrade database
db2licm -a /root/licenses/db2adv_121.lic
db2start
db2 "UPGRADE DATABASE LABDB"
```

#### Step 4: Postcheck Verification — Rebind, Backup & App Smoke Test
```bash
# 1. Rebind all static packages on 12.1
db2rbind LABDB -l /tmp/upg_rbind.log all

# 2. Take immediate baseline 12.1 backup (11.5 backups cannot rollforward across 12.1 logs!)
db2 "BACKUP DATABASE LABDB TO /db2bkp COMPRESS"

# 3. Verify version, normal tables, and valid packages
db2level
db2 "CONNECT TO LABDB"
db2 "SELECT COUNT(*) AS INVALID_PKGS FROM SYSCAT.PACKAGES WHERE VALID != 'Y'"
db2 "SELECT COUNT(*) AS PENDING_TABS FROM SYSCAT.TABLES WHERE STATUS != 'N'"
db2 "CONNECT RESET"
```

#### Step 5: Fallback / Escalation Boundary (Restoring Pre-Upgrade Version if Acceptance Fails)
```bash
# ONLY way to revert after UPGRADE DATABASE:
# 1. Drop 12.1 DB & instance (`db2 drop db LABDB`, `db2stop`, `12.1/instance/db2idrop db2inst1`)
# 2. Re-create 11.5 instance (`11.5/instance/db2icrt -u db2fenc1 db2inst1`) + import profile (`db2cfimp`)
# 3. Restore verified 11.5 offline backup (`RESTORE DATABASE LABDB FROM /db2bkp TAKEN AT <pre_upg_ts>`)
```
- **Escalation Boundary:** If `UPGRADE DATABASE` fails mid-flight (e.g., `SQL1704N` due to log space), inspect `db2diag.log`, resolve the resource limit (such as increasing `LOGPRIMARY`/`LOGSECOND`), and retry—never delete active log files or attempt to start an upgraded database under old binaries; escalate to Change Lead before triggering full pre-upgrade backup fallback.

---

## 6. Worked Example

### Realistic Scenario: Resolving `db2ckupgrade` Blockers Before Upgrade Night
Two weeks before upgrade night, we run `db2ckupgrade` on `LABDB`.

```bash
[db2inst1@db2node01 ~]$ /opt/ibm/db2/V12.1/bin/db2ckupgrade LABDB -l /tmp/ckupg.log -u db2inst1
Version of DB2CKUPGRADE being run: VERSION "12.1"

DBT5537I  The db2ckupgrade utility has completed processing for database "LABDB".
DB2T5529W ... (or error report)
[db2inst1@db2node01 ~]$ cat /tmp/ckupg.log
...
DBT5516E  Insufficient free space in tablespace "SYSCATSPACE" (Need 150 MB free, found 45 MB).
DBT5520W  Invalid view "APP.V_OLD_RPT" detected in SYSCAT.INVALIDOBJECTS.

# Remediation 2 weeks early:
[db2inst1@db2node01 ~]$ db2 "CONNECT TO LABDB"
[db2inst1@db2node01 ~]$ db2 "ALTER TABLESPACE SYSCATSPACE EXTEND (ALL 200 M)" # or ensure AUTORESIZE YES & filesystem free!
[db2inst1@db2node01 ~]$ db2 "DROP VIEW app.v_old_rpt" # Confirmed obsolete with app team!
[db2inst1@db2node01 ~]$ db2 "CONNECT RESET"

# Re-run db2ckupgrade:
[db2inst1@db2node01 ~]$ /opt/ibm/db2/V12.1/bin/db2ckupgrade LABDB -l /tmp/ckupg2.log -u db2inst1
DBT5508I  The db2ckupgrade utility completed successfully. The database "LABDB" is ready for upgrade.
```

**Interpretation:**
- Running `db2ckupgrade` early caught tight `SYSCATSPACE` and an invalid view (`DBT5516E`, `DBT5520W`) well before the maintenance window.
- Fixing them and re-running until `DBT5508I` ensured a clean upgrade window.

---

## 7. Diagnose Problems

### Issue 1: `SQL1704N` `UPGRADE DATABASE` Fails Mid-Way Due to Insufficient Log Space
- **Symptom:** `UPGRADE DATABASE LABDB` runs for 10 minutes and aborts with `SQL1704N Database upgrade failed. Reason code "3"` (or `SQL0964C` transaction log full!).
- **Evidence Collection:**
  ```bash
  db2diag -H 30m -level "Severe,Error"
  db2 "GET DB CFG FOR LABDB" | grep -iE "LOGPRIMARY|LOGSECOND|LOGFILSIZ"
  ```
- **Diagnostic Signature:** `db2diag.log` shows `SQLP_LOG_FULL` while upgrading system catalogs (`SYSIBM.*`).
- **Root Cause:** Rewriting all system catalogs during `UPGRADE DATABASE` runs inside large internal transactions; `LOGPRIMARY + LOGSECOND` was sized too small for catalog conversion.
- **Safe Correction:**
  1. Increase active log capacity *before* running `UPGRADE DATABASE` (recommended: at least `LOGPRIMARY = 20`, `LOGSECOND = 40`, `LOGFILSIZ = 16384` or `1–2 GB` total active log space).
  2. Re-run `db2 "UPGRADE DATABASE LABDB"` (Db2 rolls back the failed internal upgrade step cleanly so you can re-attempt after increasing log size!).
- **Recheck:** Verify `UPGRADE DATABASE` finishes with `DB20000I`.
- **Unsafe Fix to Avoid:** Never delete files in `/db2log` if `UPGRADE DATABASE` fails—restore or adjust `LOGPRIMARY`/`LOGSECOND` and retry!

### Issue 2: Application Query Performance Regresses Right After Upgrade (`Optimizer Plan Flip`)
- **Symptom:** Upgrade succeeds cleanly, yet 2 critical queries run 20x slower on Db2 12.1 than on 11.5!
- **Evidence Collection:** Compare saved pre-upgrade `db2exfmt` plans against 12.1 `db2exfmt` + check `SYSCAT.PACKAGES.VALID`.
- **Diagnostic Signature:** Stale catalog/table statistics or optimizer changes in Db2 12.1 altered join order.
- **Root Cause:** Forgotten `db2rbind` / `RUNSTATS` on system catalogs (`SYSIBM.*`) and key user tables, OR rare optimizer regression needing an Optimization Guideline.
- **Safe Correction:**
  1. Run `db2rbind LABDB -l /tmp/rbind.log all` and refresh `RUNSTATS` on `SYSIBM` catalogs and hot tables.
  2. Always capture `db2exfmt` plans for top-10 critical queries *before* upgrading (`I-01` baseline) so you can compare before/after instantly!
- **Recheck:** Verify query latency matches SLA and `db2exfmt` uses expected indexes.
- **Unsafe Fix to Avoid:** Never apply undocumented optimizer registry overrides globally in production without IBM Support guidance.

---

## 8. Practice

### Guided Lab: Dry-Run Upgrade Readiness Audit (`db2ckupgrade` Logic & Profile Export)

#### Lab Objectives:
1. Export instance/database configuration safely using `db2cfexp`.
2. Check all `db2ckupgrade` prerequisites manually (indoubt tx, pending tables, `SYSCATSPACE` free space, log sizing).
3. Verify offline backup readiness.

#### Step-by-Step Procedure:
```bash
# 1. Export configuration profile
db2cfexp /tmp/lab_cfexp.txt backup
head -n 25 /tmp/lab_cfexp.txt

# 2. Run pre-upgrade database hygiene checks
db2 "CONNECT TO LABDB"
db2 "LIST INDOUBT TRANSACTIONS"
db2 "SELECT TABSCHEMA, TABNAME, STATUS FROM SYSCAT.TABLES WHERE STATUS != 'N'"
db2 "SELECT TBSP_NAME, TBSP_FREE_PAGES * TBSP_PAGE_SIZE / 1048576 AS FREE_MB, TBSP_AUTO_RESIZE_ENABLED \
     FROM TABLE(MON_GET_TABLESPACE('SYSCATSPACE', -2))"
db2 "SELECT TOTAL_LOG_AVAILABLE / 1048576 AS ACTIVE_LOG_MB FROM TABLE(MON_GET_TRANSACTION_LOG(-2))"
db2 "CONNECT RESET"

# 3. Cleanup exported test profile
rm -f /tmp/lab_cfexp.txt
```

**Expected Result:** Zero indoubt transactions, zero pending tables, healthy `SYSCATSPACE` autoresize, and documented configuration backup.

#### Safe Failure Drill:
- Review the hygiene checks in Step 2 as hard `NO-GO` gates: if `LIST INDOUBT TRANSACTIONS` returns any unresolved transaction, `SYSCAT.TABLES WHERE STATUS != 'N'` returns any pending table, or `SYSCATSPACE` lacks autoresize/headroom, `db2ckupgrade` will reject upgrade readiness (`DBT55xx` errors) until cleared.

#### Cleanup / Reset:
- Temporary export file `/tmp/lab_cfexp.txt` is deleted (`rm -f /tmp/lab_cfexp.txt`), and `db2 "CONNECT RESET"` closes the connection; no instance or database changes were performed.

#### Explanation:
- Running `db2cfexp` and verifying indoubt transactions, pending table states, `SYSCATSPACE` capacity, and active log sizing ahead of the window prevents mid-upgrade failures past the one-way `UPGRADE DATABASE` point of no return.

---

## 9. Check Understanding

1. **Why is `UPGRADE DATABASE` considered a strict "Point of No Return", and what is the *only* fallback after it runs?**  
   *Answer:* `UPGRADE DATABASE` permanently transforms system catalog structures (`SYSIBM.*`) and transaction log formats to the new release. You cannot downgrade an upgraded database in place; the only fallback is to drop the upgraded instance/database, restore the previous Db2 release binaries/instance, and restore the pre-upgrade offline backup (losing post-upgrade transactions).

2. **Why must you run `db2ckupgrade` from the *new* 12.1 installation media/path weeks before upgrade night?**  
   *Answer:* `db2ckupgrade` checks the live source database against the exact new 12.1 rules (free `SYSCATSPACE` space, active log sizing, invalid catalog objects, deprecated features, pending states) without causing downtime, allowing you to resolve blockers cleanly ahead of the maintenance window.

3. **Can you perform a zero-downtime rolling major version upgrade (11.5 -> 12.1) using HADR?**  
   *Answer:* **No.** HADR requires both Primary and Standby to run the exact same major Db2 version (rolling updates via HADR apply only to **Fix Packs** within the same version). For near-zero-downtime major version upgrades, use **Q Replication (`G-05`)** or **InfoSphere CDC** into a parallel 12.1 environment.

---

## 10. Look It Up Later

### Major Upgrade Quick Checklist:
- [ ] Run `12.1/bin/db2ckupgrade <DB> -l /tmp/ckupg.log -u db2inst1` until `DBT5508I`.
- [ ] Export config: `db2cfexp /tmp/pre_upg.txt backup`.
- [ ] Increase active log space (`LOGPRIMARY` / `LOGSECOND`) & `SYSCATSPACE` headroom.
- [ ] Mandatory gate: Take **Offline Full Backup** on source release & verify with `db2ckbkp`!
- [ ] Stop & upgrade: `db2stop && ipclean` -> `12.1/instance/db2iupgrade -u db2fenc1 db2inst1` -> `db2start` -> `UPGRADE DATABASE <DB>`.
- [ ] Post-upgrade: `db2rbind <DB> -l /tmp/rbind.log all`, take 12.1 backup, run app tests.

### Related Lessons:
- [I-01: Production Change Design, Blast Radius, and Rollback](I-01-production-change-design-blast-radius-rollback.md)
- [I-02: Fix Packs, Software Maintenance, and Install Copies](I-02-fix-packs-install-copies-topology-sequencing.md)
- [I-04: Cross-Platform Migration (Endianness & Logical Movement)](I-04-cross-platform-migration-endianness-reconciliation.md)
- [K-03: Availability/Change Practicum: HADR, Upgrade, and Rollback](../11-senior-dba-capstone/K-03-availability-change-practicum-hadr-upgrade.md)

### Authoritative References:
- [IBM Documentation: db2ckupgrade — Check database upgrade command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2ckupgrade-check-database-upgrade-command)
- [IBM Documentation: UPGRADE DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-upgrade-database-command)
