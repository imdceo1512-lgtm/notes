# I-02: Fix Packs, Software Maintenance, Install Copies, and Topology Sequencing

```
Lesson ID: I-02
Domain: 09-change-upgrades-migration-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Dual-copy out-of-place patching)
Platform/Topology Notes:
  - Linux x86-64 / AIX: Multi-copy out-of-place patching (`installFixPack -p /opt/ibm/db2/V12.1_FP1` + `db2iupdt`); HADR rolling updates (Standby first -> Takeover -> Old Primary); pureScale online rolling updates (`installFixPack -I <inst> -online`).
  - Windows: Single active copy per major version; in-place fix pack setup (`setup.exe` / silent `.rsp`); reboot may be required if DLLs locked.
  - DPF / pureScale: In DPF, binaries must match across all partition hosts before running `db2iupdt`; in pureScale, online rolling fix pack (`-online`) patches one member/CF at a time with zero app outage!
Required Authority: OS `root` (for `installFixPack`, `db2iupdt`, `db2prereqcheck`); `db2inst1` (`db2stop`, `db2start`, `db2updv121`, `db2rbind`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Apply Db2 12.1 Fix Packs and special builds safely using **dual-copy out-of-place installation** (`installFixPack -p <new_path>` -> `db2iupdt` -> `db2updv121` -> `db2rbind`), enabling **instant rollback** (`db2iupdt` back to old copy) and minimizing downtime via **HADR Standby-first rolling updates** or **pureScale online rolling updates**.

**When to use:** Applying IBM security vulnerabilities (PSIRTs), bug-fix packs (e.g., `12.1.0` -> `12.1.1`), or rolling out patches across HADR/pureScale clusters.

**Safest first step:** Always stage the new fix pack in a **separate directory** (`/opt/ibm/db2/V12.1_FP1`) while the production instance continues running on `/opt/ibm/db2/V12.1`—never overwrite an active binary directory in place!

---

## 2. Learn the Concept

### Dual-Copy Out-of-Place Patching & HADR Rolling Sequence

```mermaid
sequenceDiagram
    autonumber
    participant Prim as Primary (V12.1 Base)
    participant Stby as Standby (V12.1 Base)

    Note over Prim,Stby: Step 1: Stage FP1 binaries on BOTH hosts in /opt/ibm/db2/V12.1_FP1 (ZERO downtime!)
    Stby->>Stby: 2. Stop Standby -> db2iupdt to FP1 -> Start Standby (Rejoins PEER!)
    Note over Prim,Stby: Step 3: Planned Takeover (Standby FP1 becomes Primary! Brief sec blip!)
    Prim->>Prim: 4. Stop Old Primary -> db2iupdt to FP1 -> Start as Standby
    Note over Prim,Stby: Step 5: Run db2updv121 + db2rbind on New Primary -> Optional Failback!
```

### Critical Fix Pack Concepts:
1. **Out-of-Place (`-p <new_path>`) vs. In-Place (`-b <existing_path>`):**
   - **Out-of-place** installs the new fix pack into a brand-new path (e.g. `/opt/ibm/db2/V12.1_FP1`) while the instance stays **100% online**! Actual outage is only the 30–60 seconds needed to run `db2stop` -> `db2iupdt` -> `db2start`!
   - **Instant Rollback:** Because the old `/opt/ibm/db2/V12.1` directory is untouched, rolling back takes 60 seconds via `<old_path>/instance/db2iupdt db2inst1`! (Note: check release notes for any `db2updv121` catalog rollback flags if needed).
2. **`db2updv121` and `db2rbind`:**
   - `db2iupdt` updates the instance symlinks (`~/sqllib`) to the new binaries.
   - `db2updv121 -d LABDB` updates system catalog objects, built-in routines, and registry settings inside the database to the new fix pack level.
   - `db2rbind LABDB -l rbind.log all` rebinds packages invalidated by the fix pack.
3. **HADR Rolling Fix Pack Sequencing (Standby First!):**
   - A higher-fix-pack Standby **can** receive logs from a lower-fix-pack Primary during a rolling update, and once Standby catches up (`PEER`), planned `TAKEOVER HADR` moves production cleanly onto the patched host!

---

## 3. Choose an Approach

| Topology | Recommended Sequence | Expected App Downtime | Rollback Speed |
|---|---|---|---|
| **Standalone Single-Member** | Stage FP in new copy -> `db2stop` -> `db2iupdt` -> `db2start` -> `db2updv121` -> `db2rbind` | ~1–2 minutes (`db2stop`/`db2start`) | ~1–2 minutes (`db2iupdt` to old path) |
| **HADR Pair (2 Hosts)** | Stage FP on both -> Patch **Standby** -> `PEER` -> Planned `TAKEOVER` -> Patch old Primary -> `db2updv121` + `db2rbind` | Seconds (only the `TAKEOVER` reconnect!) | Planned `TAKEOVER` back + `db2iupdt` to old path |
| **pureScale Cluster** | `installFixPack -I db2inst1 -online -l /tmp/fp.log` (patches 1 member/CF at a time) | **Zero** (rolling member drain via WLB) | `installFixPack -commit_level` only after verification! |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Stage Binaries Out-of-Place (Online!) ]
   - Run db2prereqcheck against target FP media.
   - Run ./installFixPack -p /opt/ibm/db2/V12.1_FP1 -y (Zero instance impact!).
         │
         ▼
[ Phase 2: Switch Instance Copy (Brief Outage or HADR Rolling) ]
   - As db2inst1: db2 force applications all -> db2stop -> ipclean.
   - As root: /opt/ibm/db2/V12.1_FP1/instance/db2iupdt -u db2fenc1 db2inst1.
         │
         ▼
[ Phase 3: Start & Update Database Catalogs ]
   - As db2inst1: db2start -> db2updv121 -d LABDB -> db2rbind LABDB -l /tmp/rbind.log all.
         │
         ▼
[ Phase 4: Verify & Retire Old Copy Later ]
   - Verify db2level, db2licm -l, MON_GET_*, and app smoke tests.
   - Keep old copy /opt/ibm/db2/V12.1 for 1-2 weeks as instant rollback insurance!
```

---

## 5. Do the Work

### Branch 1: Out-of-Place Fix Pack Install & Instance Update (Linux x86-64)
*Target:* Linux Shell (`root` + `db2inst1`)  
*Identity:* `root` (install & `db2iupdt`) / `db2inst1` (stop/start/`db2updv121`)  
*Required Authority:* OS `root` + `SYSADM`

#### Step 1: Precheck Current Install Copy, License & Prereqs
```bash
# 1. Inspect current install copy and version
/usr/local/bin/db2ls -c
su - db2inst1 -c "db2level; db2licm -l"

# 2. Check OS prerequisites from extracted fix pack media directory
/tmp/fp1_media/universal/db2prereqcheck -l
```

#### Step 2: Scoped Execution — Stage New Copy Online, Then Switch Instance
```bash
# 1. As root: Install FP1 into NEW path while DB stays ONLINE!
/tmp/fp1_media/universal/installFixPack -p /opt/ibm/db2/V12.1_FP1 -l /tmp/fp1_install.log -y

# 2. During maintenance window (as db2inst1): Stop instance cleanly & clear stale IPC
su - db2inst1 -c "db2 force applications all; db2stop; ipclean"

# 3. Verify NO db2 processes remain (must be empty!)
ps -ef | grep -E "db2sysc|db2fmp" | grep -v grep

# 4. As root: Update instance symlinks to new FP1 path
/opt/ibm/db2/V12.1_FP1/instance/db2iupdt -u db2fenc1 db2inst1

# 5. As db2inst1: Start instance, update DB catalog routines, and rebind packages
su - db2inst1 -c "db2start"
su - db2inst1 -c "db2updv121 -d LABDB"
su - db2inst1 -c "db2rbind LABDB -l /tmp/labdb_rbind.log all"
```

#### Step 3: Expected Result
- `db2iupdt` outputs `DBI1070I Program db2iupdt completed successfully.`
- `db2updv121` finishes with `DB20000I` / success.

#### Step 4: Postcheck Verification
```bash
su - db2inst1 -c "db2level; db2licm -l"
/usr/local/bin/db2ls -c
su - db2inst1 -c "db2 'SELECT COUNT(*) AS INVALID_PKGS FROM SYSCAT.PACKAGES WHERE VALID != '\''Y'\'''"
```

#### Step 5: Rollback / Escalation Boundary (Instant Revert to Base Copy)
If critical regression appears after `db2iupdt`:
```bash
# 1. Stop instance & clean IPC
su - db2inst1 -c "db2 force applications all; db2stop force; ipclean"
# 2. Point instance back to untouched base copy
/opt/ibm/db2/V12.1/instance/db2iupdt -u db2fenc1 db2inst1
# 3. Start instance and rebind (check IBM release notes for db2updv121 -r if used)
su - db2inst1 -c "db2start && db2rbind LABDB -l /tmp/rollback_rbind.log all"
```
- **Escalation Boundary:** Verify whether `db2updv121` applied non-reversible catalog updates in the Fix Pack release notes before reverting binaries; if `db2iupdt` fails due to stuck IPC/processes or cluster alerts (`pureScale`), stop and escalate rather than forcing `db2iupdt -f`.

---

## 6. Worked Example

### Realistic Scenario: Dual-Copy Verification via `db2ls` and `db2level`
After staging `/opt/ibm/db2/V12.1_FP1` and updating `db2inst1`:

```bash
[root@db2node01 ~]# /usr/local/bin/db2ls -c
#Install Path                       Level   Fix Pack  Special Install Number  Install Date                  Installer UID
/opt/ibm/db2/V12.1                  12.1.0.0   0                               Fri Oct 16 10:12:00 2026 UTC  0
/opt/ibm/db2/V12.1_FP1              12.1.1.0   1                               Thu Dec 10 17:02:15 2026 UTC  0

[db2inst1@db2node01 ~]$ db2level
DB21085I  This instance or install copy "db2inst1" uses "64" bits and DB2 code release "SQL12011" with level identifier "02020110".
Informational tokens are "DB2 v12.1.1.0", "s26...", "DYN...", and Fix Pack "1".
Product is installed at "/opt/ibm/db2/V12.1_FP1".
```

**Interpretation:**
- `db2ls -c` shows both copies cleanly side-by-side (`12.1.0.0` and `12.1.1.0`).
- `db2level` confirms `db2inst1` now runs from `/opt/ibm/db2/V12.1_FP1` (`Fix Pack "1"`), while `/opt/ibm/db2/V12.1` remains intact for instant rollback!

---

## 7. Diagnose Problems

### Issue 1: `db2iupdt` Fails Because Stranded `db2fmp` or IPC Segments Remain Active
- **Symptom:** Running `db2iupdt` fails with `DBI1282E` / `SQL1042C` ("instance still active" or "file busy in sqllib").
- **Evidence Collection:**
  ```bash
  ps -ef | grep -E "db2sysc|db2fmp|db2fmcd|db2acd"
  ipcs -a | grep db2inst1
  ```
- **Diagnostic Signature:** A zombie `db2fmp` fenced process or `db2fm` fault monitor auto-restarted the instance or held open shared memory (`ipcs`) and `.so` libraries!
- **Root Cause:** `db2fm` fault monitor (`db2fmcu`) restarted `db2sysc` right after `db2stop`, OR a stuck `db2fmp` process refused to exit cleanly.
- **Safe Correction:**
  1. Disable fault monitor temporarily before patching (`db2fm -i db2inst1 -D` or stop `db2fmcd`).
  2. Stop instance (`db2stop force`), run `ipclean` as `db2inst1` (and confirm `ps -ef | grep db2` has zero `db2inst1`/`db2fenc1` processes—terminate orphaned `db2fmp` cleanly if stuck).
  3. Re-run `db2iupdt`.
- **Recheck:** Verify `db2iupdt` exits `0` and `db2level` shows the new fix pack.
- **Unsafe Fix to Avoid:** Never run `db2iupdt -f` blindly while `db2sysc` is still running—you will corrupt shared libraries mid-flight!

### Issue 2: `db2licm` Reverts or Third-Party Features Warn After Moving to a New Install Copy
- **Symptom:** After `db2iupdt` to `/opt/ibm/db2/V12.1_FP1`, `db2licm -l` shows `Trial` instead of `Licensed`!
- **Evidence Collection:**
  ```bash
  /opt/ibm/db2/V12.1_FP1/adm/db2licm -l
  ```
- **Diagnostic Signature:** License certificate `.lic` was registered only inside the *old* install copy (`/opt/ibm/db2/V12.1/license/`), not in the new copy!
- **Root Cause:** Licenses are stored per install copy on Linux.
- **Safe Correction:** Re-apply the `.lic` file into the new copy (`db2licm -a /root/licenses/db2adv_o.lic`).
- **Recheck:** Confirm `db2licm -l` displays `Status: "Licensed"`.
- **Unsafe Fix to Avoid:** Never delete the old install copy until you have verified `db2licm -l` and custom user exits/security plugins in the new copy!

---

## 8. Practice

### Guided Lab: Audit Multi-Copy Readiness and Execute Pre-Patch Verification Checklist

#### Lab Objectives:
1. Inspect active install copies via `db2ls -c` and `db2level`.
2. Verify license status and check for custom scripts/plugins in `~/sqllib/security/plugin` or `userexit`.
3. Validate the exact pre-`db2iupdt` process & IPC check commands.

#### Step-by-Step Procedure:
```bash
# 1. Inspect current install copies and instance binary path
/usr/local/bin/db2ls -c
db2level

# 2. Check license compliance and custom sqllib extensions
db2licm -l
ls -la ~/sqllib/adm/ ~/sqllib/security/plugin/ 2>/dev/null || true

# 3. Check active IPC and processes (read-only audit)
ps -ef | grep -E "db2sysc|db2fmp|db2fmcd" | grep -v grep
ipcs -m | grep "$(whoami)"

# 4. Verify database package validity baseline prior to any patching
db2 "CONNECT TO LABDB"
db2 "SELECT COUNT(*) AS INVALID_PKGS FROM SYSCAT.PACKAGES WHERE VALID != 'Y'"
db2 "CONNECT RESET"
```

**Expected Result:** Complete binary copy inventory, license status, and IPC readiness checklist verified without disrupting `LABDB`.

#### Safe Failure Drill:
- Observe the active process and IPC output from Step 3 (`ps -ef | grep -E "db2sysc|db2fmp|db2fmcd"` and `ipcs -m`): while the instance is online, these checks are non-empty—confirming that the pre-`db2iupdt` gate **must** fail (`NO-GO`) until `db2stop` + `ipclean` clear every process and shared memory segment.

#### Cleanup / Reset:
- Read-only readiness audit lab; no install copies, instance symlinks, or database objects were modified. Run `db2 "TERMINATE"` if needed.

#### Explanation:
- Inventorying `db2ls -c`, `db2licm -l`, custom `sqllib` plugins, active IPC segments, and `SYSCAT.PACKAGES` ahead of patching prevents the two most common fix-pack failures: stranded `db2fmp` locks during `db2iupdt` and Trial-license reversions on the new install copy.

---

## 9. Check Understanding

1. **Why is Out-of-Place Fix Pack installation (`installFixPack -p <new_path>`) strongly preferred over In-Place patching?**  
   *Answer:* Out-of-place patching installs binaries into a brand-new path while the production instance stays completely online, shrinking maintenance downtime to just the 1–2 minutes required for `db2stop` -> `db2iupdt` -> `db2start`. Moreover, keeping the old copy intact gives you an instant 2-minute rollback path via `db2iupdt`!

2. **In an HADR pair, which node must be patched FIRST during a rolling fix pack update, and why?**  
   *Answer:* Patch the **Standby FIRST**. A higher-fix-pack Standby can receive and replay logs from a lower-fix-pack Primary, and once it catches up (`PEER`), a planned `TAKEOVER HADR` shifts production onto the patched host with only seconds of client reconnect time—after which you patch the old Primary!

3. **What two database commands should always follow `db2iupdt` and `db2start` after applying a Fix Pack?**  
   *Answer:* `db2updv121 -d <DB>` (updates built-in catalog routines and system objects to the fix pack level) and `db2rbind <DB> -l <log> all` (revalidates and rebinds static SQL packages).

---

## 10. Look It Up Later

### Fix Pack Maintenance Quick Reference:
- [ ] Check copies & version: `/usr/local/bin/db2ls -c` & `db2level`.
- [ ] Stage out-of-place (online): `./installFixPack -p /opt/ibm/db2/V12.1_FP1 -l /tmp/fp1.log -y`.
- [ ] Stop cleanly (check `ps` & `ipcs`): `db2 force applications all && db2stop && ipclean`.
- [ ] Switch instance (`root`): `/opt/ibm/db2/V12.1_FP1/instance/db2iupdt -u db2fenc1 db2inst1`.
- [ ] Apply license if needed: `db2licm -a <file.lic>`.
- [ ] Start & update DB: `db2start && db2updv121 -d <DB> && db2rbind <DB> -l /tmp/rbind.log all`.
- [ ] HADR sequence: Standby first -> `PEER` -> `TAKEOVER HADR` -> Old Primary -> `db2updv121` + `db2rbind`.

### Related Lessons:
- [B-02: Installation Copies, Licensing, and Instance Lifecycle](../02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md)
- [G-03: HADR Setup, Takeover, Reintegration, and Failback](../07-hadr-replication-topologies/G-03-hadr-setup-takeover-reintegration-failback.md)
- [I-03: Db2 Upgrade Planning, Prechecks, and Fallback Limits](I-03-db2-upgrade-planning-prechecks-fallback.md)

### Authoritative References:
- [IBM Documentation: Applying fix packs to an instance](https://www.ibm.com/docs/en/db2/12.1?topic=pack-applying-fix-packs-instance)
- [IBM Documentation: db2iupdt — Update instances command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2iupdt-update-instances-command)
- [IBM Documentation: db2updv121 command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2updv121-update-database-version-mod-pack-fix-pack-command)
- [IBM Documentation: Fix list for Db2 Version 12.1](https://www.ibm.com/docs/en/db2/12.1?topic=releases-fix-list-version)
