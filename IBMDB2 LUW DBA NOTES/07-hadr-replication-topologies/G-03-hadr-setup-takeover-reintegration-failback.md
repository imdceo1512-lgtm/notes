# G-03: HADR Setup, Planned Takeover, Forced Takeover Gates, Reintegration, and Failback

```
Lesson ID: G-03
Domain: 07-hadr-replication-topologies
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Primary db2prim + Standby db2stby for LABDB)
Platform/Topology Notes:
  - Linux x86-64: Manual HADR takeover/failback; Pacemaker (`db2cm` integrated in 11.5.4+/12.1) or Tivoli SA MP for automated fencing/VIP failover.
  - AIX / Windows: Identical HADR DB CFG parameters, `START HADR`, and `TAKEOVER HADR` commands.
  - DPF / pureScale: pureScale HADR supports cluster-level `TAKEOVER HADR` from Standby cluster; DPF does not support HADR.
Required Authority: SYSADM, SYSCTRL, or SYSMAINT on both Primary and Standby instances.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Provision a Db2 HADR pair from scratch (backup -> restore -> `START HADR AS STANDBY` -> `AS PRIMARY`), execute zero-data-loss **Planned Takeover**, enforce strict **Fencing Gates** before **Forced Takeover (`BY FORCE`)** to prevent dual-primary **Split-Brain**, and determine when the old primary can **Reintegrate** vs. when it requires full **Reinitialization**.

**When to use:** Building new HA/DR pairs, rotating primary role for OS/fix-pack patching (`I-02`), executing emergency DR failover, or repairing a split-brain / diverged log chain after forced takeover.

**Safest first step:** Never issue `TAKEOVER HADR ... BY FORCE` until you have **verified the old Primary is powered off, fenced, or network-isolated (`STOP HADR` / `db2stop`)**—running two live Primaries creates irreversible data divergence!

---

## 2. Learn the Concept

### Planned Takeover vs. Forced Takeover & Split-Brain Fencing

```mermaid
stateDiagram-v2
    [*] --> HealthyPair: Prim (db2prim) <-> Stby (db2stby) in PEER
    
    HealthyPair --> PlannedSwitch: TAKEOVER HADR ON DB LABDB (Run on Standby)
    PlannedSwitch --> SwappedHealthy: Zero Data Loss! Roles swap automatically!

    HealthyPair --> PrimaryCrash: Primary Host / Region Dies
    PrimaryCrash --> FenceGate: MANDATORY GATE:\nConfirm Old Primary Fenced/Stopped!
    FenceGate --> ForcedSwitch: TAKEOVER HADR ON DB LABDB BY FORCE
    ForcedSwitch --> StandaloneNewPrim: New Primary Active (Old Primary Down)
    
    StandaloneNewPrim --> Reintegrate: Old Primary boots -> START HADR AS STANDBY\n(Succeeds ONLY if logs didn't diverge!)
    StandaloneNewPrim --> Reinit: Split-Brain / Diverged Logs!\nMust Restore Backup from New Primary!
```

### Critical Operational Concepts:
1. **Planned Takeover (`TAKEOVER HADR ON DATABASE LABDB`):**
   - Executed **on the Standby**.
   - Requires `HADR_STATE = PEER` (or `REMOTE_CATCHUP` in `SUPERASYNC`—though `SUPERASYNC` planned takeover still gracefully drains remaining buffers cleanly!).
   - Primary drains active transactions cleanly, ships the final commit marker, demotes itself to Standby, and promotes the Standby to Primary—**zero data loss, zero split-brain, and ready for instant failback**.
2. **Forced Takeover (`TAKEOVER HADR ON DATABASE LABDB BY FORCE [PEER WINDOW ONLY]`):**
   - Executed **on the Standby** when the Primary has crashed or is unreachable (`DISCONNECTED`).
   - Adding **`PEER WINDOW ONLY`** restricts forced takeover to succeed *only* if the pair is still inside `HADR_PEER_WINDOW` (guaranteeing zero committed-transaction loss if Primary died inside the peer window!).
   - **Split-Brain & Quorum Fencing (`QDevice` / `STONITH`):** If the old Primary was merely isolated by a network blip (still running and accepting writes from local clients!) and you run `BY FORCE` on Standby, **both hosts now believe they are `PRIMARY` (`Dual Primary` / Split-Brain)**! In Db2 12.1 Pacemaker clusters (`db2cm`), prevent split-brain by configuring a **3rd-host Quorum Device (`corosync-qnetd` `QDevice`)** or a **shared SCSI-3 PR tiebreaker disk** (`db2cm -set -tiebreaker -disk`) plus **STONITH** fencing so the minority node is fenced/halted before `TAKEOVER BY FORCE` runs!
3. **Reintegration vs. Reinitialization:**
   - **Reintegration:** After a clean crash where old Primary didn't diverge, run `START HADR ON DB LABDB AS STANDBY` on the old Primary. Db2 rolls back any uncommitted tail logs and catches up from the new Primary automatically!
   - **Reinitialization:** If old Primary accepted divergent writes during a split-brain (or moved onto a different log chain), `START HADR AS STANDBY` fails—you **must** take a fresh backup of the new Primary and `RESTORE` onto the old Primary (`REINITIALIZE`).

---

## 3. Choose an Approach

| Operation | Exact Command (Run on Standby) | Preconditions | Data-Loss / Split-Brain Risk |
|---|---|---|---|
| **Planned Role Swap** | `TAKEOVER HADR ON DB LABDB` | Both hosts up, `PEER` (or `REMOTE_CATCHUP` for `SUPERASYNC`) | **Zero data loss**; zero split-brain |
| **Zero-Loss Automated Failover** | `TAKEOVER HADR ON DB LABDB BY FORCE PEER WINDOW ONLY` | Inside `HADR_PEER_WINDOW`, old Primary fenced by Pacemaker/TSAMP | Zero committed-tx loss if `SYNC`/`NEARSYNC` |
| **Emergency DR Takeover** | `TAKEOVER HADR ON DB LABDB BY FORCE` | Old Primary **verified dead/fenced**; business approves RPO loss if `ASYNC`/`DISCONNECTED` | Potential loss of unshipped logs (`HADR_LOG_GAP`); high split-brain risk if unfenced! |

---

## 4. Understand the Lifecycle

### Setup Lifecycle
```
Backup Primary (Online/Offline) -> Restore onto Standby (Do NOT ROLLFORWARD COMPLETE!) ->
Set HADR_* DB CFG on both hosts (symmetric LOCAL/REMOTE host+svc) ->
Run START HADR ON DB LABDB AS STANDBY (on Standby) ->
Run START HADR ON DB LABDB AS PRIMARY (on Primary) -> Verify PEER state!
```

### Takeover & Failback Lifecycle
```
[Precheck] Verify db2pd -hadr (PEER, LOG_GAP=0) ->
[Takeover] Run TAKEOVER HADR ON DB LABDB on Standby ->
[Verify]   Check db2pd -hadr on both + App ACR reconnects + Write smoke test ->
[Failback] Wait for old Primary to reintegrate & reach PEER -> Run TAKEOVER HADR on original Primary!
```

---

## 5. Do the Work

### Branch 1: Initial HADR Setup (Primary + Standby)
*Target:* Primary (`192.0.2.10`) & Standby (`192.0.2.11`)  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` / `SYSCTRL` / `SYSMAINT`

#### Step 1: Precheck Network, Ports & Archive Logging
```bash
# Verify port 55000 (HADR TCP port, separate from client port 50000!) is open in firewalld on both hosts
nc -zv 192.0.2.11 55000
```

#### Step 2: Backup Primary & Restore Standby (Leave in `ROLLFORWARD PENDING`!)
```bash
# On Primary: Ensure LOGINDEXBUILD ON & take online/offline backup
db2 "UPDATE DB CFG FOR LABDB USING LOGINDEXBUILD ON"
db2 "BACKUP DATABASE LABDB ONLINE TO /db2bkp COMPRESS INCLUDE LOGS"
# Copy .001 backup image to Standby /db2bkp/

# On Standby: Restore backup (Do NOT run ROLLFORWARD COMPLETE!)
db2 "RESTORE DATABASE LABDB FROM /db2bkp TAKEN AT 20261210100000 WITHOUT PROMPTING"
```

#### Step 3: Configure Symmetric `HADR_*` Parameters & Start HADR
```bash
# On PRIMARY (192.0.2.10):
db2 "UPDATE DB CFG FOR LABDB USING \
     HADR_LOCAL_HOST 192.0.2.10 HADR_LOCAL_SVC 55000 \
     HADR_REMOTE_HOST 192.0.2.11 HADR_REMOTE_SVC 55000 \
     HADR_REMOTE_INST db2inst1 HADR_SYNCMODE NEARSYNC \
     HADR_TIMEOUT 120 HADR_PEER_WINDOW 300 LOGINDEXBUILD ON"
db2 "UPDATE ALTERNATE SERVER FOR DATABASE LABDB USING HOSTNAME 192.0.2.11 PORT 50000"

# On STANDBY (192.0.2.11):
db2 "UPDATE DB CFG FOR LABDB USING \
     HADR_LOCAL_HOST 192.0.2.11 HADR_LOCAL_SVC 55000 \
     HADR_REMOTE_HOST 192.0.2.10 HADR_REMOTE_SVC 55000 \
     HADR_REMOTE_INST db2inst1 HADR_SYNCMODE NEARSYNC \
     HADR_TIMEOUT 120 HADR_PEER_WINDOW 300 LOGINDEXBUILD ON"
db2 "UPDATE ALTERNATE SERVER FOR DATABASE LABDB USING HOSTNAME 192.0.2.10 PORT 50000"

# Start Standby FIRST, then Primary:
# On STANDBY:
db2 "START HADR ON DATABASE LABDB AS STANDBY"
# On PRIMARY:
db2 "START HADR ON DATABASE LABDB AS PRIMARY"
```

---

### Branch 2: Planned Takeover & Failback
```bash
# 1. Precheck on Standby: Confirm PEER state & zero gap
db2pd -db LABDB -hadr | grep -iE "HADR_ROLE|HADR_STATE|HADR_CONNECT_STATUS|HADR_LOG_GAP"

# 2. Execute Planned Takeover ON STANDBY:
db2 "TAKEOVER HADR ON DATABASE LABDB"

# 3. Postcheck on BOTH hosts + App smoke test:
db2pd -db LABDB -hadr | grep -iE "HADR_ROLE|HADR_STATE"
db2 "CONNECT TO LABDB" && db2 "SELECT CURRENT SERVER FROM SYSIBM.SYSDUMMY1" && db2 "CONNECT RESET"

# 4. Failback later (Run ON original Primary, which is now STANDBY in PEER state):
db2 "TAKEOVER HADR ON DATABASE LABDB"
```

---

### Branch 3: Forced Takeover Gate & Reintegration
```bash
# 1. MANDATORY FENCE GATE: Confirm old Primary is dead or fenced (power off / db2stop / network fenced)!
# 2. On Standby, execute Forced Takeover:
db2 "TAKEOVER HADR ON DATABASE LABDB BY FORCE"

# 3. Verify new Primary accepts writes:
db2 "CONNECT TO LABDB" && db2 "INSERT INTO app.heartbeat VALUES (CURRENT TIMESTAMP)" && db2 "CONNECT RESET"

# 4. When old Primary recovers, attempt Reintegration AS STANDBY (NEVER start AS PRIMARY!):
# On OLD PRIMARY:
db2 "START HADR ON DATABASE LABDB AS STANDBY"
```

#### Rollback / Escalation Boundary (All HADR Role Changes)
- **Planned Takeover Rollback:** Wait for the former Primary (now Standby) to reach `HADR_STATE = PEER` (`HADR_LOG_GAP = 0`), then execute `db2 "TAKEOVER HADR ON DATABASE LABDB"` on the former Primary to fail back with zero data loss.
- **Forced Takeover / Reintegration Escalation:** If `START HADR ... AS STANDBY` fails with `SQL1768N` (diverged log chain / split-brain), **stop immediately**—never force `START HADR AS PRIMARY`. Isolate the unwanted Primary (`FORCE APPLICATIONS ALL` -> `DEACTIVATE DB`), escalate to the incident lead to reconcile any divergent rows, and reinitialize the Standby from a fresh `BACKUP` + `RESTORE`.

---

## 6. Worked Example

### Realistic Scenario: Planned Takeover for Linux Kernel Patching
We swap `LABDB` from `db2prim` to `db2stby` with zero data loss so `db2prim` can be rebooted cleanly.

```bash
# On db2stby (Current STANDBY):
[db2inst1@db2stby ~]$ db2pd -db LABDB -hadr | grep -E "HADR_ROLE|HADR_STATE|LOG_GAP"
                            HADR_ROLE = STANDBY
                           HADR_STATE = PEER
                    HADR_LOG_GAP(bytes) = 0

[db2inst1@db2stby ~]$ db2 "TAKEOVER HADR ON DATABASE LABDB"
DB20000I  The TAKEOVER HADR ON DATABASE command completed successfully.

[db2inst1@db2stby ~]$ db2pd -db LABDB -hadr | grep -E "HADR_ROLE|HADR_STATE|HADR_CONNECT_STATUS"
                            HADR_ROLE = PRIMARY
                           HADR_STATE = PEER
                  HADR_CONNECT_STATUS = CONNECTED

# On db2prim (Now STANDBY):
[db2inst1@db2prim ~]$ db2pd -db LABDB -hadr | grep -E "HADR_ROLE|HADR_STATE|HADR_CONNECT_STATUS"
                            HADR_ROLE = STANDBY
                           HADR_STATE = PEER
                  HADR_CONNECT_STATUS = CONNECTED
```

**Interpretation:**
- `TAKEOVER HADR` swapped roles cleanly in seconds; `db2stby` is now `PRIMARY` in `PEER` state and `db2prim` is `STANDBY`.
- Clients using ACR (`SQL30108N`) automatically reconnected to `db2stby`. `db2prim` can now safely run `db2stop` and patch Linux.

---

## 7. Diagnose Problems

### Issue 1: Dual-Primary Split-Brain (`SQL1768N` / Both Hosts Report `HADR_ROLE = PRIMARY`)
- **Symptom:** After an unfenced `TAKEOVER ... BY FORCE`, `db2pd -hadr` on *both* `db2prim` and `db2stby` reports `HADR_ROLE = PRIMARY` and `HADR_STATE = DISCONNECTED`, and clients wrote rows to *both* hosts!
- **Evidence Collection:**
  ```bash
  db2pd -db LABDB -hadr   # Run on BOTH hosts!
  db2 "LIST HISTORY ... " # Check log chain divergence
  ```
- **Diagnostic Signature:** Both nodes show `PRIMARY` + `DISCONNECTED`; `db2diag.log` on reintegration attempt logs `SQL1768N` / log stream mismatch (`rc=7` or diverged LSNs).
- **Root Cause:** Forced takeover executed while old Primary was still online and reachable by clients (missing fencing gate).
- **Safe Correction:**
  1. Immediately stop/isolate the unwanted Primary (`FORCE APPLICATIONS ALL && DEACTIVATE DB LABDB`) to halt further divergence.
  2. Reconcile any unique transactions written to the old Primary manually (via `EXPORT`/query diff if needed).
  3. **Reinitialize** the old Primary from scratch: take a fresh `BACKUP DATABASE LABDB ONLINE` from the surviving Primary and `RESTORE` it onto the old Primary -> `START HADR AS STANDBY`.
- **Recheck:** Confirm `db2pd -hadr` shows one `PRIMARY`, one `STANDBY`, and `PEER` state.
- **Unsafe Fix to Avoid:** Never run `START HADR AS PRIMARY` on a recovered host without verifying the partner isn't already `PRIMARY`!

### Issue 2: `SQL1768N rc=7` `START HADR AS STANDBY` Fails Because Database Is Already Rollforwarded/Opened
- **Symptom:** During HADR setup, running `START HADR ON DB LABDB AS STANDBY` fails with `SQL1768N Unable to start HADR. Reason code = "7"` (or `rc=5` database in wrong state).
- **Evidence Collection:**
  ```bash
  db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"
  ```
- **Diagnostic Signature:** `Rollforward status = not pending` on the Standby!
- **Root Cause:** The DBA ran `ROLLFORWARD DATABASE LABDB ... COMPLETE` after restoring the backup onto the Standby. Once `COMPLETE` runs, the database starts a new Log Chain (`C0000001`) and **cannot** join HADR as a Standby!
- **Safe Correction:**
  1. Re-run `RESTORE DATABASE LABDB FROM /db2bkp ...` on the Standby and leave it in **`ROLLFORWARD PENDING`** (`DB pending`).
  2. Run `START HADR ON DATABASE LABDB AS STANDBY` immediately (without running `ROLLFORWARD COMPLETE`).
- **Recheck:** Confirm `db2pd -hadr` shows `STANDBY` transitioning through `REMOTE_CATCHUP` to `PEER`.
- **Unsafe Fix to Avoid:** Never run `ROLLFORWARD ... COMPLETE` on a database intended to become an HADR Standby.

---

## 8. Practice

### Guided Lab: Verify HADR Setup Sequence and Pre-Takeover Verification Gates

#### Lab Objectives:
1. Validate symmetric HADR configuration checklist on `LABDB`.
2. Practice the exact pre-takeover verification gates (`PEER`, `CONNECTED`, `LOG_GAP=0`, Fencing check).
3. Verify ACR `UPDATE ALTERNATE SERVER` settings.

#### Step-by-Step Procedure:
```bash
# 1. Inspect HADR DB CFG and Alternate Server readiness on LABDB
db2 "GET DB CFG FOR LABDB" | grep -iE "HADR_|LOGINDEXBUILD"
db2 "LIST DB DIRECTORY" | grep -iE "Database alias|Alternate"

# 2. Run Pre-Takeover Checklist Gate (Dry-Run Validation)
db2pd -db LABDB -hadr | grep -iE "HADR_ROLE|HADR_STATE|HADR_CONNECT_STATUS|HADR_LOG_GAP"

# 3. Verify Standby listener port reachability (substitute peer host/port)
ss -tulpn | grep 50000
```

**Expected Result:** Pre-takeover gate verifies every prerequisite (`HADR_STATE`, `LOG_GAP`, `LOGINDEXBUILD`, `ALTERNATE SERVER`) before any role change is attempted.

#### Safe Failure Drill:
- Test the Pre-Takeover Gate against a non-`PEER` or standalone `LABDB`: when `HADR_STATE != PEER` or `HADR_LOG_GAP > 0` (or `Alternate Server` is blank), the gate evaluates to **NO-GO**—confirming you must abort a planned takeover rather than forcing `BY FORCE` on an unfenced pair.

#### Cleanup / Reset:
- Read-only pre-takeover validation lab; no HADR roles, backups, or configuration parameters were altered. Run `db2 "TERMINATE"` if a CLP backend process was started.

#### Explanation:
- Verifying `HADR_STATE = PEER`, `HADR_LOG_GAP = 0`, `LOGINDEXBUILD = ON`, and `ALTERNATE SERVER` before issuing `TAKEOVER HADR` guarantees zero-loss role swaps and ensures clients reconnect automatically via ACR.

---

## 9. Check Understanding

1. **After restoring a Primary backup onto a new Standby server, why must you NOT run `ROLLFORWARD DATABASE ... COMPLETE` before running `START HADR AS STANDBY`?**  
   *Answer:* Issuing `ROLLFORWARD COMPLETE` closes the log chain, increments the log chain ID (`C0000001`), and opens the database as an independent standalone database—making it incompatible with the Primary's active log stream (`SQL1768N`). The Standby must remain in `ROLLFORWARD PENDING` so `START HADR AS STANDBY` can connect and continuously replay Primary logs.

2. **What causes HADR Split-Brain (Dual Primary), and what mandatory step prevents it before running `TAKEOVER HADR BY FORCE`?**  
   *Answer:* Split-brain occurs when an operator forces takeover on the Standby while the old Primary is still running and accepting application writes (e.g. during a partial network partition). You prevent it by enforcing a **Fencing Gate**: confirming the old Primary is powered off, `db2stop`ped, or network-fenced (STONITH) before running `BY FORCE`.

3. **When can a crashed old Primary reintegrate via `START HADR AS STANDBY`, and when must you reinitialize via full `BACKUP` + `RESTORE`?**  
   *Answer:* If the old Primary crashed cleanly without accepting divergent writes after the Standby took over, running `START HADR AS STANDBY` automatically rolls back any uncommitted tail logs and reintegrates it cleanly. If split-brain occurred (divergent committed transactions on old Primary) or logs were lost before Standby caught up, reintegration fails and you must restore a fresh backup from the new Primary.

---

## 10. Look It Up Later

### HADR Setup & Takeover Quick Reference:
- [ ] Setup Standby: `RESTORE DB <DB> ...` (NO `ROLLFORWARD COMPLETE`!) -> `START HADR ON DB <DB> AS STANDBY`.
- [ ] Setup Primary: `START HADR ON DB <DB> AS PRIMARY`.
- [ ] Planned Takeover (on Standby in `PEER`): `db2 "TAKEOVER HADR ON DATABASE <DB>"`.
- [ ] Forced Takeover (ONLY after fencing old Primary!): `db2 "TAKEOVER HADR ON DATABASE <DB> BY FORCE [PEER WINDOW ONLY]"`.
- [ ] Reintegrate old Primary: `db2 "START HADR ON DATABASE <DB> AS STANDBY"`.
- [ ] Configure ACR: `UPDATE ALTERNATE SERVER FOR DB <DB> USING HOSTNAME <alt> PORT <port>`.

### Related Lessons:
- [D-03: Client Catalogs, Drivers, and Automatic Client Reroute](../04-security-connectivity/D-03-client-catalogs-drivers-acr-wlb.md)
- [G-02: HADR Roles, States, Sync Modes, and Queues](G-02-hadr-roles-states-sync-modes-queues.md)
- [G-04: HADR Delay, Transport vs Replay Diagnosis](G-04-hadr-delay-transport-replay-diagnosis.md)
- [K-03: Availability/Change Practicum: HADR, Upgrade, and Rollback](../11-senior-dba-capstone/K-03-availability-change-practicum-hadr-upgrade.md)

### Authoritative References:
- [IBM Documentation: Switching database roles in HADR](https://www.ibm.com/docs/en/db2/12.1?topic=hadr-switching-database-roles-in-high-availability-disaster-recovery)
- [IBM Documentation: TAKEOVER HADR command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-takeover-hadr-command)
