# G-06: Separate DPF and pureScale Architecture, Command Scope, Failures, and Labs

```
Lesson ID: G-06
Domain: 07-hadr-replication-topologies
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Dedicated DPF and pureScale operational tracks)
Platform/Topology Notes:
  - DPF (Database Partitioning Feature): Supported on Linux x86-64, AIX, Windows; shared-nothing MPP; `db2nodes.cfg`, `db2_all`, `rah`, `REDISTRIBUTE DATABASE PARTITION GROUP`.
  - pureScale: Supported on Linux x86-64 and AIX ONLY (NOT supported on Windows!); shared-disk GPFS/IBM Storage Scale + Pacemaker/TSA + CF (`PRIMARY`/`PEER`) + RDMA/RoCE.
Required Authority: SYSADM (DPF/pureScale ops); OS root (`db2cluster` / GPFS / Pacemaker maintenance).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Master the **separate operational playbooks** for **Db2 DPF (Shared-Nothing MPP Analytics)** and **Db2 pureScale (Shared-Disk Active-Active OLTP)**—never mixing their architectures, command scopes (`db2_all` vs `db2instance -list` / `db2cluster`), failure modes (partition skew & FCM timeouts vs CF split/GPFS alerts), or recovery rules.

**When to use:** Operating multi-terabyte DPF analytical warehouses, administering continuous-availability pureScale clusters, diagnosing single-partition `SQL0289N` skew, or clearing pureScale cluster manager alerts.

**Safest first step:** Identify which topology you are on (`ls ~/sqllib/db2nodes.cfg` vs `db2instance -list`) before running instance-wide backups, restarts, or monitoring!

---

## 2. Learn the Concept

### Why DPF and pureScale Are Completely Separate Tracks

DBAs often lump DPF and pureScale together as "multi-node Db2", yet they are architectural opposites:

```mermaid
flowchart TD
    subgraph TrackA["TRACK 1: DPF (Shared-Nothing Data Warehouse)"]
        D_Cfg["db2nodes.cfg: Partitions 0, 1, 2, 3"]
        D_P0["Partition 0 (Catalog + Data)"]
        D_P1["Partition 1 (Data)"]
        D_P2["Partition 2 (Data)"]
        D_Hash["DISTRIBUTE BY HASH (order_id)"]
        D_Cmd["Scope: db2_all 'db2 ...' & rah"]
        D_Cfg --> D_P0
        D_Cfg --> D_P1
        D_Cfg --> D_P2
        D_P0 <-->|"FCM TCP/IP"| D_P1
        D_P0 <-->|"FCM TCP/IP"| D_P2
    end

    subgraph TrackB["TRACK 2: pureScale (Shared-Disk Active-Active OLTP)"]
        P_CF0["CF 128 (PRIMARY): GBP + GLM + SCA"]
        P_CF1["CF 129 (PEER): Synchronous Shadow"]
        P_M0["Member 0 (Active R/W)"]
        P_M1["Member 1 (Active R/W)"]
        P_GPFS[("Shared IBM Storage Scale / GPFS")]
        P_Cmd["Scope: db2instance -list & db2cluster"]
        P_M0 <-->|"RDMA (RoCE/IB)"| P_CF0
        P_M1 <-->|"RDMA (RoCE/IB)"| P_CF0
        P_CF0 <-->|"Duplexing"| P_CF1
        P_M0 --> P_GPFS
        P_M1 --> P_GPFS
    end
```

### Track 1 — DPF (Database Partitioning Feature):
- **Data Ownership:** Each partition owns **exclusively** its subset of table rows (`DISTRIBUTE BY HASH`) and its own independent storage paths and log files (`NODE0000`, `NODE0001`).
- **Catalog Partition (Partition 0):** Holds `SYSCATSPACE`. Every DDL/bind passes through Partition 0.
- **Command Scope (`db2_all`):** Running `db2 "BACKUP DB DPFDB"` normally only backs up the *local* `$DB2NODE` partition! You **must** use `BACKUP DB DPFDB ON ALL DBPARTITIONNUMS` or `db2_all` (with `"||"` prefix for parallel execution across partitions, `"||0"` excluding catalog partition, or `"<<+0<"` for catalog first).

### Track 2 — Db2 pureScale:
- **Data Ownership:** All members (`0, 1, ...`) read and write the **exact same database** simultaneously on shared GPFS/IBM Storage Scale disks (`100%` of data visible to every member!).
- **Cluster Caching Facility (CF):** Dual CFs (`128 PRIMARY`, `129 PEER`) maintain the **Group Buffer Pool (GBP)**, **Global Lock Manager (GLM)**, and **Shared Communication Area (SCA)** over RDMA.
- **Command Scope (`db2instance` / `db2cluster` / `db2cm`):** Single-command `BACKUP DB`, `START`, or `db2start member 1` coordinates via the cluster manager (Pacemaker `db2cm` / TSA + GPFS). Always configure an odd-node quorum tiebreaker (`db2cm -set -tiebreaker -disk` or GPFS **tiebreaker** disk / `QDevice`) so an even 2-member + 2-CF cluster survives a single-rack failure without losing quorum. If Member 1 crashes, **Member 0 performs Member Crash Recovery (MCR) on Member 1's log stream in seconds** while clients seamlessly continue via WLB!

---

## 3. Choose an Approach

| Operational Task | DPF Command / Method | pureScale Command / Method |
|---|---|---|
| **Check cluster/node health** | `rah "db2pd -"` / `cat ~/sqllib/db2nodes.cfg` | `db2instance -list` & `db2cluster -cm -list -alert` |
| **Start / Stop single node** | `db2start dbpartitionnum 2` | `db2start member 1` / `db2stop member 1 quiesce 5` |
| **Online Backup** | `BACKUP DB DPFDB ON ALL DBPARTITIONNUMS ONLINE TO /bkp` (note: **catalog partition 0 first** or single-system view `ON ALL DBPARTITIONNUMS`) | `BACKUP DB PSDB ONLINE TO /bkp INCLUDE LOGS` (run from any member) |
| **Fix uneven storage/skew** | Alter distribution key / `REDISTRIBUTE DATABASE PARTITION GROUP` | Not applicable (shared GPFS storage; monitor **page-reclaim/GBP** contention instead) |
| **Monitor all nodes in SQL** | `MON_GET_*(-2)` (`MEMBER` column = partition number) | `MON_GET_*(-2)` (`MEMBER` column = member ID) |

---

## 4. Understand the Lifecycle

### DPF Rebalance / Add-Partition Lifecycle
```
Add new node to db2nodes.cfg -> Start new partition -> ALTER DATABASE PARTITION GROUP ADD DBPARTITIONNUM ->
REDISTRIBUTE DATABASE PARTITION GROUP ... UNIFORM (moves data extents across partitions) -> RUNSTATS
```

### pureScale Online Member Maintenance Lifecycle
```
Verify CF=PEER & other members STARTED (db2instance -list) ->
db2stop member 1 quiesce 10 (drains WLB connections cleanly) ->
db2cluster -cm -enter -maintenance (if patching OS/GPFS on host) ->
Patch -> exit maintenance -> db2start member 1 -> Verify db2instance -list!
```

---

## 5. Do the Work

### Branch 1: DPF Operations — Multi-Partition Status, Skew Check, and Backup
*Target:* DPF Coordinator Host (`db2node01`)  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM`

```bash
# 1. Precheck: Inspect db2nodes.cfg and run ping/status across all partitions
cat ~/sqllib/db2nodes.cfg
db2_all "db2 get db cfg for DPFDB | grep -i LOGARCHMETH1"

# 2. Check per-partition row & storage skew for a large distributed table!
db2 "SELECT DBPARTITIONNUM(order_id) AS PART_NUM, COUNT(*) AS ROW_CNT \
     FROM app.fact_orders \
     GROUP BY DBPARTITIONNUM(order_id) \
     ORDER BY PART_NUM"

# 3. Single-System-View Online Backup across ALL DPF partitions (Catalog first, then parallel)
db2 "BACKUP DATABASE DPFDB ON ALL DBPARTITIONNUMS ONLINE TO /db2bkp COMPRESS INCLUDE LOGS"
```

---

### Branch 2: pureScale Operations — Cluster Inspection, Alerts & Rolling Member Stop
*Target:* pureScale Cluster Host (`psnode01`)  
*Identity:* `db2inst1` (or `root` for `db2cluster`)  
*Required Authority:* `SYSADM` / OS `root`

```bash
# 1. Precheck: Inspect all members, CFs, and alert flags
db2instance -list
db2cluster -cm -list -alert
db2cluster -cfs -list -filesystem

# 2. Verify CF duplexing is healthy (PRIMARY + PEER) before draining any member!
# 3. Gracefully drain & stop Member 1 for maintenance (WLB shifts clients to Member 0!)
db2stop member 1 quiesce 10

# 4. Restart Member 1 after work completes and verify STARTED state
db2start member 1
db2instance -list
```

#### Rollback / Escalation Boundary (DPF & pureScale)
- **DPF:** Never edit `~/sqllib/db2nodes.cfg` manually while partitions are active. If a multi-partition backup or `REDISTRIBUTE` fails, inspect `rah "db2diag -H 15m -level Severe,Error"`, restart failed partitions (`db2start dbpartitionnum <n>`), or use `REDISTRIBUTE ... ABORT` / `CONTINUE` and escalate before modifying partition groups.
- **pureScale:** Never stop a member (`db2stop member <id>`) unless `db2instance -list` confirms other members are `STARTED` and CF duplexing is `PRIMARY`/`PEER`. If `db2start member <id>` fails or `ALERT = YES` persists after maintenance, keep the host in maintenance mode and escalate with `-list -alert` logs rather than clearing alerts blindly.

---

## 6. Worked Example

### Realistic Scenario A (DPF): Fixing Partition 2 `SQL0289N` Caused by Skewed Distribution Key
In a 4-partition DPF warehouse, Partition 2 fills to 100% (`SQL0289N`) while Partitions 0, 1, and 3 are only 20% full!

```bash
[db2inst1@dpf01 ~]$ db2 "SELECT MEMBER, TBSP_NAME, TBSP_UTILIZATION_PERCENT FROM TABLE(MON_GET_TABLESPACE('TS_FACT', -2)) ORDER BY MEMBER"

MEMBER  TBSP_NAME  TBSP_UTILIZATION_PERCENT
------- ---------- ------------------------
      0 TS_FACT                       18.40
      1 TS_FACT                       19.10
      2 TS_FACT                       99.95  <-- Partition 2 FULL!
      3 TS_FACT                       18.90

[db2inst1@dpf01 ~]$ db2 "SELECT DBPARTITIONNUM(region_id) AS PART, COUNT(*) AS ROWS FROM app.sales GROUP BY DBPARTITIONNUM(region_id)"
PART        ROWS
----------- -----------
          0     1200000
          1     1150000
          2    48500000  <-- 'NA' region hashes to Partition 2!
          3     1100000

# Fix: Change distribution key to high-cardinality sale_id and redistribute (or reload):
[db2inst1@dpf01 ~]$ db2 "ALTER TABLE app.sales DROP DISTRIBUTION"
[db2inst1@dpf01 ~]$ db2 "ALTER TABLE app.sales ADD DISTRIBUTE BY HASH (sale_id)"
# (Followed by data reload or REDISTRIBUTE if changing partition group layout!)
```

### Realistic Scenario B (pureScale): Inspecting `db2instance -list` During CF Peer Loss
```bash
[db2inst1@ps01 ~]$ db2instance -list
ID        TYPE       STATE       HOME_HOST   CURRENT_HOST   ALERT
--        ----       -----       ---------   ------------   -----
0         MEMBER     STARTED     ps01        ps01           NO
1         MEMBER     STARTED     ps02        ps02           NO
128       CF         PRIMARY     cf01        cf01           NO
129       CF         STOPPED     cf02        cf02           YES   <-- Secondary CF down!

[root@ps01 ~]# db2cluster -cm -list -alert
# Shows RDMA NIC link down on cf02; fix NIC, then:
[db2inst1@ps01 ~]$ db2start cf 129
[root@ps01 ~]# db2cluster -cm -clear -alert
# CF 129 catches up and transitions: CATCHUP -> PEER!
```

---

## 7. Diagnose Problems

### Issue 1 (DPF): `SQL1229N` / FCM Communication Error Between Partitions
- **Symptom:** Parallel cross-partition query fails with `SQL1229N` or `SQL6040C` (FCM cannot communicate with node 2).
- **Evidence Collection:**
  ```bash
  rah "db2pd -fcm"
  cat ~/sqllib/db2nodes.cfg
  ```
- **Diagnostic Signature:** Partition 2 crashed or its private FCM host interconnect dropped packets.
- **Root Cause:** Partition process stopped, passwordless SSH/FCM port blocked, or `FCM_NUM_BUFFERS` exhausted (`B-06`).
- **Safe Correction:** Check `rah "ps -ef | grep db2sysc"`, restart dead partition (`db2start dbpartitionnum 2`), verify `/etc/services` FCM port range (`DB2_db2inst1 .. DB2_db2inst1_END`) matches on all nodes.
- **Recheck:** Run `rah "db2 get instance"` and re-run cross-partition query.
- **Unsafe Fix to Avoid:** Never edit `db2nodes.cfg` manually while DPF partitions are running!

### Issue 2 (pureScale): GPFS Filesystem Alert or `ALERT = YES` Blocks Cluster Operations
- **Symptom:** `db2instance -list` shows `ALERT = YES`, and `db2iupdt` / maintenance operations refuse to proceed.
- **Evidence Collection:**
  ```bash
  db2cluster -cm -list -alert
  db2cluster -cfs -list -alert
  ```
- **Diagnostic Signature:** Past transient member/network/disk alert remains latched in Pacemaker/TSA/GPFS cluster state.
- **Root Cause:** PureScale persists cluster alerts until the root cause is fixed **and** the DBA explicitly clears the alert.
- **Safe Correction:**
  1. Resolve the underlying hardware/RDMA/storage fault reported by `-list -alert` first!
  2. Clear the alert explicitly as `root` (or instance owner where permitted):
     ```bash
     db2cluster -cm -clear -alert
     db2cluster -cfs -clear -alert
     ```
- **Recheck:** Confirm `db2instance -list` displays `ALERT = NO` across all rows.
- **Unsafe Fix to Avoid:** Never clear alerts blindly without reading the alert message first, and never reboot GPFS nodes simultaneously (breaks cluster quorum!).

---

## 8. Practice

### Guided Lab: Topology-Specific Inspection & Skew Verification

#### Lab Objectives:
1. Run `DBPARTITIONNUM()` skew-detection SQL (DPF pattern) cleanly on `LABDB` (returns partition 0 on single-member).
2. Review DPF `db2_all` vs pureScale `db2instance -list` / `db2cluster` command boundaries.
3. Verify `MON_GET_TABLESPACE` per-member output format (`MEMBER` column).

#### Step-by-Step Procedure:
```bash
# 1. Inspect per-member tablespace utilization query (works on Standalone, DPF, AND pureScale!)
db2 "CONNECT TO LABDB"
db2 "SELECT MEMBER, TBSP_NAME, TBSP_UTILIZATION_PERCENT \
     FROM TABLE(MON_GET_TABLESPACE('', -2)) \
     ORDER BY MEMBER, TBSP_NAME"

# 2. Test DBPARTITIONNUM() skew-checking SQL on app.orders
db2 "SELECT DBPARTITIONNUM(order_id) AS PART_ID, COUNT(*) AS ROW_CNT \
     FROM app.orders GROUP BY DBPARTITIONNUM(order_id)"
db2 "CONNECT RESET"
```

**Expected Result:** Queries execute cleanly and establish the exact per-member inspection pattern used in DPF and pureScale.

#### Safe Failure Drill:
- On a multi-partition DPF table (or by substituting a low-cardinality column such as `status` in the `DBPARTITIONNUM()` check), observe how low-cardinality hash keys concentrate rows onto a single partition—explaining why `SQL0289N` can exhaust one partition while peers sit mostly empty, and why omitting `ON ALL DBPARTITIONNUMS` in DPF backups leaves non-coordinator partitions unbacked.

#### Cleanup / Reset:
- Read-only inspection lab; `db2 "CONNECT RESET"` closes the connection cleanly with no schema, partition, or cluster state changes.

#### Explanation:
- `MON_GET_TABLESPACE('', -2)` aggregates per-member/per-partition metrics uniformly across standalone, DPF, and pureScale, while operational commands (`db2_all`/`rah` vs `db2instance`/`db2cluster`) stay strictly isolated per topology.

---

## 9. Check Understanding

1. **Why is running `db2 "BACKUP DATABASE DPFDB ONLINE TO /bkp"` without `ON ALL DBPARTITIONNUMS` dangerous in a 4-partition DPF warehouse?**  
   *Answer:* By default, `BACKUP DATABASE` only backs up the single local partition (`$DB2NODE`), leaving Partitions 1–3 unbacked and the database unrecoverable! In DPF, you must pass **`ON ALL DBPARTITIONNUMS`** (or use `db2_all`) so all partitions are backed up together consistently.

2. **In Db2 pureScale, what happens when Member 1 crashes mid-transaction while Member 0 is still running?**  
   *Answer:* Member 0 (or the surviving member) immediately initiates **Member Crash Recovery (MCR)** on Member 1's dedicated log stream on shared GPFS storage while retaining locks in the CF's Global Lock Manager (GLM). Only locks held by Member 1's uncommitted transactions are briefly blocked during MCR (seconds); all other data stays 100% online via Member 0!

3. **How do you diagnose whether a pureScale `CF` or `MEMBER` alert is holding cluster maintenance, and how do you clear it?**  
   *Answer:* Run `db2cluster -cm -list -alert` and `db2cluster -cfs -list -alert` to read and fix the underlying fault, then run `db2cluster -cm -clear -alert` (and `-cfs -clear -alert`) and confirm `ALERT = NO` in `db2instance -list`.

---

## 10. Look It Up Later

### DPF & pureScale Quick Reference:
- [ ] **DPF Node File:** `cat ~/sqllib/db2nodes.cfg`.
- [ ] **DPF Parallel Exec:** `db2_all "|| db2 ..."` / `rah "..."`.
- [ ] **DPF Skew Check:** `SELECT DBPARTITIONNUM(col), COUNT(*) FROM tab GROUP BY DBPARTITIONNUM(col)`.
- [ ] **DPF Backup:** `BACKUP DB <DB> ON ALL DBPARTITIONNUMS ONLINE TO <dir> INCLUDE LOGS`.
- [ ] **pureScale Status:** `db2instance -list`.
- [ ] **pureScale Alerts:** `db2cluster -cm -list -alert` / `db2cluster -cm -clear -alert`.
- [ ] **pureScale Member Drain:** `db2stop member <id> quiesce 10` -> `db2start member <id>`.

### Related Lessons:
- [B-06: Standalone, DPF, and pureScale Architectures](../02-db2-foundations-architecture/B-06-standalone-dpf-purescale-architectures.md)
- [I-02: Fix Packs, Software Maintenance, and Topology Sequencing](../09-change-upgrades-migration-architecture/I-02-fix-packs-install-copies-topology-sequencing.md)

### Authoritative References:
- [IBM Documentation: Setting up a partitioned database environment (DPF)](https://www.ibm.com/docs/en/db2/12.1?topic=environments-setting-up-partitioned-database)
- [IBM Documentation: Introduction to Db2 pureScale](https://www.ibm.com/docs/en/db2/12.1?topic=environment-introduction-db2-purescale)
