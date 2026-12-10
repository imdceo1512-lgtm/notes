# I-01: Production Change Design, Blast Radius, Stop Criteria, Rollback, and Acceptance

```
Lesson ID: I-01
Domain: 09-change-upgrades-migration-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Universal ITIL/SRE change engineering principles tailored to Db2 online vs offline, reversible vs irreversible operations.
  - DPF / pureScale / HADR: Blast radius expands to multi-node coordination, HADR failover buffers, and rolling window durations.
Required Authority: Change Owner / Senior DBA (pre-change config capture, smoke validation, rollback execution).
Verification Status: Reference-checked against operational Db2 12.1 change best practices; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Engineer zero-surprise Db2 production changes by classifying **reversibility**, bounding **blast radius**, capturing a **pre-change configuration & performance baseline**, setting **hard timed go/no-go stop criteria**, pre-validating the exact **rollback plan**, and defining measurable **post-change acceptance tests**.

**When to use:** Before any production DDL (`ALTER TABLE`, `DROP`, `REORG`), `DB`/`DBM CFG` update, fix pack (`I-02`), upgrade (`I-03`), or HADR topology change.

**Safest first step:** Never start a production change window until you have saved the pre-change baseline (`GET DB/DBM CFG`, `db2set -all`, `db2look`), verified a fresh recoverable backup, and written down the exact **Go/No-Go Stop Time** (e.g., "If Step 4 is not done by 03:30 UTC, abort and trigger rollback immediately!").

---

## 2. Learn the Concept

### Change Classification, Timed Stop Gates & Reversibility

Not all Db2 changes carry the same risk. Modifying a dynamic `DB CFG` parameter (`LOCKTIMEOUT`) takes 1 second to revert; running `DROP COLUMN` or `UPGRADE DATABASE` is **one-way** without a restore!

```mermaid
flowchart TD
    Plan["1. Classify Change\n(Online vs Offline | Reversible vs Irreversible)"] --> Pre["2. Pre-Change Gate (T-30m)\n- Verify Backup / HADR PEER\n- Save DB/DBM CFG + db2look\n- Confirm Stop Time (e.g. T+90m)"]
    Pre --> Exec["3. Scoped Execution\n(Check status after each step)"]
    Exec --> Gate{"Hit Stop Time\nor Fatal Error?"}
    Gate -->|"No -> Steps Done"| Accept["4. Post-Change Acceptance\n- Smoke SQL + App Pool + db2diag\n- Monitor 15m before closing RFC"]
    Gate -->|"Yes -> Trigger Abort"| Rollback["5. Pre-Tested Rollback\n- Revert CFG / Restore Backup /\n  Takeover back to Primary"]
```

### Critical Change Engineering Concepts:
1. **Reversible vs. Irreversible Boundaries:**
   - **Reversible online:** `UPDATE DB CFG ... IMMEDIATE`, `CREATE INDEX`, `ALTER THRESHOLD DISABLE`.
   - **Reversible only via restore/backup:** `DROP TABLE`, `TRUNCATE IMMEDIATE`, `ALTER TABLE ... DROP COLUMN`, `UPGRADE DATABASE`, `ROLLFORWARD COMPLETE`.
   - **Rule:** Every irreversible change **must** have an explicit verified backup (`db2ckbkp`) or HADR split-protection checkpoint *before* execution starts!
2. **Blast Radius Containment:** Limit scope first (test on dev -> stage -> single canary DB -> production wave). Never push an untested `DBM CFG` or `db2set` registry variable to 20 production instances at once (`J-06`).
3. **Hard Stop Criteria (`Point of No Return`):** Fatigue at 04:00 AM causes bad judgment. Pre-define exact clock thresholds: *"Maintenance window ends 05:00. Rollback takes 45 minutes. Therefore, if primary verification is not green by 04:15, mandatory rollback begins—no extensions without VP approval!"*

---

## 3. Choose an Approach

| Change Type | Blast Radius | Required Pre-Change Gate | Rollback Mechanism |
|---|---|---|---|
| **Dynamic `DB CFG` / `WLM` change** | Single DB (online) | Save `GET DB CFG SHOW DETAIL > pre_cfg.txt` | Re-apply previous value (`IMMEDIATE`) |
| **Schema DDL (`ALTER TABLE`, `DROP`)** | Single DB / Tables | Export DDL (`db2look`) + verify latest online backup + logs | Reverse DDL (if additive) or Restore to alternate DB / PIT |
| **Out-of-place Fix Pack (`I-02`)** | Instance-wide | Dual-copy staged + HADR Standby patched first | `db2iupdt` back to previous install copy path |
| **Major Version Upgrade (`I-03`)** | Instance + all DBs | Mandatory **Offline Full Backup** verified by `db2ckbkp` | **One-way!** Must drop & `RESTORE` pre-upgrade offline backup |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Author RFC & Peer Review ]
   - List exact commands, host, identity, authority, expected output, stop time, rollback.
         │
         ▼
[ Phase 2: Capture Pre-Change Baseline (Before Maintenance Window) ]
   - Save DB/DBM CFG, db2set -all, db2look, LIST HISTORY BACKUP, MON_GET_SERVICE_SUBCLASS.
         │
         ▼
[ Phase 3: Execute with Step-by-Step Verification ]
   - Run one step -> Verify expected output -> Watch Stop Clock.
         │
         ▼
[ Phase 4: Acceptance Testing & Monitoring ]
   - Run DBA check (db2diag -H 15m, LIST TABLESPACES, invalid objects) + App smoke test.
   - Sign off change only after app latency & error rates stabilize.
```

---

## 5. Do the Work

### Branch 1: Capture a Complete Pre-Change Baseline & Run Post-Change Acceptance
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `DBADM`

#### Step 1: Precheck — Capture Pre-Change Snapshot Bundle
```bash
CHG_DIR="/tmp/rfc_baseline_$(date -u +%Y%m%dT%H%M%SZ)"
mkdir -p "${CHG_DIR}"

# 1. Capture DBM CFG, DB CFG, db2set, and Db2 copy/version
db2level > "${CHG_DIR}/01_db2level.txt"
db2set -all > "${CHG_DIR}/02_db2set.txt"
db2 "GET DBM CFG SHOW DETAIL" > "${CHG_DIR}/03_dbm_cfg.txt"
db2 "GET DB CFG FOR LABDB SHOW DETAIL" > "${CHG_DIR}/04_db_cfg.txt"

# 2. Capture DDL and object validity baseline
db2look -d LABDB -e -a -x -o "${CHG_DIR}/05_db2look.sql"
db2 "SELECT TABSCHEMA, TABNAME, STATUS FROM SYSCAT.TABLES WHERE STATUS != 'N'" > "${CHG_DIR}/06_pending_tables.txt"
db2 "SELECT COUNT(*) AS INVALID_PKGS FROM SYSCAT.PACKAGES WHERE VALID != 'Y'" > "${CHG_DIR}/07_invalid_pkgs.txt"

# 3. Verify latest recoverable backup exists & is healthy
db2 "LIST HISTORY BACKUP ALL FOR LABDB" | tail -n 15 > "${CHG_DIR}/08_latest_backup.txt"
ls -lh "${CHG_DIR}"
```

#### Step 2: Execute Change (Example: Scoped `LOCKTIMEOUT` + Index Change)
*(Run planned RFC commands here inside approved window while tracking Stop Clock.)*

#### Step 3: Post-Change Acceptance Suite
```bash
# 1. Check zero new Severe/Error entries in db2diag.log during window
db2diag -H 30m -level "Severe,Error"

# 2. Check zero pending tables or invalid packages
db2 "SELECT COUNT(*) AS PENDING_TABS FROM SYSCAT.TABLES WHERE STATUS != 'N'"
db2 "SELECT COUNT(*) AS INVALID_OBJS FROM SYSCAT.INVALIDOBJECTS"
db2 "SELECT COUNT(*) AS INVALID_PKGS FROM SYSCAT.PACKAGES WHERE VALID != 'Y'"

# 3. Run application read/write smoke test and compare config diff
db2 "GET DB CFG FOR LABDB SHOW DETAIL" > "${CHG_DIR}/post_db_cfg.txt"
diff -u "${CHG_DIR}/04_db_cfg.txt" "${CHG_DIR}/post_db_cfg.txt" || true
```

#### Step 4: Expected Result
- Zero unexpected `Severe`/`Error` entries in `db2diag.log`, `0` pending tables, `0` invalid objects/packages, and `diff` matches only the intended RFC change!

#### Step 5: Rollback / Escalation Boundary
- **Hard Stop Gate:** If the pre-approved Stop Time (`Window_End - Rollback_Duration`) arrives before Step 3 acceptance passes, or if Step 3 reports new `Severe`/`Error` entries, pending tables (`STATUS != 'N'`), or failed app smoke tests, **halt forward work immediately**.
- **Rollback & Escalation:** Revert configuration using the saved baseline (`03_dbm_cfg.txt` / `04_db_cfg.txt`) or restore the pre-change verified backup, re-run Step 3 verification, and escalate to Change Control / Incident Lead.

---

## 6. Worked Example

### Realistic Scenario: Enforcing a Hard Stop Gate During a Schema Migration Window
A 2-hour window (`02:00–04:00 UTC`) is approved to alter a 300M-row table and rebuild indexes.

```text
Change Schedule & Stop Gate:
- 02:00 UTC: Precheck backup verified (db2ckbkp OK), baseline saved to /tmp/rfc_20261210.
- 02:10 UTC: Step 1 - Classic REORG / ALTER begins.
- 03:15 UTC: HARD STOP GATE (Must finish ALTER + RUNSTATS by 03:15 to leave 45m for restore/app check!).
- Actual 03:15 UTC: Step 1 is only 55% done due to unexpected SAN throughput throttling!
- Decision: DO NOT "hope it finishes by 03:55"! Trigger pre-approved Rollback at 03:15 UTC.
- 03:45 UTC: Rollback completes cleanly; app reopens 15 minutes BEFORE SLA breach!
```

**Interpretation:**
- Defining the `03:15 UTC` Stop Gate ahead of time removed emotional sunk-cost bias ("it's at 55%, maybe just 20 more minutes...") and protected the 04:00 UTC business SLA!

---

## 7. Diagnose Problems

### Issue 1: Silent Drift Discovered Days After Change Due to Missing Baseline Diff
- **Symptom:** Three days after a maintenance window, a batch report runs 10x slower, and nobody remembers if a parameter changed during the window.
- **Evidence Collection:**
  ```bash
  diff -u /tmp/rfc_baseline_*/04_db_cfg.txt <(db2 "GET DB CFG FOR LABDB SHOW DETAIL")
  db2 "SELECT EVENT_TIMESTAMP, OBJECTTYPE, EVENT_DATA FROM TABLE(MON_GET_...)" # or CHANGE HISTORY event monitor!
  ```
- **Diagnostic Signature:** `OPT_DIRECT_WRKLD` or `LOCKLIST` was modified inadvertently alongside another change.
- **Root Cause:** No pre/post `diff -u` of `DB CFG`/`DBM CFG`/`db2set` was captured before closing the RFC.
- **Safe Correction:** Always store pre- and post-change config snapshots in the RFC ticket (or a `CHANGE HISTORY` event monitor) and verify `diff -u` before closing.
- **Recheck:** Revert unintended drift and confirm report runtime normalizes.
- **Unsafe Fix to Avoid:** Never close a production RFC without comparing `diff -u` of `DB CFG`, `DBM CFG`, and `db2set -all`.

### Issue 2: Rollback Fails Mid-Window Because Rollback Was Never Tested
- **Symptom:** A change fails at 03:30 UTC; DBA runs the documented rollback script and hits a syntax/permission error!
- **Evidence Collection:** Review change plan pre-flight logs in staging/QA.
- **Diagnostic Signature:** Rollback commands written on paper without dry-running in staging (e.g., forgetting `RESTORE` requires `FORCE APPLICATIONS ALL` + `DEACTIVATE DB` first!).
- **Root Cause:** Rollback treated as an afterthought rather than an executable, staging-tested runbook.
- **Safe Correction:** Execute **both** the forward change **and** the rollback procedure end-to-end in QA/staging during RFC prep.
- **Recheck:** Verify exact rollback steps succeed cleanly in staging.
- **Unsafe Fix to Avoid:** Never approve a production change RFC whose rollback steps say only "Restore from backup" without exact tested commands, timestamps, and measured RTO!

---

## 8. Practice

### Guided Lab: Capture a Pre-Change Baseline, Execute a Controlled Change, and Diff

#### Lab Objectives:
1. Capture a complete pre-change baseline bundle (`db2level`, `db2set`, `DBM`/`DB` CFG, `db2look`, invalid checks).
2. Apply a reversible configuration change (`LOCKTIMEOUT`).
3. Run post-change `diff -u` acceptance and revert cleanly.

#### Step-by-Step Procedure:
```bash
# 1. Capture pre-change baseline
mkdir -p /tmp/lab_rfc
db2 "GET DB CFG FOR LABDB SHOW DETAIL" > /tmp/lab_rfc/pre_db_cfg.txt
db2 "SELECT COUNT(*) FROM SYSCAT.TABLES WHERE STATUS != 'N'" > /tmp/lab_rfc/pre_pending.txt

# 2. Apply scoped change
db2 "UPDATE DB CFG FOR LABDB USING LOCKTIMEOUT 45 IMMEDIATE"

# 3. Acceptance & Config Diff
db2 "GET DB CFG FOR LABDB SHOW DETAIL" > /tmp/lab_rfc/post_db_cfg.txt
diff -u /tmp/lab_rfc/pre_db_cfg.txt /tmp/lab_rfc/post_db_cfg.txt || true
db2diag -H 5m -level "Severe,Error"

# 4. Practice Rollback to original setting & cleanup
db2 "UPDATE DB CFG FOR LABDB USING LOCKTIMEOUT 30 IMMEDIATE"
rm -rf /tmp/lab_rfc
```

**Expected Result:** `diff -u` isolates only `LOCKTIMEOUT`, `db2diag` shows zero errors, and rollback restores original state.

#### Safe Failure Drill:
- Inspect the `diff -u` output between `pre_db_cfg.txt` and `post_db_cfg.txt` *before* reverting `LOCKTIMEOUT`: verify how a single unexpected parameter change immediately surfaces in `diff -u`, and confirm that skipping Step 4 rollback would leave configuration drift behind.

#### Cleanup / Reset:
- Restore `LOCKTIMEOUT` to its baseline value (`db2 "UPDATE DB CFG FOR LABDB USING LOCKTIMEOUT 30 IMMEDIATE"`), verify `diff -u` against `pre_db_cfg.txt` is clean, run `db2 "CONNECT RESET"`, and remove `/tmp/lab_rfc` (`rm -rf /tmp/lab_rfc`).

#### Explanation:
- Capturing pre- and post-change configuration bundles and diffing them eliminates silent parameter drift, while practicing rollback inside the lab validates exact recovery commands before production windows.

---

## 9. Check Understanding

1. **Why must every major Db2 change define a numeric "Stop Time" (`Point of No Return`) *before* the window starts?**  
   *Answer:* Subtracting the time required for rollback from the total approved outage window yields the latest safe moment to abort (`T_end - T_rollback`). Enforcing this pre-committed deadline prevents engineers under stress from pushing past the point where rollback can still finish before business hours.

2. **What four artifacts belong in every Db2 pre-change baseline bundle?**  
   *Answer:* (1) `db2level` + `db2set -all`, (2) `GET DBM CFG SHOW DETAIL` + `GET DB CFG ... SHOW DETAIL`, (3) `db2look` DDL/stats export + `SYSCAT.TABLES`/`PACKAGES` validity counts, and (4) verified latest backup timestamp (`LIST HISTORY` / `db2ckbkp`).

3. **What distinguishes a reversible online change from an irreversible change?**  
   *Answer:* Reversible online changes (like `UPDATE DB CFG ... IMMEDIATE` or disabling a WLM threshold) can be undone instantaneously in reverse without data loss. Irreversible changes (`DROP COLUMN`, `UPGRADE DATABASE`, `ROLLFORWARD COMPLETE`) alter physical catalog/page formats permanently and can only be rolled back by restoring a pre-change backup.

---

## 10. Look It Up Later

### Production Change Quick Checklist:
- [ ] Classify change: Online vs Offline, Reversible vs Irreversible.
- [ ] Verify backup (`db2ckbkp`) BEFORE irreversible changes.
- [ ] Capture pre-change baseline (`db2level`, `db2set`, `DBM/DB CFG`, `db2look`, pending/invalid checks).
- [ ] Record exact **Stop Time** (`Window_End - Rollback_Duration`).
- [ ] Run post-change acceptance: `db2diag -H 30m`, `STATUS != 'N'`, `INVALIDOBJECTS`, `PACKAGES VALID != 'Y'`, `diff -u`, App smoke test.

### Related Lessons:
- [I-02: Fix Packs, Software Maintenance, and Topology Sequencing](I-02-fix-packs-install-copies-topology-sequencing.md)
- [I-03: Db2 Upgrade Planning, Prechecks, and Fallback Limits](I-03-db2-upgrade-planning-prechecks-fallback.md)
- [K-03: Availability/Change Practicum: HADR, Upgrade, and Rollback](../11-senior-dba-capstone/K-03-availability-change-practicum-hadr-upgrade.md)

### Authoritative References:
- [IBM Documentation: db2look — Db2 statistics and DDL extraction tool](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2look)
- [IBM Documentation: Fix list for Db2 Version 12.1](https://www.ibm.com/docs/en/db2/12.1?topic=releases-fix-list-version)
