# G-02: HADR Roles, States, Synchronization Modes, Queues, and Guarantees

```
Lesson ID: G-02
Domain: 07-hadr-replication-topologies
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Primary + Standby HADR pair for LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical HADR roles, states, 4 synchronization modes, spooling (`HADR_SPOOL_LIMIT`), and `DB2_HADR_ROS` Reads on Standby.
  - DPF / pureScale: HADR is **not** supported on DPF (use storage/Q Rep); HADR **is** supported on pureScale (cluster-to-cluster HADR, `ASYNC`/`SUPERASYNC` recommended).
Required Authority: SYSMON (to query `MON_GET_HADR` / `db2pd -hadr`); SYSADM/SYSCTRL/SYSMAINT (to configure/start/stop HADR).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Master Db2 HADR's three roles (`PRIMARY`, `STANDBY`, `STANDARD`), five operational states (`PEER`, `REMOTE_CATCHUP`, `REMOTE_CATCHUP_PENDING`, `LOCAL_CATCHUP`, `DISCONNECTED`), and four synchronization modes (**`SYNC`**, **`NEARSYNC`**, **`ASYNC`**, **`SUPERASYNC`**)—along with log buffers, **Standby Spooling (`HADR_SPOOL_LIMIT`)**, and **Reads on Standby (`DB2_HADR_ROS`)**.

**When to use:** Choosing the right `HADR_SYNCMODE` for LAN vs WAN pairs, verifying zero-data-loss peer protection before planned maintenance, enabling read-only reporting on standby, or diagnosing HADR state transitions.

**Safest first step:** Inspect live HADR role, state, sync mode, and log gap non-destructively using `db2pd -db LABDB -hadr` and `SELECT * FROM TABLE(MON_GET_HADR(-2))`.

---

## 2. Learn the Concept

### HADR Sync Modes: Commit ACK Guarantees vs. Latency

Every HADR synchronization mode defines **exactly when the Primary allows an application `COMMIT` to return success** relative to shipping log records to the Standby:

```mermaid
sequenceDiagram
    autonumber
    participant App as App COMMIT
    participant Prim as Primary (Log Buffer -> Disk -> db2hadrp)
    participant Net as TCP/IP Network
    participant Stby as Standby (db2hadrs -> Receive Buffer -> Disk)

    Note over App,Stby: SYNC: Primary Disk + Standby Disk ACK (Slowest, Max Durability)
    Note over App,Stby: NEARSYNC: Primary Disk + Standby Memory ACK (Zero RPO on single-host crash, Fast!)
    Note over App,Stby: ASYNC: Primary Disk + Primary TCP Send ACK (WAN-safe, small RPO)
    Note over App,Stby: SUPERASYNC: Primary Disk ONLY (Never blocks Primary, NO PEER state)

    App->>Prim: COMMIT
    Prim->>Prim: Flush Primary Active Log to Disk
    Prim->>Net: Send Log Page via TCP
    Net->>Stby: Receive into Standby Log Receive Buffer
    Stby-->>Prim: NEARSYNC ACK (from RAM!)
    Stby->>Stby: Write to Standby Disk / Spool
    Stby-->>Prim: SYNC ACK (from Disk!)
    Prim-->>App: Return SQLCODE 0 (COMMIT Complete)
```

### Key Architectural Concepts:
1. **The Four Sync Modes:**
   - **`SYNC`:** Primary waits until log writes to **both** Primary disk and Standby disk. Zero data loss even on simultaneous power loss (unless Standby storage fails), but adds full network RTT + Standby disk `fsync` latency to *every* commit!
   - **`NEARSYNC` (Recommended for Local HA):** Primary waits until log writes to Primary disk AND arrives in Standby's **RAM** (`db2hadrs` receive buffer). Zero data loss if Primary crashes; tiny exposure only if *both* hosts lose power in the exact same millisecond before Standby flushes RAM to disk. Much faster than `SYNC`!
   - **`ASYNC` (Recommended for Metro/WAN DR):** Primary commits once TCP `send()` hands log pages to OS socket buffer (without waiting for Standby ACK). Protects OLTP from WAN RTT unless OS TCP send buffer fills.
   - **`SUPERASYNC` (Recommended for High-Latency Intercontinental DR):** Primary **never** waits or blocks on Standby—even if the link dies completely. **Important:** `SUPERASYNC` pairs **never enter `PEER` state** (they stay in `REMOTE_CATCHUP`!), so log gap can grow unbounded if WAN bandwidth lags!
2. **HADR States:**
   - **`LOCAL_CATCHUP`:** Standby is reading local logs on disk to catch up before connecting to Primary.
   - **`REMOTE_CATCHUP_PENDING` / `REMOTE_CATCHUP`:** Standby is catching up by streaming older logs over the network from Primary.
   - **`PEER`:** Standby is caught up to Primary's live log head (`SYNC`, `NEARSYNC`, `ASYNC` only). **Zero-loss planned takeover is guaranteed only in `PEER` state!**
   - **`DISCONNECTED`:** Network connection lost or partner stopped.
3. **Standby Log Spooling (`HADR_SPOOL_LIMIT`):** If Primary runs a huge `LOAD`/`REORG` faster than Standby can *replay* logs onto data pages, Standby's receive buffer fills up—without spooling, that backpressure stalls Primary commits! Setting `HADR_SPOOL_LIMIT` (e.g. `AUTOMATIC` or `4096` MB) lets Standby write incoming logs safely to disk (`spool`) so Primary never stalls while Standby replays at its own pace.
4. **Reads on Standby (`DB2_HADR_ROS`):** Allows `UR` (Uncommitted Read) reporting queries on the Standby! (Must watch out for replay locks—covered in `G-04`).

---

## 3. Choose an Approach

| Topology & Distance | Recommended `HADR_SYNCMODE` | Expected HADR State | Data-Loss Risk (Primary Crash) | Primary Commit Latency Impact |
|---|---|---|---|---|
| **Same DC / Same Metro (`< 2 ms` RTT)** | **`NEARSYNC`** | `PEER` | Zero on single-host failure | Minimal (`~1x` network RTT) |
| **Strict Regulatory Dual-Write (`< 1 ms` RTT)** | **`SYNC`** | `PEER` | Zero (both disks flushed) | High (`RTT + standby fsync`) |
| **Cross-Region DR (`5–30 ms` RTT)** | **`ASYNC`** | `PEER` | Very low (in-flight TCP buffer) | Low (unless TCP buffer saturates) |
| **Long-Haul WAN DR (`> 30 ms` RTT / bursty)** | **`SUPERASYNC`** | `REMOTE_CATCHUP` (Never `PEER`) | Unbounded if WAN lags! | **Zero** (Primary never blocked) |

---

## 4. Understand the Lifecycle

```
[ Standby Starts (START HADR AS STANDBY) ]
   -> LOCAL_CATCHUP (replays local/archived logs)
   -> DISCONNECTED (if Primary offline)
   -> REMOTE_CATCHUP (streams missing logs from Primary)
   -> PEER (caught up in SYNC/NEARSYNC/ASYNC)
   -> (Optional) STANDBY_REPLAY_ONLY (Reads on Standby active)
```

---

## 5. Do the Work

### Branch 1: Inspect HADR Roles, States, Modes, and Queues
*Target:* Db2 CLP & Shell (run on Primary and Standby)  
*Identity:* `db2inst1`  
*Required Authority:* `SYSMON`

#### Step 1: Precheck HADR Configuration in `DB CFG`
```bash
db2 "GET DB CFG FOR LABDB" | grep -iE "HADR_|LOGINDEXBUILD|INDEXREC"
```

#### Step 2: Scoped Execution — Query Live HADR State via `db2pd` and `MON_GET_HADR`
```bash
# 1. Latch-free db2pd HADR summary (works on BOTH Primary AND Standby without ROS!)
db2pd -db LABDB -hadr

# 2. SQL query via MON_GET_HADR (works on Primary, and on Standby ONLY if DB2_HADR_ROS=ON!)
db2 "SELECT STANDBY_ID, HADR_ROLE, HADR_STATE, HADR_SYNCMODE, \
            HADR_CONNECT_STATUS, PEER_WAIT_LIMIT, \
            LOG_GAP / 1048576.0 AS LOG_GAP_MB, \
            STANDBY_SPOOL_PERCENT \
     FROM TABLE(MON_GET_HADR(-2))"
```

#### Step 3: Expected Result
- Primary shows `HADR_ROLE = PRIMARY`, `HADR_STATE = PEER` (or `REMOTE_CATCHUP` if `SUPERASYNC`), `HADR_CONNECT_STATUS = CONNECTED`, and `LOG_GAP_MB` near `0`.
- Standby shows `HADR_ROLE = STANDBY` and matching `HADR_STATE`.

#### Step 4: Tune `HADR_SYNCMODE` & `HADR_SPOOL_LIMIT` Safely
```bash
# Example: Set NEARSYNC and AUTOMATIC spooling (requires STOP/START HADR or DB restart per param)
db2 "UPDATE DB CFG FOR LABDB USING HADR_SYNCMODE NEARSYNC HADR_SPOOL_LIMIT AUTOMATIC"

# Multi-Standby HADR (Up to 3 Standbys: 1 Principal + up to 2 Auxiliary standbys in ASYNC/SUPERASYNC!):
# Note: Only the Principal standby uses HADR_SYNCMODE; Auxiliary standbys always run ASYNC or SUPERASYNC!
# db2 "UPDATE DB CFG FOR LABDB USING HADR_TARGET_LIST '192.0.2.11:55000|192.0.2.12:55000'"
# Reads on Standby (ROS) registry variables on Standby (allows UR isolation queries):
# db2set DB2_HADR_ROS=ON
# db2set DB2_STANDBY_ISO=UR
```
*(Verify via `GET DB CFG ... SHOW DETAIL` whether change requires HADR restart; `HADR_SYNCMODE` requires `STOP HADR` + `START HADR` or reactivation on standby/primary).*

#### Step 5: Rollback / Escalation Boundary
- Capture pre-change `GET DB CFG FOR LABDB SHOW DETAIL` before altering `HADR_SYNCMODE`, `PEER_WAIT_LIMIT`, or `HADR_SPOOL_LIMIT`.
- **Rollback:** Re-apply the prior `HADR_SYNCMODE` / `HADR_SPOOL_LIMIT` values and cycle HADR (`STOP HADR` -> `START HADR`) if primary commit latency degrades after switching to `SYNC`.
- **Escalation Boundary:** If `HADR_STATE` stays stuck in `REMOTE_CATCHUP_PENDING` or `DISCONNECTED` after a mode change, or if `STANDBY_SPOOL_PERCENT` nears `90%`, stop tuning and escalate to network/storage teams before Standby `/db2log` fills.

---

## 6. Worked Example

### Realistic Scenario: Reading `db2pd -db LABDB -hadr` on Primary & Standby
We inspect a healthy `NEARSYNC` HADR pair in `PEER` state.

```bash
[db2inst1@db2prim ~]$ db2pd -db LABDB -hadr

Database Member 0 -- Database LABDB -- Active -- Up 14 days 03:22:10

                            HADR_ROLE = PRIMARY
                          REPLAY_TYPE = PHYSICAL
                        HADR_SYNCMODE = NEARSYNC
                           STANDBY_ID = 1
                        LOG_STREAM_ID = 0
                           HADR_STATE = PEER
                  HADR_FLAGS = TCP_PROTOCOL
                  PRIMARY_MEMBER_HOST = 192.0.2.10
                     PRIMARY_INSTANCE = db2inst1
                       PRIMARY_MEMBER = 0
                  STANDBY_MEMBER_HOST = 192.0.2.11
                     STANDBY_INSTANCE = db2inst1
                       STANDBY_MEMBER = 0
                  HADR_CONNECT_STATUS = CONNECTED
             HADR_CONNECT_STATUS_TIME = 11/26/2026 12:10:04.112901 (1795695004)
          HEARTBEAT_INTERVAL(seconds) = 30
             HEARTBEAT_MISSED         = 0
                HADR_TIMEOUT(seconds) = 120
        TIME_SINCE_LAST_RECV(seconds) = 4
             PEER_WAIT_LIMIT(seconds) = 0
           LOG_HADR_WAIT_CUR(seconds) = 0.000
    LOG_HADR_WAIT_RECENT_AVG(seconds) = 0.001
        PRIMARY_LOG_FILE,PAGE,POS     = S0000142.LOG, 410, 18432000
        STANDBY_LOG_FILE,PAGE,POS     = S0000142.LOG, 410, 18432000
        STANDBY_REPLAY_LOG_FILE,PAGE,POS = S0000142.LOG, 410, 18432000
                    HADR_LOG_GAP(bytes) = 0
               STANDBY_SPOOL_SPACE(pages) = 0
```

**Interpretation:**
- `HADR_STATE = PEER`, `HADR_CONNECT_STATUS = CONNECTED`, `HEARTBEAT_MISSED = 0`.
- `LOG_HADR_WAIT_RECENT_AVG = 0.001` (1 ms network ACK overhead on Primary commits).
- `PRIMARY_LOG_FILE`, `STANDBY_LOG_FILE`, and `STANDBY_REPLAY_LOG_FILE` are all on exact page `410` (`HADR_LOG_GAP = 0` bytes!).

---

## 7. Diagnose Problems

### Issue 1: Primary Database Stalls Waiting on Unreachable `SYNC` / `NEARSYNC` Standby
- **Symptom:** Application commits freeze for `PEER_WAIT_LIMIT` or `HADR_TIMEOUT` (120 seconds!) when the Standby host hangs without cleanly closing its TCP socket.
- **Evidence Collection:**
  ```bash
  db2pd -db LABDB -hadr | grep -iE "HADR_STATE|LOG_HADR_WAIT|PEER_WAIT_LIMIT|HEARTBEAT_MISSED"
  ```
- **Diagnostic Signature:** `HADR_STATE = PEER`, `LOG_HADR_WAIT_CUR` climbs toward `120s`, and `PEER_WAIT_LIMIT = 0` (infinite!).
- **Root Cause:** With `PEER_WAIT_LIMIT = 0` (default!), if the Standby freezes before TCP `HADR_TIMEOUT` fires, Primary blocks all writes until `HADR_TIMEOUT` expires and drops out of `PEER` state!
- **Safe Correction:**
  1. Configure a bounded `PEER_WAIT_LIMIT` (e.g. `10` seconds) so Primary drops out of `PEER` to `DISCONNECTED` after 10 seconds instead of stalling apps for 2 minutes.
     ```bash
     db2 "UPDATE DB CFG FOR LABDB USING PEER_WAIT_LIMIT 10"
     ```
  2. Pair with `HADR_PEER_WINDOW` (e.g. `300` seconds) if using automated Pacemaker/TSAMP failover for zero-loss safety!
- **Recheck:** Verify `PEER_WAIT_LIMIT` in `db2pd -hadr`.
- **Unsafe Fix to Avoid:** Do not set `HADR_TIMEOUT = 2` seconds—transient 3-second network micro-hiccups will cause continuous HADR disconnects and reconnect storms!

### Issue 2: `SUPERASYNC` Selected Unknowingly, Causing Silent Hours of RPO Lag
- **Symptom:** Operations assumes HADR is "zero RPO", yet during an outage, `MON_GET_HADR` shows `LOG_GAP = 40 GB`!
- **Evidence Collection:**
  ```bash
  db2pd -db LABDB -hadr | grep -iE "HADR_SYNCMODE|HADR_STATE|HADR_LOG_GAP"
  ```
- **Diagnostic Signature:** `HADR_SYNCMODE = SUPERASYNC` and `HADR_STATE = REMOTE_CATCHUP` (never `PEER`).
- **Root Cause:** `SUPERASYNC` never pauses the primary and never enters `PEER` state; if a nightly `LOAD` or `REORG` generates 50 GB/hr over a 100 Mbps WAN link, `HADR_LOG_GAP` grows silently without blocking Primary!
- **Safe Correction:**
  1. Use `NEARSYNC` (local HA) or `ASYNC` (bounded DR), OR monitor `HADR_LOG_GAP` strictly with alerts (`E-06`) when using `SUPERASYNC`.
  2. Set `LOGINDEXBUILD = ON` on Primary so index builds replicate cleanly rather than requiring index rebuilds after takeover!
- **Recheck:** Confirm `HADR_SYNCMODE` and `LOGINDEXBUILD = ON` in `GET DB CFG`.
- **Unsafe Fix to Avoid:** Never switch a cross-continent `100 ms` RTT link to `SYNC` to "fix lag"—every single OLTP commit will take `100+ ms`, halting production!

---

## 8. Practice

### Guided Lab: Inspect HADR Configuration Parameters and Simulate Mode Evaluation

#### Lab Objectives:
1. Inspect HADR DB CFG parameters (`HADR_SYNCMODE`, `HADR_TIMEOUT`, `HADR_PEER_WINDOW`, `HADR_SPOOL_LIMIT`, `LOGINDEXBUILD`).
2. Compare `db2pd -hadr` and `MON_GET_HADR` visibility rules.
3. Verify `DB2_HADR_ROS` and `DB2_STANDBY_ISO` registry settings.

#### Step-by-Step Procedure:
```bash
# 1. Inspect HADR DB CFG parameters on LABDB
db2 "GET DB CFG FOR LABDB" | grep -iE "HADR_|LOGINDEXBUILD|INDEXREC"

# 2. Check Reads on Standby (ROS) registry variables
db2set -all | grep -i HADR

# 3. Inspect HADR runtime status (works cleanly even if HADR is not configured yet—shows HADR not active)
db2pd -db LABDB -hadr

# 4. Query MON_GET_HADR
db2 "SELECT HADR_ROLE, HADR_STATE, HADR_SYNCMODE, HADR_LOG_GAP FROM TABLE(MON_GET_HADR(-2))"
```

**Expected Result:** Command outputs clearly distinguish configured HADR DB CFG parameters and runtime HADR state.

#### Safe Failure Drill:
- Run `MON_GET_HADR(-2)` on a standalone (non-HADR) database or on a Standby where `DB2_HADR_ROS=OFF`: SQL monitoring returns zero rows (non-HADR) or rejects the Standby connection (`SQL1776N`), whereas `db2pd -db LABDB -hadr` executes latch-free without requiring SQL connectivity.

#### Cleanup / Reset:
- Read-only inspection lab; no HADR parameters or registry variables were modified. Run `db2 "TERMINATE"` to release the local CLP backend process if needed.

#### Explanation:
- `db2pd -hadr` reads shared memory directly on both Primary and Standby without needing `DB2_HADR_ROS=ON`, while `MON_GET_HADR(-2)` provides structured SQL metrics for sync mode, `LOG_GAP`, and `STANDBY_SPOOL_PERCENT` monitoring.

---

## 9. Check Understanding

1. **Why can a `SUPERASYNC` HADR pair *never* enter `PEER` state, and what is the operational risk?**  
   *Answer:* In `SUPERASYNC`, the Primary never waits for Standby acknowledgement—not even at TCP send—so it stays permanently in `REMOTE_CATCHUP` (or `DISCONNECTED`). The risk is that if log generation exceeds network bandwidth, `HADR_LOG_GAP` can grow to tens of gigabytes silently while the Primary stays fast.

2. **What is the purpose of `HADR_SPOOL_LIMIT` on the Standby?**  
   *Answer:* If the Standby's log receive buffer fills up because disk replay is temporarily slower than network arrival (e.g., during a massive Primary `LOAD`/`REORG`), `HADR_SPOOL_LIMIT` allows the Standby to spill incoming logs to local disk (`spool`), preventing backpressure from blocking Primary commits.

3. **Why is `LOGINDEXBUILD = ON` recommended in `DB CFG` on HADR Primary databases?**  
   *Answer:* By default (`OFF`), index creation/rebuild operations are minimally logged, leaving indexes on the Standby marked invalid until rebuilt *after* a takeover (slowing RTO dramatically!). Setting `LOGINDEXBUILD = ON` logs full index page builds so Standby indexes remain immediately usable upon takeover.

---

## 10. Look It Up Later

### HADR Roles, States & Modes Quick Reference:
- [ ] Inspect HADR (CLI): `db2pd -db <DB> -hadr`.
- [ ] Inspect HADR (SQL): `SELECT * FROM TABLE(MON_GET_HADR(-2))`.
- [ ] Local HA mode: `NEARSYNC` (or `SYNC`), `PEER_WAIT_LIMIT 10`, `HADR_PEER_WINDOW 300`.
- [ ] Metro/WAN DR mode: `ASYNC` (or `SUPERASYNC` for high-latency WAN).
- [ ] Prevent replay backpressure: `HADR_SPOOL_LIMIT AUTOMATIC`.
- [ ] Keep Standby indexes valid: `LOGINDEXBUILD ON`, `INDEXREC RESTART`.

### Related Lessons:
- [G-01: HA vs DR vs Backup Failure Domains](G-01-ha-dr-backup-failure-domains-sla.md)
- [G-03: HADR Setup, Takeover, Reintegration, and Failback](G-03-hadr-setup-takeover-reintegration-failback.md)
- [G-04: HADR Delay, Transport vs Replay Diagnosis](G-04-hadr-delay-transport-replay-diagnosis.md)

### Authoritative References:
- [IBM Documentation: High availability and disaster recovery (HADR)](https://www.ibm.com/docs/en/db2/12.1?topic=hadr-high-availability-disaster-recovery)
- [IBM Documentation: MON_GET_HADR table function](https://www.ibm.com/docs/en/db2/12.1?topic=functions-mon-get-hadr-table-function-returns-high-availability-disaster-recovery-monitoring-information)
