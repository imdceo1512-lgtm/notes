# K-03: Availability/Change Practicum: HADR, Upgrade, Failover, and Rollback Decisions

```
Lesson ID: K-03
Domain: 11-senior-dba-capstone
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Integrating Domains G & I)
Platform/Topology Notes:
  - Integrates HADR takeover/fencing/split-brain recovery (`G-02`–`G-04`), Rolling Fix Packs (`I-02`), Major Upgrades (`I-03`), and Change Stop Gates (`I-01`).
  - Covers both Standalone+HADR and pureScale rolling maintenance gates.
Required Authority: SYSADM / SYSCTRL / SYSMAINT + OS `root` (for `db2iupdt`/`db2iupgrade`/fencing).
Verification Status: Reference-checked against IBM Db2 12.1 HADR & upgrade docs; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Make correct, high-stakes **Go / No-Go / Rollback** decisions under fault-injected availability and change scenarios—**1) HADR Planned vs. Forced Takeover with Split-Brain Fencing**, **2) Rolling Fix Pack Update Fault Mid-Flight**, and **3) Major Version Upgrade (`db2ckupgrade` -> `UPGRADE DATABASE`) Rollback Limits**.

**When to use:** Change Advisory Board (CAB) reviews, failover runbook drills, and live maintenance window command.

**Safest first step:** Always identify which side of a **One-Way Gate** you are standing on before acting: `PEER` planned takeover and out-of-place Fix Pack `db2iupdt` are **fast & reversible**, whereas unfenced `BY FORCE` risks split-brain and `UPGRADE DATABASE` is **strictly one-way**!

---

## 2. Learn the Concept

### Decision Gates for High-Availability & Change Windows

```mermaid
flowchart TD
    D1{"Scenario 1:\nPrimary Unreachable\n(HADR DISCONNECTED)"} --> G1{"Is Old Primary\nVerified Dead / Fenced?"}
    G1 -->|"No (Network Flaky!)"| Wait1["HOLD! Do NOT run BY FORCE!\nVerify host/power/STONITH first!"]
    G1 -->|"Yes (Fenced / Off)"| Force1["Execute TAKEOVER HADR BY FORCE\nVerify New Primary + ACR"]

    D2{"Scenario 2:\nRolling Fix Pack\nStandby Patched -> Error!"} --> G2{"Did Takeover Happen Yet?"}
    G2 -->|"No (Primary Still Base FP)"| RollFP["Primary Untouched!\ndb2iupdt Standby back to Base FP"]
    G2 -->|"Yes (New FP is Primary)"| FailbackFP["Takeover back to Old Primary (Base FP)\nthen revert Standby copy"]

    D3{"Scenario 3:\nMajor Upgrade 11.5->12.1\nApp Test Fails!"} --> G3{"Did UPGRADE DATABASE Run?"}
    G3 -->|"No (Only db2iupgrade ran)"| FastBack["Re-attach 11.5 Instance -> db2start"]
    G3 -->|"Yes (12.1 Catalogs Altered)"| Restore115["ONE-WAY GATE CROSSED!\nDrop 12.1 -> Recreate 11.5 -> RESTORE 11.5 Offline Backup"]
```

### Critical Senior Decision Rules:
1. **The Fencing Mandate:** Never run `TAKEOVER HADR ... BY FORCE` solely because `ssh` or `ping` from your laptop timed out! Verify out-of-band console (iLO/iDRAC/AWS EC2 status/hypervisor) or Pacemaker STONITH confirms the old Primary is halted/fenced before promoting Standby.
2. **Standby-First Rolling Fix Pack Advantage:** Because you patch Standby first while Primary serves live traffic (`I-02`), any binary/license/plugin failure on Standby has **zero production outage**—simply stop and revert Standby!
3. **The Upgrade Point-of-No-Return:** Never start `UPGRADE DATABASE` unless you have **(a)** `DBT5508I` from `db2ckupgrade`, **(b)** a `db2ckbkp`-verified offline backup on the old release, and **(c)** enough remaining window (`T_end - T_now > T_restore`) to actually execute the fallback restore if acceptance fails!

---

## 3. Choose an Approach

| Decision Scenario | Go Criteria | No-Go / Rollback Trigger | Mandatory Proof Before Proceeding |
|---|---|---|---|
| **Planned HADR Takeover** | `HADR_STATE = PEER`, `LOG_GAP = 0`, ACR verified | `REMOTE_CATCHUP` with large `LOG_GAP` or missing Standby firewall/keystore | `db2pd -hadr` on **both** hosts |
| **Forced HADR Takeover** | Old Primary **confirmed dead/fenced**; business approves RPO if `ASYNC` | Old Primary reachable by clients (split-brain risk!) | Hypervisor/BMC power-off or STONITH proof |
| **Rolling Fix Pack (`I-02`)** | Out-of-place copy staged + `db2licm -l` valid + Standby joins `PEER` | `db2updv121` or app canary fails on patched host before `TAKEOVER` | `db2level` + `db2pd -hadr` |
| **Major Upgrade (`I-03`)** | `db2ckupgrade` = `DBT5508I` + `db2ckbkp` offline backup OK + time > restore RTO | Time remaining `< T_restore` or `db2ckupgrade` shows unresolved errors | `db2ckbkp` pass + Stop Clock check |

---

## 4. Understand the Lifecycle

```
[ Gate 1: Pre-Change Readiness ]   Verify backups, db2ckupgrade, fencing, and Stop Clock.
[ Gate 2: Standby / Canary Step ]  Apply change to non-Primary first -> Validate health.
[ Gate 3: Cutover / Takeover ]     Swap traffic / run one-way step ONLY if Gate 2 green.
[ Gate 4: Acceptance & Decision ]  Pass smoke/perf tests -> Close; OR Fail -> Execute pre-tested rollback!
```

---

## 5. Do the Work

### Branch 1: Execute Pre-Takeover & Pre-Upgrade Decision Gate Checklist
*Target:* Primary & Standby Hosts  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM`

#### Step 1: Run HADR Pre-Takeover Go/No-Go Check
```bash
# Verify HADR state, sync mode, log gap, and replay gap before any planned takeover
db2pd -db LABDB -hadr | grep -iE "HADR_ROLE|HADR_STATE|HADR_SYNCMODE|HADR_CONNECT_STATUS|HADR_LOG_GAP|STANDBY_SPOOL"

# Confirm Alternate Server (ACR) is registered symmetrically
db2 "GET DB CFG FOR LABDB" | grep -i "ALTERNATE"
```

#### Step 2: Run Pre-Upgrade Stop-Clock & Backup Verification Gate
```bash
# 1. Verify pre-upgrade offline backup passes FULL CRC check (not just -h!)
db2ckbkp /db2bkp/LABDB.0.db2inst1.DBPART000.*.001

# 2. Verify db2ckupgrade log ended with DBT5508I
grep -E "DBT5508I|DBT55.*E" /tmp/ckupg.log

# 3. Verify remaining maintenance window exceeds measured restore RTO (from F-09/K-02!)
date -u
```

#### Step 3: Expected Result
- Every gate outputs explicit verifiable evidence (`PEER`, `LOG_GAP=0`, `Image Verification Complete - successful`, `DBT5508I`) before crossing any cutover or one-way boundary.

#### Step 4: Rollback / Escalation Boundary
- **Read-only gate boundary:** Steps 1–2 only inspect HADR state, backup CRC integrity, and `db2ckupgrade` logs without modifying instance or database state.
- **Stop / Escalation boundary:** If `HADR_STATE != PEER` (for planned takeover), `db2ckbkp` fails, `DBT5508I` is missing, or remaining window `< T_restore`, declare **NO-GO** immediately and escalate to the Change Advisory Board / engineering lead rather than crossing any one-way gate.

---

## 6. Worked Example

### Realistic Scenario: 3 High-Stakes Go/No-Go Calls in One Maintenance Weekend
1. **Call 1 (01:10 UTC — HADR Takeover Alert):** Primary `db2prim` stops answering SSH from the jumpbox. `db2pd -hadr` on `db2stby` shows `HADR_CONNECT_STATUS = DISCONNECTED`. Should you immediately run `TAKEOVER HADR ON DB LABDB BY FORCE`?  
   - **Decision:** **NO-GO until fenced!** Checking vCenter/BMC reveals `db2prim` only lost the management jumpbox VLAN—the app VLAN is still up and writing orders to `db2prim`! Running `BY FORCE` would have caused split-brain. Fixing the jumpbox route saved production.
2. **Call 2 (02:20 UTC — Rolling Fix Pack):** You installed FP1 out-of-place on `db2stby` and ran `db2iupdt`. On `db2start`, `SQL5043N` (TLS failed!) appears because the new copy missed a GSKit path. Primary `db2prim` is still running 100% healthy!  
   - **Decision:** **ROLLBACK STANDBY ONLY.** Because `TAKEOVER` hasn't happened, Primary never noticed! Revert `db2stby` via `/opt/ibm/db2/V12.1/instance/db2iupdt db2inst1` in 60 seconds and reschedule after fixing the TLS staging script.
3. **Call 3 (03:40 UTC — Major 11.5 -> 12.1 Upgrade):** Window ends at `05:00 UTC`. `db2ckupgrade` previously passed, offline backup took 45 minutes (`T_restore = 45m`), and `db2iupgrade` + `UPGRADE DATABASE` succeeded at `03:30 UTC`. At `03:50 UTC`, the app test fails with `SQL0551N` on a missing custom grant!  
   - **Decision:** **DO NOT PANIC-RESTORE YET!** Diagnose first: `SQL0551N` is fixable online in 2 minutes (`GRANT` / `db2rbind`), whereas restoring the 11.5 backup takes 45 minutes and leaves zero buffer before `05:00`. Fix the missing grant, verify app tests pass at `04:05`, and close cleanly! (Reserve full restore rollback strictly for unrecoverable corruption or engine regressions before the `04:15` Stop Clock!).

---

## 7. Diagnose Problems

### Issue 1: Unplanned Split-Brain Detected After Emergency Failover
- **Symptom:** Both `db2prim` and `db2stby` accepted writes for 12 minutes while WAN was partitioned.
- **Evidence Collection:** `db2pd -db LABDB -hadr` on both hosts + application transaction logs during the 12-minute window.
- **Safe Correction:**
  1. Immediately quiesce/stop the unwanted node (`DEACTIVATE DB`) so divergence stops growing.
  2. Keep the authoritative Primary live; extract orphaned 12-minute rows from the demoted node via `EXPORT`/SQL diff and merge safely if business requires.
  3. Reinitialize the demoted node from a fresh online backup of the surviving Primary -> `START HADR AS STANDBY`.
- **Recheck:** `db2pd -hadr` confirms 1 Primary, 1 Standby, `PEER` state.
- **Unsafe Fix to Avoid:** Never leave both nodes running as `PRIMARY` or attempt manual `START HADR AS STANDBY` expecting Db2 to magically merge diverged committed rows!

### Issue 2: Upgrade Stopped Past Stop-Clock With Broken App Performance
- **Symptom:** `UPGRADE DATABASE` finished, but critical checkout queries regressed 10x and cannot be tuned before business open; Stop Clock (`04:15`) hits.
- **Evidence Collection:** Confirm pre-upgrade `11.5` offline backup (`db2ckbkp`) and `db2cfexp` profile exist.
- **Safe Correction:** Trigger pre-approved fallback: stop 12.1 instance, drop 12.1 DB/instance, recreate 11.5 instance (`11.5/instance/db2icrt`), import `db2cfexp` profile, and `RESTORE DATABASE` from the verified 11.5 offline backup (`I-03`).
- **Recheck:** `db2level` confirms 11.5, app smoke test passes before `05:00`.
- **Unsafe Fix to Avoid:** Never try to run `11.5/instance/db2iupdt` against a database that already ran `12.1 UPGRADE DATABASE`—it fails immediately due to catalog incompatibility!

---

## 8. Practice

### Guided Lab: Dry-Run the K-03 Change & Failover Gate Matrix

#### Lab Objectives:
1. Run the HADR + Upgrade Go/No-Go verification commands against `LABDB`.
2. Calculate your exact `Stop_Time = Window_End - Measured_Restore_RTO` using `K-02` timing.

#### Step-by-Step Procedure:
```bash
# 1. Verify current Db2 level, license, and HADR readiness
db2level
db2licm -l | grep -E "Product name|Status"
db2pd -db LABDB -hadr | head -n 20

# 2. Verify pre-change backup & package hygiene
db2 "LIST HISTORY BACKUP ALL FOR LABDB" | tail -n 10
db2 "CONNECT TO LABDB"
db2 "SELECT COUNT(*) AS INVALID_PKGS FROM SYSCAT.PACKAGES WHERE VALID != 'Y'"
db2 "SELECT COUNT(*) AS PENDING_TABS FROM SYSCAT.TABLES WHERE STATUS != 'N'"
db2 "CONNECT RESET"
```

**Expected Result:** Clean readiness audit demonstrating exact gate inputs before approving any failover or upgrade window.

#### Safe Failure Drill:
Simulate a Stop-Clock **NO-GO** gate check (remaining window = 30 minutes vs. measured restore RTO = 45 minutes) and inspect HADR gate behavior on a non-PEER/standalone database:
```bash
python3 - << 'EOF'
window_remaining_min = 30
measured_restore_rto_min = 45
smoke_test_min = 10
margin = window_remaining_min - (measured_restore_rto_min + smoke_test_min)
print(f"Stop-Clock Margin: {margin} min -> Decision: {'GO' if margin > 0 else 'NO-GO (abort before UPGRADE DATABASE!)'}")
EOF
db2pd -db LABDB -hadr | grep -iE "HADR_STATE|not activated|not enabled" || true
```

#### Cleanup / Reset:
```bash
db2 "CONNECT RESET" >/dev/null 2>&1 || true
db2 terminate >/dev/null 2>&1 || true
```
*(Read-only readiness audit; no HADR state, binaries, or database catalogs were modified.)*

#### Explanation:
Evaluating `HADR_STATE`, `db2ckbkp`, `SYSCAT.PACKAGES`, and the Stop-Clock margin *before* crossing one-way gates (`TAKEOVER HADR BY FORCE` or `UPGRADE DATABASE`) enforces objective Go/No-Go discipline and guarantees fallback remains feasible inside the maintenance window.

---

## 9. Check Understanding

1. **Before running `TAKEOVER HADR ON DB LABDB BY FORCE`, why is "ping failed from my laptop" NOT sufficient evidence to proceed?**  
   *Answer:* A management network blip can hide a live Primary that is still processing real application transactions on its app VLAN. Promoting Standby without verifying the old Primary is dead or fenced causes **Split-Brain** (two active Primaries diverging irreversibly).

2. **In a rolling Fix Pack update on an HADR pair, why is reverting a failure *before* `TAKEOVER HADR` drastically simpler than reverting *after*?**  
   *Answer:* Before takeover, only the Standby was touched while the Primary remained untouched serving traffic—reverting Standby takes one `db2iupdt` command back to the old install copy with zero client outage.

3. **What determines the exact latest Stop Time (`Point of No Return`) for a major Db2 version upgrade window?**  
   *Answer:* `Window_End - (Measured_Fallback_Restore_RTO + App_Smoke_Test_Time)`. Once `UPGRADE DATABASE` runs, fallback requires dropping 12.1 and restoring the pre-upgrade offline backup—so you must reserve the full measured restore time before business open!

---

## 10. Look It Up Later

### Senior Availability & Change Gate Checklist:
- [ ] **Planned Takeover:** Verify `PEER`, `LOG_GAP = 0`, `ACR`, Keystore -> `TAKEOVER HADR` on Standby.
- [ ] **Forced Takeover:** **Fencing proof mandatory** -> `TAKEOVER HADR BY FORCE` -> reintegrate/reinit old Primary.
- [ ] **Rolling Fix Pack:** Stage out-of-place -> Patch Standby -> `PEER` -> `TAKEOVER` -> Patch Old Primary -> `db2updv121` + `db2rbind`.
- [ ] **Major Upgrade:** `db2ckupgrade` (`DBT5508I`) + Verified Offline Backup + Stop Clock -> `db2iupgrade` -> `UPGRADE DATABASE` -> `db2rbind`.

### Related Lessons:
- [G-03: HADR Setup, Takeover, Reintegration, and Failback](../07-hadr-replication-topologies/G-03-hadr-setup-takeover-reintegration-failback.md)
- [I-01: Production Change Design, Blast Radius, and Rollback](../09-change-upgrades-migration-architecture/I-01-production-change-design-blast-radius-rollback.md)
- [I-02: Fix Packs, Software Maintenance, and Install Copies](../09-change-upgrades-migration-architecture/I-02-fix-packs-install-copies-topology-sequencing.md)
- [I-03: Db2 Upgrade Planning, Prechecks, and Fallback Limits](../09-change-upgrades-migration-architecture/I-03-db2-upgrade-planning-prechecks-fallback.md)

### Authoritative References:
- [IBM Documentation: High availability disaster recovery (HADR)](https://www.ibm.com/docs/en/db2/12.1?topic=hadr-high-availability-disaster-recovery)
- [IBM Documentation: TAKEOVER HADR command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-takeover-hadr-command)
- [IBM Documentation: UPGRADE DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-upgrade-database-command)
