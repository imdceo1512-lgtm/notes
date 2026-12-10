# B-06: Standalone, DPF, and pureScale Architectures and Operational Boundaries

```
Lesson ID: B-06
Domain: 02-db2-foundations-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64
Platform/Topology Notes:
  - Standalone: Single-member instance; ideal for OLTP and SMB databases (<10 TB).
  - DPF (Database Partitioning Feature): Shared-nothing architecture; hash-distributed table partitions across db2nodes.cfg; ideal for Enterprise Data Warehousing (EDW) and Analytics.
  - pureScale: Shared-disk active-active clustering; IBM Storage Scale (GPFS) + Cluster Caching Facilities (CF) over RDMA; ideal for Continuous Availability Mission-Critical OLTP.
Required Authority: SYSADM / OS root for cluster topology inspection (db2nodes.cfg, db2instance -list).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Evaluate, compare, and operate the three core Db2 LUW deployment architectures—Standalone Single-Member, Database Partitioning Feature (DPF Shared-Nothing), and pureScale (Shared-Disk Active-Active)—and enforce operational boundaries across commands, maintenance, and failure recovery.

**When to use:** Architectural selection for new enterprise database platforms, capacity planning for multi-terabyte data warehouses vs mission-critical OLTP, or executing topology-aware administration (`db2_all` in DPF or `db2instance -list` in pureScale).

**Safest first step:** Inspect the current instance topology using `cat ~/sqllib/db2nodes.cfg` (DPF partition configuration) or `db2instance -list` (pureScale cluster member/CF status).

---

## 2. Learn the Concept

### Architecture Comparison: Standalone vs. DPF vs. pureScale

Db2 LUW scales across three fundamentally distinct physical and logical architectures:

```mermaid
flowchart TD
    subgraph Standalone["Standalone (Single-Member)"]
        S_Member["Member 0 (db2sysc)"]
        S_Disk[("Local / SAN Storage")]
        S_Member --> S_Disk
    end

    subgraph DPF["DPF (Shared-Nothing Data Warehouse)"]
        DPF_N0["Partition 0 (Coord)"]
        DPF_N1["Partition 1 (Data)"]
        DPF_N2["Partition 2 (Data)"]
        D_Disk0[("Disk Part 0")]
        D_Disk1[("Disk Part 1")]
        D_Disk2[("Disk Part 2")]
        DPF_N0 <-->|"FCM Network"| DPF_N1
        DPF_N0 <-->|"FCM Network"| DPF_N2
        DPF_N0 --> D_Disk0
        DPF_N1 --> D_Disk1
        DPF_N2 --> D_Disk2
    end

    subgraph pureScale["pureScale (Shared-Disk Active-Active OLTP)"]
        CF1["CF Primary (GBP / GLM)"]
        M1["Member 1"]
        M2["Member 2"]
        GPFS[("Shared GPFS Storage (IBM Storage Scale)")]
        M1 <-->|"RDMA (RoCE/IB)"| CF1
        M2 <-->|"RDMA (RoCE/IB)"| CF1
        M1 --> GPFS
        M2 --> GPFS
    end
```

### Core Architectural Differences:
1. **Standalone (Single Instance):** A single `db2sysc` process manages all bufferpools and disk storage. High availability is achieved via HADR log shipping to a standby server.
2. **DPF (Shared-Nothing Data Warehouse):** Data is horizontally partitioned across multiple database partitions defined in `db2nodes.cfg`. Rows are hash-distributed based on a distribution key (`DISTRIBUTE BY HASH`). Each partition owns its dedicated CPU, RAM, and disk space. Partitions exchange intermediate query results using the Fast Communication Manager (FCM).
3. **pureScale (Shared-Disk Active-Active OLTP):** Multiple active database members read and write to a single shared GPFS filesystem concurrently. Transaction locks and dirty pages are coordinated in microsecond timeframes by a centralized **Cluster Caching Facility (CF)** hosting the Group Buffer Pool (GBP) and Global Lock Manager (GLM) over RDMA.

---

## 3. Choose an Approach

| Feature / Metric | Standalone Single-Member | DPF (Shared-Nothing) | pureScale (Shared-Disk) |
|---|---|---|---|
| **Primary Workload** | General Purpose OLTP & SMB | Data Warehousing & Analytics (OLAP) | Mission-Critical Active-Active OLTP |
| **Scalability Target** | Vertical (Scale-Up RAM/CPU) | Horizontal (Scale-Out Partitions) | Horizontal Active-Active Scale-Out |
| **Data Distribution** | Single centralized storage | Hash-partitioned across nodes | Centralized GPFS shared storage |
| **Interconnect Need** | Standard TCP/IP | High-Speed FCM Ethernet | Dedicated Low-Latency RDMA (RoCE) |
| **Node Failure Impact** | Failover required (HADR) | Partition offline (requires redundancy) | Zero downtime; other members process |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Architectural Selection & Sizing ]
   - Select Standalone for <10 TB OLTP.
   - Select DPF for multi-terabyte data warehousing (columnar/row analytics).
   - Select pureScale for 99.999% SLA active-active OLTP.
         │
         ▼
[ Phase 2: Cluster / Topology Provisioning ]
   - Standalone: db2icrt.
   - DPF: Define multi-node db2nodes.cfg + FCM ports.
   - pureScale: Deploy GPFS + install Cluster Caching Facilities (CFs).
         │
         ▼
[ Phase 3: Operational Command Execution ]
   - DPF: Execute cross-partition commands via db2_all "db2 ...".
   - pureScale: Inspect cluster member health via db2instance -list.
         │
         ▼
[ Phase 4: Maintenance & Rolling Updates ]
   - pureScale: Perform rolling member updates with zero application downtime.
   - DPF: Perform coordinated multi-partition backup and rebalance operations.
```

---

## 5. Do the Work

### Branch 1: DPF Topology Verification and Parallel Execution (`db2_all`)
*Target:* DPF Multi-Partition Host Shell  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM`

#### Step 1: Precheck Partition Node File
```bash
# View active partition topology in DPF
cat ~/sqllib/db2nodes.cfg
```
*Expected Output:*
```
0 db2node01 0
1 db2node02 0
2 db2node03 0
```

#### Step 2: Scoped Execution — Parallel Execution Across All Partitions
```bash
# Execute command concurrently across all defined DPF partitions using db2_all
db2_all "db2 get db cfg for LABDB | grep -i LOGARCHMETH1"
```

#### Step 3: Postcheck Verification & Escalation Boundary
- Confirm every partition listed in `db2nodes.cfg` returns consistent configuration output and `rc=0`.
- **Escalation / Stop Boundary:** This inspection is read-only. If a partition is unreachable or returns communication errors (`SQL1229N`), halt multi-partition DDL/maintenance and check `db2diag.log`, FCM buffers, and passwordless SSH across hosts before proceeding.

---

### Branch 2: pureScale Cluster Inspection and Member Status
*Target:* pureScale Cluster Host Shell  
*Identity:* `db2inst1` or `root`  
*Required Authority:* `SYSADM` or OS root

#### Step 1: Precheck & Query Cluster Member and CF Status
```bash
# Confirm pureScale cluster tooling is present and query cluster state
which db2instance
db2instance -list
```

#### Step 2: Expected Result
```
ID        TYPE       STATE       HOME_HOST   CURRENT_HOST   ALERT
--        ----       -----       ---------   ------------   -----
0         MEMBER     STARTED     host01      host01         NO
1         MEMBER     STARTED     host02      host02         NO
128       CF         PRIMARY     cfhost01    cfhost01       NO
129       CF         PEER        cfhost02    cfhost02       NO
```

#### Step 3: Postcheck & Escalation Boundary
```bash
# Inspect any active cluster alerts
db2cluster -cm -list -alert
```
- **Escalation / Stop Boundary:** Read-only cluster audit. If `ALERT=YES` or a CF/member is `STOPPED`/`RESTARTING`, stop rolling maintenance and escalate via `db2cluster -cm -list -alert`, RDMA link diagnostics (`ibstat`), and `db2diag.log` rather than manually killing `db2sysc`.

---

## 6. Worked Example

### Realistic Scenario: Identifying Partition Skew in a DPF Data Warehouse
In a DPF environment, query response times degrade because data is unevenly distributed across partitions.

```bash
[db2inst1@db2node01 ~]$ db2_all "db2 'SELECT COUNT(*) FROM app.lineitem' | grep -E 'Node|1000'"

db2node01: Node 0
1500200
db2node02: Node 1
1499800
db2node03: Node 2
9820500  <-- Heavy Data Skew!
```

**Interpretation:**
- `db2_all` executed the record count concurrently across all partitions.
- Partition 2 holds ~9.8 million rows, while Partitions 0 and 1 hold ~1.5 million rows.
- Cause: The table distribution key (`DISTRIBUTE BY HASH (country_code)`) was skewed toward a single country code value.
- Remediation: Alter table distribution key to a high-cardinality column (`DISTRIBUTE BY HASH (order_id, line_number)`).

---

## 7. Diagnose Problems

### Issue 1: DPF Fast Communication Manager (FCM) Buffer Exhaustion
- **Symptom:** Parallel hash join query in DPF fails with `SQL0973N` or `SQL1229N Inter-system communication failure`.
- **Evidence Collection:**
  ```bash
  db2diag -g "FCM" -level "Severe,Error"
  db2 "GET DBM CFG" | grep -i FCM
  ```
- **Diagnostic Signature:** `db2diag.log` shows `FCM buffer pool limit reached`.
- **Root Cause:** Parallel query exchange between DPF partitions exceeded configured `FCM_NUM_BUFFERS`.
- **Safe Correction:**
  1. Increase DBM FCM buffer allocations dynamically:
     ```bash
     db2 "UPDATE DBM CFG USING FCM_NUM_BUFFERS 65536 AUTOMATIC"
     ```
  2. Restart instance: `db2stop && db2start`.
- **Recheck:** Re-run parallel query and verify clean completion.
- **Unsafe Fix to Avoid:** Do not attempt to fix FCM buffer errors by forcing single-partition processing on a multi-terabyte dataset.

### Issue 2: pureScale Cluster Caching Facility (CF) Communication Failure
- **Symptom:** Applications experience connection latency spikes; `db2instance -list` shows CF state `STOPPED` or `RESTARTING`.
- **Evidence Collection:**
  ```bash
  db2instance -list
  db2cluster -cm -list -alert
  ```
- **Diagnostic Signature:** `ALERT` column in `db2instance -list` displays `YES` for CF ID 128.
- **Root Cause:** Loss of RDMA network link on primary CF host or HBA failure.
- **Safe Correction:**
  1. Inspect network link: `ibstat` or `roce_sysfs`.
  2. Clear alert if transient link recovered:
     ```bash
     db2cluster -cm -clear -alert
     ```
  3. Secondary CF (`PEER`) automatically takes over as `PRIMARY`.
- **Recheck:** Confirm `db2instance -list` shows CF state `PRIMARY` and `ALERT=NO`.
- **Unsafe Fix to Avoid:** Never forcefully kill the `db2sysc` process on a pureScale primary CF node without utilizing `db2cluster` domain commands.

---

## 8. Practice

### Guided Lab: Inspect Topology and Execute Multi-Node Administration

#### Lab Objectives:
1. Identify current instance architecture (Standalone, DPF, or pureScale).
2. Execute topology-aware diagnostics (`db2nodes.cfg` check).
3. Validate node communication parameters.

#### Step-by-Step Procedure:
```bash
# 1. Source instance profile
. ~/sqllib/db2profile

# 2. Check for DPF node file
if [ -f ~/sqllib/db2nodes.cfg ]; then
    echo "=== DPF Architecture Detected ==="
    cat ~/sqllib/db2nodes.cfg
    db2_all "echo Node \$DB2NODE is active"
else
    echo "=== Standalone Instance Detected ==="
    db2 get instance
fi

# 3. Check for pureScale binaries/cluster manager
which db2instance 2>/dev/null && db2instance -list || echo "pureScale not enabled"

# 4. Safe Failure Drill: Probe cluster/DPF commands gracefully on a single-member host
[ -f ~/sqllib/db2nodes.cfg ] && cat ~/sqllib/db2nodes.cfg || echo "Expected: single-member standalone host (no multi-node db2nodes.cfg)"

# 5. Cleanup / Reset: Read-only topology lab; disconnect any open CLP backend
db2 terminate 2>/dev/null || true
```

**Expected Result:** Script cleanly identifies whether the instance is Standalone, DPF, or pureScale without altering any cluster or database state.

**Explanation:** Verifying `db2nodes.cfg` and `db2instance -list` before running maintenance prevents applying single-member assumptions to DPF partitions or pureScale shared-disk members.

---

## 9. Check Understanding

1. **How does data placement differ fundamentally between Db2 DPF and Db2 pureScale?**  
   *Answer:* In DPF (Shared-Nothing), table rows are hash-distributed across distinct database partitions (`db2nodes.cfg`). Each partition owns its dedicated disk storage, CPU, and RAM, exchanging intermediate results over FCM. In pureScale (Shared-Disk), all database members read and write to a single centralized GPFS filesystem concurrently, coordinating locks and pages in real-time via the Cluster Caching Facility (CF) over RDMA.

2. **What is the function of the `db2_all` utility in a DPF environment?**  
   *Answer:* `db2_all` is a shell wrapper that executes a specified CLP or operating system command concurrently across all database partitions listed in `~/sqllib/db2nodes.cfg`. It enables multi-node administration, such as running parallel backups, collecting configuration settings, or checking log files across nodes.

3. **In a pureScale cluster, what role does the Group Buffer Pool (GBP) inside the Cluster Caching Facility (CF) play?**  
   *Answer:* The GBP acts as a centralized, ultra-low-latency global shared-memory buffer pool for all cluster members. When a member modifies a data page, the page is registered in the GBP over RDMA in microseconds. Other members invalidating local buffer pool copies read the latest page version directly from the GBP, guaranteeing cross-member transactional consistency.

---

## 10. Look It Up Later

### Architecture & Topology Quick Reference:
- [ ] DPF Partition File: `cat ~/sqllib/db2nodes.cfg`.
- [ ] DPF Parallel Execution: `db2_all "db2 <command>"`.
- [ ] pureScale Cluster Status: `db2instance -list`.
- [ ] pureScale Cluster Alerts: `db2cluster -cm -list -alert`.
- [ ] Clear Cluster Alerts: `db2cluster -cm -clear -alert`.
- [ ] DPF FCM Buffer Config: `db2 get dbm cfg | grep FCM`.

### Related Lessons:
- [B-01: Instances, Databases, Members, and Request Path](B-01-instances-databases-members-request-path.md)
- [G-06: DPF and pureScale Operational Architecture & Failures](../07-hadr-replication-topologies/G-06-dpf-purescale-operations-failures-labs.md)
- [I-04: Cross-Platform Migration and Logical Data Movement](../09-change-upgrades-migration-architecture/I-04-cross-platform-migration-endianness-reconciliation.md)

### Authoritative References:
- [IBM Documentation: Setting up a partitioned database environment (DPF)](https://www.ibm.com/docs/en/db2/12.1?topic=environments-setting-up-partitioned-database)
- [IBM Documentation: Introduction to the Db2 pureScale Feature](https://www.ibm.com/docs/en/db2/12.1?topic=environment-introduction-db2-purescale)
- [IBM Documentation: Installation prerequisites for the Db2 pureScale Feature (Intel Linux)](https://www.ibm.com/docs/en/db2/12.1?topic=requirements-installation-prerequisites-db2-purescale-feature-intel-linux)
