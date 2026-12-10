# G-04: HADR Delay, Log Transport/Replay Diagnosis, and Safe Remediation

```
Lesson ID: G-04
Domain: 07-hadr-replication-topologies
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Primary + Standby HADR pair for LABDB)
Platform/Topology Notes:
  - Linux x86-64: Isolating Transport Gap (`PRIMARY_LOG_POS - STANDBY_LOG_POS`) vs Replay Gap (`STANDBY_LOG_POS - STANDBY_REPLAY_LOG_POS`); `DB2_HADR_BUF_SIZE`, `DB2_HADR_ROS`, `HADR_SPOOL_LIMIT`.
  - AIX / Windows: Identical log position counters in `db2pd -hadr` and `MON_GET_HADR`.
  - DPF / pureScale: In pureScale HADR, replay bottlenecks can happen per log stream (`LOG_STREAM_ID`); check `MON_GET_HADR(-2)` across all streams.
Required Authority: SYSMON (diagnostics); SYSADM / SYSCTRL / SYSMAINT (`FORCE APPLICATION` on standby ROS readers, HADR tuning).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Diagnose **where** an HADR pair is falling behind by comparing the three exact log cursors in `db2pd -hadr` / `MON_GET_HADR`—**`PRIMARY_LOG_POS`**, **`STANDBY_LOG_POS`**, and **`STANDBY_REPLAY_LOG_POS`**—cleanly separating **Network/Transport Lag** from **Standby Disk/Replay Lag** (including Reads-on-Standby replay lock blocking).

**When to use:** HADR `LOG_GAP` alerts trigger, `PEER` drops back to `REMOTE_CATCHUP`, Primary experiences `LOG_HADR_WAIT` commit slowdowns, or `STANDBY_SPOOL_PERCENT` climbs toward 100%.

**Safest first step:** Query `PRIMARY_LOG_POS`, `STANDBY_LOG_POS`, and `STANDBY_REPLAY_LOG_POS` via `db2pd -db LABDB -hadr` on both hosts—never restart HADR blindly before isolating Transport vs. Replay!

---

## 2. Learn the Concept

### The Three HADR Log Cursors: Transport Gap vs. Replay Gap

Logs travel through a two-stage pipeline from Primary to Standby. Every delay falls into **Stage 1 (Transport)** or **Stage 2 (Replay)**.

```mermaid
flowchart LR
    P["1. PRIMARY_LOG_POS\n(Log generated on Primary)"]
    S["2. STANDBY_LOG_POS\n(Log received/spooled on Standby)"]
    R["3. STANDBY_REPLAY_LOG_POS\n(Log applied to Standby Bufferpool/Tablespaces)"]

    P -->|"Transport Gap = PRIMARY - STANDBY\n(Network Bandwidth / RTT / TCP Buffer / Send Stall)"| S
    S -->|"Replay Gap = STANDBY - REPLAY\n(Standby Disk I/O, Large DDL/REORG, or ROS Query Lock!)"| R
```

### Critical Diagnostic Signatures:
1. **Transport Gap (`PRIMARY_LOG_POS >> STANDBY_LOG_POS`, while `STANDBY ≈ REPLAY`):**
   - Logs aren't arriving at the Standby fast enough.
   - Causes: Saturated WAN bandwidth during batch `LOAD`/`REORG`, undersized OS TCP socket buffers (`net.ipv4.tcp_rmem`/`wmem`) or `DB2_HADR_BUF_SIZE`, packet loss/retransmits (`ss -ti`), or Primary `db2hadrp` send congestion.
2. **Replay Gap (`PRIMARY ≈ STANDBY`, while `STANDBY_LOG_POS >> STANDBY_REPLAY_LOG_POS`):**
   - Logs **arrived** safely on the Standby (and are sitting in receive buffer or `HADR_SPOOL_LIMIT` disk spool!), so data is protected from Primary crash—**but** Standby hasn't applied them to data pages yet (meaning **takeover RTO will be slow** until replay finishes!).
   - Common Causes:
     - **Reads on Standby (`DB2_HADR_ROS=ON`) Lock Conflict:** A reporting `SELECT` on the Standby holds a table/row share lock that blocks HADR replay of an incoming `DDL` (`ALTER`/`DROP`/`REORG`) or `EXCLUSIVE` log record! Db2 calls this **`STANDBY_REPLAY_ONLY_WINDOW` / replay wait**, and it freezes Standby replay completely until the standby reader ends!
     - **Slow Standby Storage (`iostat -xz`):** Under-provisioned Standby disks (`w_await` spiking) or undersized Standby bufferpools.

---

## 3. Choose an Approach

| Bottleneck Symptom | Exact Cursor Clue | Primary Evidence | Targeted Remediation |
|---|---|---|---|
| **Transport Delay** | `PRIMARY - STANDBY` huge; `STANDBY ≈ REPLAY` | `ss -ti` retransmits, `iperf3`/WAN usage, `DB2_HADR_BUF_SIZE` | Throttle Primary batch/`REORG`, enable compression (`DB2_HADR_NO_COMPRESS=NO`), tune TCP/HADR buffers |
| **Standby Replay Blocked by ROS Query** | `STANDBY - REPLAY` growing; `REPLAY_ONLY_WINDOW` or `HADR_FLAGS` set | `db2pd -db LABDB -wlocks` on **Standby** | `FORCE APPLICATION (<ros_handle>)` on Standby, or enable `DB2_HADR_ROS` lock timeout / `STANDBY_REPLAY_DELAY` checks |
| **Standby Disk I/O / Spool Saturation** | `STANDBY - REPLAY` growing; `STANDBY_SPOOL_PERCENT` rising | `iostat -xz` on **Standby** (`%util = 100%`, high `await`) | Fix Standby disk/bufferpool capacity; ensure `HADR_SPOOL_LIMIT` won't fill `/db2log` |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Measure Both Gaps ]
   - Run MON_GET_HADR(-2) or db2pd -hadr.
   - Compute Transport Gap = PRIMARY_LOG_POS - STANDBY_LOG_POS.
   - Compute Replay Gap = STANDBY_LOG_POS - STANDBY_REPLAY_LOG_POS.
         │
    ┌────┴──────────────────────────────┐
    ▼ Transport Gap High                ▼ Replay Gap High
[ Phase 2A: Network & Primary Triage ] [ Phase 2B: Standby Replay & ROS Triage ]
 - Check ss -ti, ping RTT, packet loss. - Check db2pd -wlocks on Standby (ROS lock?).
 - Check Primary log rate (LOAD/REORG). - Check iostat -xz & spool % on Standby.
    │                                   │
    └──────────────┬────────────────────┘
                   ▼
[ Phase 3: Safe Remediation & Catchup Watch ]
   - Force blocking ROS query or tune TCP/HADR buffers.
   - Watch gaps trend down to 0 via db2pd -hadr -repeat 5 5.
```

---

## 5. Do the Work

### Branch 1: Isolate Transport vs. Replay Gap and Clear Blocked Standby Replay
*Target:* Primary & Standby Db2 CLP / Shell  
*Identity:* `db2inst1`  
*Required Authority:* `SYSMON` (diagnostics); `SYSADM`/`SYSMAINT` (`FORCE APPLICATION`)

#### Step 1: Precheck Live HADR Cursors & Spool Percentage
```bash
# Run on Primary (or Standby if DB2_HADR_ROS=ON):
db2 "SELECT HADR_ROLE, HADR_STATE, HADR_SYNCMODE, \
            (PRIMARY_LOG_POS - STANDBY_LOG_POS) / 1048576.0 AS TRANSPORT_GAP_MB, \
            (STANDBY_LOG_POS - STANDBY_REPLAY_LOG_POS) / 1048576.0 AS REPLAY_GAP_MB, \
            STANDBY_SPOOL_PERCENT, HADR_FLAGS \
     FROM TABLE(MON_GET_HADR(-2))"
```

#### Step 2: Scoped Execution — Check Standby for ROS Reader Locks & Disk Bottleneck
```bash
# On STANDBY: Check if replay thread (db2shred / db2redow) is blocked by a Reads-on-Standby query!
db2pd -db LABDB -applications -transactions -wlocks

# Check Standby disk latency and OS network socket queues:
iostat -xz 1 3
ss -tan | grep 55000
```

#### Step 3: Safe Remediation (If Replay Blocked by ROS Query on Standby)
```bash
# On STANDBY: Force ONLY the specific ROS reporting handle blocking replay
db2 "FORCE APPLICATION (<ros_app_handle>)"
```

#### Step 4: Postcheck Verification — Watch Replay Catch Up
```bash
# Watch gaps shrink to 0 cleanly
db2pd -db LABDB -hadr -repeat 5 4
```

#### Step 5: Rollback / Escalation Boundary
```bash
# If DB2_HADR_BUF_SIZE increase causes memory pressure, revert to default and recycle HADR/instance:
db2set DB2_HADR_BUF_SIZE=
```
- **Escalation Boundary:** Never force applications on the **Primary** to clear Standby replay lag. If forcing ROS readers on Standby does not reduce `REPLAY_GAP_MB` and `STANDBY_SPOOL_PERCENT` climbs past `90%` (threatening `/db2log` exhaustion), throttle Primary bulk utilities (`LOAD`/`REORG`) and escalate to storage/network teams immediately.

---

## 6. Worked Example

### Realistic Scenario: Standby Replay Frozen by a Reporting Query (`DB2_HADR_ROS=ON`)
Monitoring alerts that `STANDBY_SPOOL_PERCENT` jumped to 68% while `HADR_STATE = PEER`!

```bash
# 1. Measure Transport vs Replay gap:
[db2inst1@db2prim ~]$ db2 "SELECT (PRIMARY_LOG_POS - STANDBY_LOG_POS)/1048576.0 AS TX_GAP_MB, (STANDBY_LOG_POS - STANDBY_REPLAY_LOG_POS)/1048576.0 AS REPLAY_GAP_MB, STANDBY_SPOOL_PERCENT FROM TABLE(MON_GET_HADR(-2))"

TX_GAP_MB   REPLAY_GAP_MB  STANDBY_SPOOL_PERCENT
----------- -------------- ---------------------
       0.00        2450.25                 68.10

# 2. TX_GAP_MB = 0 (Network is fast!), REPLAY_GAP_MB = 2.45 GB (Replay is stuck!).
#    Inspect locks on STANDBY:
[db2inst1@db2stby ~]$ db2pd -db LABDB -wlocks
Locks being waited on:
AppHandl [nod-index] TranHdl  Lockname              Type   Mode Conv Sts CoorEDU AppName
902      [000-00902] 18       020004000000000000000 Table  ..IS      G   44      bi_report
0        [000-00000] 2        020004000000000000000 Table  ..Z       W   19      db2redow

# 3. Handle 902 (bi_report) holds ..IS table lock on Standby, blocking db2redow (replay worker) waiting for Super-Exclusive (..Z) lock from an ALTER TABLE!
[db2inst1@db2stby ~]$ db2 "FORCE APPLICATION (902)"
DB20000I  The FORCE APPLICATION command completed successfully.

# 4. Watch REPLAY_GAP_MB drain rapidly back to 0.00!
```

**Interpretation:**
- `TX_GAP_MB = 0` proved the network and Primary were healthy.
- `db2pd -wlocks` on the Standby caught `bi_report` (`AppHandl 902`) blocking the internal replay worker `db2redow` waiting for a `..Z` DDL lock.
- Forcing `902` on the Standby unblocked log replay immediately with zero impact on Primary!

---

## 7. Diagnose Problems

### Issue 1: `STANDBY_SPOOL_LIMIT` Exhausted During Primary Bulk `LOAD` / `REORG`
- **Symptom:** Primary OLTP commits stall (`LOG_HADR_WAIT_CUR` climbs) even in `ASYNC` or `NEARSYNC`, and `STANDBY_SPOOL_PERCENT = 100%`.
- **Evidence Collection:**
  ```bash
  db2pd -db LABDB -hadr | grep -iE "SPOOL|WAIT|REPLAY"
  df -h /db2log   # On Standby!
  ```
- **Diagnostic Signature:** `STANDBY_SPOOL_PERCENT = 100%`, or Standby `/db2log` disk full.
- **Root Cause:** Standby spool space hit its configured cap (`HADR_SPOOL_LIMIT`), so incoming logs from Primary have nowhere to spill and backpressure stalls Primary!
- **Safe Correction:**
  1. Ensure Standby `/db2log` has generous capacity and set `HADR_SPOOL_LIMIT AUTOMATIC` (capped safely below filesystem size) or a higher page limit.
  2. Throttle Primary `REORG`/`LOAD` utilities (`UTIL_IMPACT_LIMIT`), or ensure `iostat` on Standby matches Primary disk speed!
- **Recheck:** Verify `STANDBY_SPOOL_PERCENT` drains back to `0%`.
- **Unsafe Fix to Avoid:** Never set `HADR_SPOOL_LIMIT` larger than available disk space on Standby `/db2log`—filling Standby `/db2log` crashes Standby completely!

### Issue 2: Chronic Transport Lag (`TX_GAP_MB` Growing) Over WAN Link
- **Symptom:** `HADR_STATE` stays stuck in `REMOTE_CATCHUP` for hours after every nightly batch job.
- **Evidence Collection:**
  ```bash
  ss -ti dst 192.0.2.11:55000
  db2set -all | grep -i HADR
  ```
- **Diagnostic Signature:** High TCP retransmits / small TCP congestion window (`cwnd`) in `ss -ti`, or `DB2_HADR_BUF_SIZE` left at small default over high-BDP WAN.
- **Root Cause:** Undersized OS TCP window (`net.core.rmem_max`/`wmem_max`) and small `DB2_HADR_BUF_SIZE` limit throughput on high-latency WAN links (Bandwidth-Delay Product bottleneck).
- **Safe Correction:**
  1. Tune Linux TCP buffers (`net.ipv4.tcp_rmem`, `tcp_wmem`) and increase `DB2_HADR_BUF_SIZE` on both hosts.
  2. Enable HADR network compression (`DB2_HADR_NO_COMPRESS=NO`, default enabled for `REMOTE_CATCHUP`, or `DB2_HADR_PEER_WAIT` options) if CPU has headroom and WAN is narrow.
- **Recheck:** Monitor `TX_GAP_MB` catch-up rate in MB/sec via `MON_GET_HADR`.
- **Unsafe Fix to Avoid:** Never stop HADR (`STOP HADR`) during catchup thinking a restart is faster—restarting HADR forces `LOCAL_CATCHUP` and restarts scanning from older logs!

---

## 8. Practice

### Guided Lab: Measure Transport vs. Replay Gaps and Inspect Standby Lock Readiness

#### Lab Objectives:
1. Compute `TRANSPORT_GAP_MB` and `REPLAY_GAP_MB` cleanly using `MON_GET_HADR` SQL.
2. Verify `HADR_SPOOL_LIMIT` and `DB2_HADR_BUF_SIZE` settings.
3. Inspect `db2pd -wlocks` readiness on Standby.

#### Step-by-Step Procedure:
```bash
# 1. Inspect spool and buffer configuration
db2 "GET DB CFG FOR LABDB" | grep -iE "HADR_SPOOL_LIMIT|HADR_TIMEOUT|PEER_WAIT_LIMIT"
db2set -all | grep -i HADR

# 2. Run gap-isolation SQL query
db2 "SELECT HADR_ROLE, HADR_STATE, \
            (PRIMARY_LOG_POS - STANDBY_LOG_POS) / 1048576.0 AS TX_GAP_MB, \
            (STANDBY_LOG_POS - STANDBY_REPLAY_LOG_POS) / 1048576.0 AS REPLAY_GAP_MB, \
            STANDBY_SPOOL_PERCENT \
     FROM TABLE(MON_GET_HADR(-2))"

# 3. Check lock-wait readiness (looking for db2redow waiters on Standby)
db2pd -db LABDB -wlocks
```

**Expected Result:** Query cleanly separates transport vs replay lag and checks for replay lock waits.

#### Safe Failure Drill:
- Run `db2pd -db LABDB -wlocks` alongside `MON_GET_HADR(-2)`: on a non-HADR database `MON_GET_HADR(-2)` returns zero rows, and on a Standby with `DB2_HADR_ROS=OFF` SQL queries fail—demonstrating why `db2pd -hadr` and `db2pd -wlocks` are your reliable fallback diagnostic commands.

#### Cleanup / Reset:
- Read-only diagnostic lab; no registry variables, spool limits, or application sessions were modified. Run `db2 "TERMINATE"` if needed.

#### Explanation:
- Comparing `PRIMARY_LOG_POS - STANDBY_LOG_POS` (Transport Gap) against `STANDBY_LOG_POS - STANDBY_REPLAY_LOG_POS` (Replay Gap) immediately tells you whether to troubleshoot WAN/TCP transport or Standby disk I/O and `db2redow` ROS lock blockers.

---

## 9. Check Understanding

1. **If `PRIMARY_LOG_POS` and `STANDBY_LOG_POS` are identical (`TX_GAP = 0`), while `STANDBY_REPLAY_LOG_POS` is 5 GB behind (`REPLAY_GAP = 5 GB`), what does that mean for RPO vs. RTO?**  
   *Answer:* **RPO is zero** (all logs have already arrived safely on Standby disk/spool), **but RTO will be slow**: if you fail over right now, the Standby must finish replaying all 5 GB of queued logs before it can complete takeover and open for clients.

2. **How can a simple `SELECT` query running with `DB2_HADR_ROS=ON` on a Standby freeze HADR log replay completely?**  
   *Answer:* When Primary executes DDL (`ALTER TABLE`, `DROP`, `TRUNCATE`) or table `REORG`, Db2 logs a Super-Exclusive (`Z`) replay lock requirement. On the Standby, even `UR` queries acquire table Intent-Share (`IS`) compilation/catalog locks (`db2redow` cannot obtain `..Z` until the `IS` holder finishes!), pausing log replay until the Standby reader completes or is forced.

3. **Why should `HADR_SPOOL_LIMIT` never exceed free space on the Standby's active log filesystem?**  
   *Answer:* Spooled logs are stored in the Standby's active log path (`NEWLOGPATH`). Setting `HADR_SPOOL_LIMIT` higher than available disk space allows a replay stall to fill the Standby filesystem 100%, crashing the Standby database.

---

## 10. Look It Up Later

### HADR Delay Diagnosis Quick Reference:
- [ ] **Transport Gap:** `PRIMARY_LOG_POS - STANDBY_LOG_POS` (Network/WAN/Buffer).
- [ ] **Replay Gap:** `STANDBY_LOG_POS - STANDBY_REPLAY_LOG_POS` (Standby Disk/ROS Lock).
- [ ] **Check ROS blocker on Standby:** `db2pd -db <DB> -wlocks` (look for `db2redow` waiting!).
- [ ] **Unblock replay on Standby:** `db2 "FORCE APPLICATION (<ros_handle>)"`.
- [ ] **Check spool usage:** `STANDBY_SPOOL_PERCENT` in `MON_GET_HADR(-2)`.
- [ ] **Tune HADR buffer:** `db2set DB2_HADR_BUF_SIZE=<pages>`.

### Related Lessons:
- [G-02: HADR Roles, States, Sync Modes, and Queues](G-02-hadr-roles-states-sync-modes-queues.md)
- [G-03: HADR Setup, Takeover, Reintegration, and Failback](G-03-hadr-setup-takeover-reintegration-failback.md)
- [H-05: Locks, Deadlocks, Isolation, and Concurrency](../08-performance-concurrency-maintenance/H-05-locks-deadlocks-isolation-concurrency.md)

### Authoritative References:
- [IBM Documentation: High availability and disaster recovery (HADR)](https://www.ibm.com/docs/en/db2/12.1?topic=hadr-high-availability-disaster-recovery)
- [IBM Documentation: MON_GET_HADR table function](https://www.ibm.com/docs/en/db2/12.1?topic=functions-mon-get-hadr-table-function-returns-high-availability-disaster-recovery-monitoring-information)
