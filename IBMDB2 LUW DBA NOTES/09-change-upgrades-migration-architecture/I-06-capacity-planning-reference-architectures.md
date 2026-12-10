# I-06: Capacity Planning and Reference Architectures with Recovery/Failover Headroom

```
Lesson ID: I-06
Domain: 09-change-upgrades-migration-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Enterprise OLTP & Analytics Reference Architectures)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Hardware sizing rules for CPU, RAM, Storage (`/db2data`, `/db2log`, `/db2arch`, `/db2bkp`, `TEMPSPACE`), and Network/HADR bandwidth.
  - DPF / pureScale: In DPF, size per-partition RAM/CPU + FCM network bandwidth; in pureScale, size CF memory (`CF_GBP_SZ` + `CF_LOCK_SZ` + `CF_SCA_SZ`) + RDMA interconnect + shared GPFS IOPS.
Required Authority: Enterprise Architect / Senior DBA (`ADMIN_GET_TAB_INFO`, `MON_GET_TABLESPACE`, `MON_GET_TRANSACTION_LOG`).
Verification Status: Reference-checked against IBM Db2 12.1 sizing guidelines; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Design Db2 12.1 reference architectures and capacity models that survive real-world spikes, **N+1 node failover**, **Classic `REORG` 2x largest-table scratch space**, **HADR peak log bursts**, and **N+1 local backup retention**, preventing the classic "everything ran fine until we ran REORG or failed over" failure.

**When to use:** Sizing new greenfield Db2 servers/VMs, reviewing annual growth forecasts, validating HADR standby parity, or diagnosing unexpected out-of-space/CPU saturation during maintenance.

**Safest first step:** Measure current physical object footprint (`ADMIN_GET_TAB_INFO`), peak log generation rate (MB/sec during `LOAD`/`REORG`/batch), and largest single table size **before** quoting hardware!

---

## 2. Learn the Concept

### Enterprise Reference Architectures & The Four Headroom Rules

Sizing for "average Tuesday utilization" guarantees an outage during Friday batch or failover. Production capacity must include explicit **operational headroom**:

```mermaid
flowchart TD
    subgraph RefArch["Standard Enterprise HA+DR Reference Architecture"]
        Apps["App Tier (ACR + TLS 1.3)"]
        Prim["Primary (Site A / AZ-1)\nCPU <= 65% Peak | Dedicated /db2log"]
        HA["HA Standby (Site A / AZ-2)\nIDENTICAL Specs to Primary! (NEARSYNC)"]
        DR["DR Aux Standby (Site B)\nASYNC/SUPERASYNC + Off-Host Vault"]
        Apps --> Prim
        Prim <-->|"Low-Latency LAN < 2ms"| HA
        Prim -.->|"WAN Link"| DR
    end

    subgraph StorageHeadroom["Mandatory Storage Headroom Stack"]
        S1["Active Data + Indexes (100%)"]
        S2["+ 12-18 Month Growth"]
        S3["+ 2x Largest Single Table\n(Classic REORG / TEMPSPACE!)"]
        S4["+ 20% Filesystem Slack (Avoid SQL0968C)"]
    end
```

### The Four Non-Negotiable Sizing Rules:
1. **CPU Rule (`<= 65–70%` Peak Target, N+1 Standby Parity):**
   - Never run a Primary above 70% peak CPU—leave 30% headroom for spikes, `RUNSTATS`/`BACKUP`, and OS overhead.
   - **Standby Parity:** An HADR Standby must have **identical CPU and RAM** to the Primary! Sizing a "cheap small Standby" fails the instant you fail over onto it during peak hours!
2. **Memory Rule (`INSTANCE_MEMORY <= 80% Host RAM`):**
   - Reserve >= 20% of physical RAM for the Linux kernel, page caches (for archive reads/backups), SSH/agents, and burst buffers so the OOM killer never fires (`A-03`).
3. **Storage Headroom Rule (The "2x Largest Table" Trap):**
   - Suppose `/db2data` is `1,000 GB` with `700 GB` used (`30%` free!). Sounds healthy—until you run Classic offline `REORG` on a `400 GB` table (`APP.TRANSACTIONS`), which needs `400 GB` shadow copy + `TEMPSPACE`! Always reserve **at least `2x` your single largest table's physical size** (or separate `TEMPSPACE` onto a generous mount) plus 20% filesystem safety slack!
4. **Network & HADR Bandwidth Rule:**
   - Do **not** size HADR WAN bandwidth for *average* daily log rate! Size for **peak batch / `REORG` / `LOAD` log generation rate** (MB/sec)—otherwise HADR falls hours behind every night during maintenance!
5. **Architect Multi-Tenant & Licensing Boundaries:**
   - **Separate Instances vs. Multiple DBs vs. Single-DB Schemas:** Use **separate instances** (`db2inst1`, `db2inst2`) when strict OS/kernel/fix-pack/restart isolation is required; use **multiple DBs in 1 instance** when sharing binaries (`INSTANCE_MEMORY`) with independent backup/HADR lifecycles (remember to cap `DATABASE_MEMORY` so STMM does not oscillate across DBs!); use **schemas + WLM + RCAC/LBAC in 1 DB** for high-density SaaS multi-tenancy.
   - **Licensing Check (`db2licm -l`):** Size **Virtual Processor Cores (VPC)** across Primary and active HADR Standbys (if `DB2_HADR_ROS` reads-on-standby is enabled, the Standby is active and typically requires full VPC licensing; verify edition caps for Standard vs Advanced!).

---

## 3. Choose an Approach

| Workload Profile | Reference Topology | Key Sizing Priority |
|---|---|---|
| **Standard OLTP (< 10 TB)** | Primary + Local HA Standby (`NEARSYNC`) + Remote DR Aux (`ASYNC`/`SUPERASYNC`) + Off-Host Vault | NVMe/low-latency `/db2log` (`w_await < 5 ms`), RAM for >98% OLTP BP Hit Ratio |
| **Mission-Critical Active-Active OLTP** | **pureScale** (2+ Members + 2 CFs on GPFS) + Remote HADR Cluster | RoCE/IB RDMA bandwidth, CF Group Buffer Pool RAM (`CF_GBP_SZ`), GPFS IOPS |
| **Multi-TB Analytical Warehouse** | **DPF** (4–32 Partitions, Column-Organized `BLU`) + SAN/NVMe | Memory per partition (BLU runs in-memory columnar!), 25/100GbE FCM interconnect |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Measure Actual Footprint & Peak Rates ]
   - Query ADMIN_GET_TAB_INFO for data/index/LOB sizes + largest single table.
   - Measure peak CPU, IOPS, and MB/sec log generation during batch/REORG.
         │
         ▼
[ Phase 2: Apply Headroom Multipliers ]
   - CPU: Peak / 0.65 -> pCPU count (vCPU pinned 1:1, zero steal).
   - RAM: Active Working Set + Sort + Logs + 20% OS Reserve.
   - Disk: (Used + Growth + 2x Largest Table) / 0.80.
         │
         ▼
[ Phase 3: Validate HADR / Backup / Failover Paths ]
   - Verify Standby = Primary hardware specs.
   - Size /db2bkp = (NUM_DB_BACKUPS + 1) * Full + Deltas + 20% (F-02).
         │
         ▼
[ Phase 4: Quarterly Capacity Review ]
   - Track monthly growth trend; expand LVM/storage BEFORE hitting 80% threshold.
```

---

## 5. Do the Work

### Branch 1: Extract Exact Footprint, Largest-Table Reserve, and Log Rate Metrics
*Target:* Db2 CLP on `LABDB`  
*Identity:* `db2inst1`  
*Required Authority:* `SYSMON` / `DATAACCESS`

#### Step 1: Precheck Current Table & Tablespace Sizes
```bash
# 1. Total database physical footprint (Data + Index + LOB in MB)
db2 "SELECT DEC(SUM(DATA_OBJECT_P_SIZE + INDEX_OBJECT_P_SIZE + LONG_OBJECT_P_SIZE + LOB_OBJECT_P_SIZE)/1024.0, 12, 2) AS TOTAL_DB_MB \
     FROM TABLE(ADMIN_GET_TAB_INFO(NULL, NULL))"

# 2. Identify Top 5 Largest Tables (determines Classic REORG 2x scratch headroom!)
db2 "SELECT TABSCHEMA, TABNAME, \
            DEC((DATA_OBJECT_P_SIZE + INDEX_OBJECT_P_SIZE)/1024.0, 12, 2) AS TAB_MB \
     FROM TABLE(ADMIN_GET_TAB_INFO(NULL, NULL)) \
     WHERE TABSCHEMA NOT LIKE 'SYS%' \
     ORDER BY TAB_MB DESC FETCH FIRST 5 ROWS ONLY"

# 3. Inspect current tablespace utilization across storage paths
db2 "SELECT TBSP_NAME, TBSP_TOTAL_SIZE_KB/1024 AS TOTAL_MB, \
            TBSP_USED_SIZE_KB/1024 AS USED_MB, TBSP_UTILIZATION_PERCENT \
     FROM TABLE(MON_GET_TABLESPACE('', -2))"
```

#### Step 2: Estimate Peak Transaction Log Generation Rate
```bash
# Sample LOG_WRITES / OS_WRITES or count archived log files per peak hour:
ls -lh --time-style=long-iso /db2arch/db2inst1/LABDB/NODE0000/LOGSTREAM0000/C0000000/ | tail -n 20
```

#### Step 3: Expected Result
- Exact total MB, largest table MB (establishing the `REORG` scratch reserve), and peak archive log MB/hour.

#### Step 4: Escalation / Stop Boundary
- Read-only capacity sizing audit; do not execute Classic `REORG` or approve failover readiness if headroom checks fail.
- **Stop & Escalate:** If `/db2data` or `/db2temp` free space is less than `1.5x–2x` the largest single table size (`TAB_MB`), or if an HA/DR Standby has fewer CPU cores or less RAM than the Primary, block maintenance/cutover sign-off and escalate for storage expansion, range partitioning, or compute parity.

---

## 6. Worked Example

### Realistic Scenario: Sizing Storage, RAM, and WAN for a 1 TB OLTP + HADR Deployment
Design specs for a new Tier-1 database: `1,000 GB` current data, largest table = `350 GB`, growth = `300 GB/yr`, peak log rate = `40 MB/sec` during nightly batch.

```text
1. Compute & RAM Sizing (Primary AND Identical HA Standby):
   - Peak Workload Demand: 20 physical cores -> Size 32 physical cores (62.5% peak utilization, 1:1 vCPU reserved).
   - Hot Working Set + Sort + Logs: 180 GB -> Size 256 GB Host RAM (INSTANCE_MEMORY = 200 GB = 78%).

2. Storage Layout (Separate Physical LUNs):
   - /db2data: 1,000 GB + 300 GB (1-yr growth) + 350 GB (REORG copy headroom) + 20% slack
               = 1,650 / 0.80 ≈ 2,100 GB (2.1 TB NVMe/SAN).
   - /db2temp: Dedicated 500 GB (> 1.2x largest 350 GB table for Classic REORG/SORT spills!).
   - /db2log:  Dedicated 100 GB RAID-10/Flash LUN (w_await < 2 ms).
   - /db2bkp:  (NUM_DB_BACKUPS=3 + 1) * 450 GB compressed + 7*50 GB deltas + 20% = ~2,600 GB.
   - /db2arch: 7 days local cache * 150 GB/day + 25% = ~1,300 GB.

3. Network & HADR Sizing:
   - Peak batch log rate = 40 MB/sec = 320 Mbps!
   - A 100 Mbps WAN link WOULD FAIL! Provision >= 1 Gbps dedicated HADR link.
```

**Interpretation:**
- Explicitly accounting for the `350 GB` largest table (both in `/db2data` and `/db2temp`), the `N+1` backup slot, and the `320 Mbps` peak log rate prevents unexpected outages during maintenance and failovers.

---

## 7. Diagnose Problems

### Issue 1: `SQL0289N` / `SQL0968C` During Maintenance Despite "30% Free Space"
- **Symptom:** Monitoring showed `/db2data` at 70% used (`300 GB` free), yet running `REORG TABLE app.big_fact USE TEMPSPACE1` or shadow-copy Classic `REORG` crashed the disk!
- **Evidence Collection:**
  ```bash
  db2 "SELECT TABNAME, (DATA_OBJECT_P_SIZE + INDEX_OBJECT_P_SIZE)/1024 AS MB FROM TABLE(ADMIN_GET_TAB_INFO('APP','BIG_FACT'))"
  df -h /db2data /db2temp
  ```
- **Diagnostic Signature:** `APP.BIG_FACT` is `380 GB`—larger than the `300 GB` free space!
- **Root Cause:** Capacity model used generic "20% free" rule without factoring in the **size of the single largest table** for Classic `REORG` / `LOAD` / `ALTER` rebuilds.
- **Safe Correction:**
  1. Either expand `/db2data` and `/db2temp` so free space exceeds `1.5x–2x` the largest table, OR partition huge tables (`RANGE PARTITIONING` by month/year) so you only ever `REORG` one 30 GB partition at a time!
- **Recheck:** Verify `df -h` free space exceeds largest partition/table size.
- **Unsafe Fix to Avoid:** Never run `INPLACE REORG` as an emergency workaround on a 380 GB table without first checking `/db2arch` space—an in-place `REORG` of 380 GB can generate **500+ GB** of archive logs!

### Issue 2: Under-Sized DR Standby Collapses When Promoted to Primary
- **Symptom:** DR test takeover succeeds, then CPU hits 100% and `vmstat` swaps heavily (`so > 0`), crashing apps!
- **Evidence Collection:** Compare `lscpu` and `free -m` between Primary and Standby hosts (`A-01`).
- **Diagnostic Signature:** Primary has `32 cores / 256 GB RAM`; Standby was provisioned with `8 cores / 64 GB RAM` ("because it was just sitting standby!").
- **Root Cause:** Cost-cutting on Standby hardware violated **N+1 Standby Parity**.
- **Safe Correction:** Enforce equal compute/RAM capacity on HA Standbys (and documented reduced-SLA mode or dynamic cloud scale-up runbooks on DR Standbys if scaled down in steady state).
- **Recheck:** Verify `lscpu` and `free -m` match capacity requirements on failover hosts.
- **Unsafe Fix to Avoid:** Never accept a "50% smaller Standby" while promising a 100%-throughput Tier-0 SLA after failover!

---

## 8. Practice

### Guided Lab: Audit Current `LABDB` Object Footprint & Build a Headroom Summary

#### Lab Objectives:
1. Run `ADMIN_GET_TAB_INFO` to find total database size and largest single table.
2. Inspect `MON_GET_TABLESPACE` and `df -h` headroom.
3. Compute the exact minimum free space required to Classic-REORG the largest table safely.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB
db2 "CONNECT TO LABDB"

# 2. Measure total database object size & largest user table
db2 "SELECT DEC(SUM(DATA_OBJECT_P_SIZE + INDEX_OBJECT_P_SIZE + LOB_OBJECT_P_SIZE)/1024.0, 10, 2) AS TOTAL_MB \
     FROM TABLE(ADMIN_GET_TAB_INFO(NULL, NULL))"

db2 "SELECT TABSCHEMA, TABNAME, DEC((DATA_OBJECT_P_SIZE + INDEX_OBJECT_P_SIZE)/1024.0, 10, 2) AS TAB_MB \
     FROM TABLE(ADMIN_GET_TAB_INFO(NULL, NULL)) WHERE TABSCHEMA NOT LIKE 'SYS%' \
     ORDER BY TAB_MB DESC FETCH FIRST 5 ROWS ONLY"

# 3. Check tablespace utilization and host filesystem capacity
db2 "SELECT TBSP_NAME, TBSP_UTILIZATION_PERCENT FROM TABLE(MON_GET_TABLESPACE('', -2))"
db2 "CONNECT RESET"
df -h /db2data /db2log /db2arch 2>/dev/null || df -h /
```

**Expected Result:** Exact footprint, largest table MB, and filesystem headroom displayed cleanly.

#### Safe Failure Drill:
- Compare the largest `TAB_MB` returned by `ADMIN_GET_TAB_INFO` against the available space reported by `df -h`: if `available_MB < largest_TAB_MB`, running a Classic offline `REORG TABLE` would trigger `SQL0289N` / `SQL0968C` out-of-space failure mid-copy—proving why "20% free" is unsafe when one table exceeds 20% of the database.

#### Cleanup / Reset:
- Read-only capacity audit lab; `db2 "CONNECT RESET"` closes the connection cleanly with no database or filesystem changes.

#### Explanation:
- Quantifying `ADMIN_GET_TAB_INFO` object footprints, largest-table `REORG` reserve, tablespace utilization, and filesystem capacity prevents out-of-space maintenance crashes and under-sized failover hosts.

---

## 9. Check Understanding

1. **Why can a database filesystem with "30% free space" still fail with `SQL0968C` during routine maintenance?**  
   *Answer:* If the single largest table occupies 40% of the database (`> 30%` free space), running a Classic offline `REORG` creates a full shadow copy before swapping containers—exceeding available disk space! You must reserve headroom `>=` the largest table's size (or use range partitioning).

2. **Why should HADR Standby hosts have identical CPU and RAM specs to the Primary, and HADR links be sized for *peak* batch log rate?**  
   *Answer:* During failover, the Standby immediately assumes 100% of Primary workload; an undersized Standby collapses under load. Similarly, sizing the HADR network for *average* daily log rate causes massive `LOG_GAP` backlogs every night during peak batch/`LOAD`/`REORG` log bursts.

3. **How much host RAM should `INSTANCE_MEMORY` reserve for Linux OS stability?**  
   *Answer:* Cap `INSTANCE_MEMORY` at roughly **75–80%** of physical host RAM, leaving >= 20% headroom for the Linux kernel, filesystem caches during backup/archive reads, monitoring agents, and preventing OS OOM-killer (`A-03`).

---

## 10. Look It Up Later

### Capacity & Reference Architecture Quick Checklist:
- [ ] **CPU:** Target `<= 65–70%` peak; Standby parity = 100% of Primary cores/RAM.
- [ ] **Memory:** `INSTANCE_MEMORY <= 80%` physical RAM (`vmstat si/so = 0`).
- [ ] **Data Storage:** `(Data + Growth + Largest_Table_REORG_Reserve) / 0.80`.
- [ ] **Log Storage:** Dedicated LUN (`w_await < 5ms`), sized for `LOGPRIMARY + LOGSECOND`.
- [ ] **Backup Storage:** `(NUM_DB_BACKUPS + 1) * Compressed_Full + Deltas + 20%`.
- [ ] **HADR Link:** Size for **peak** MB/sec batch/REORG log generation rate, not daily average!

### Related Lessons:
- [A-01: Host, Server, Virtualization, and Failure Domains](../01-host-linux-readiness/A-01-host-virtualization-failure-domains.md)
- [F-02: RPO/RTO, Backup Design, Retention, and Rehearsal](../06-logging-backup-recovery/F-02-rpo-rto-backup-design-retention-rehearsal.md)
- [K-04: Enterprise Capstone Architecture and Ops](../11-senior-dba-capstone/K-04-enterprise-capstone-architecture-ops.md)

### Authoritative References:
- [IBM Documentation: REORG TABLE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-reorg-table)
- [IBM Documentation: High availability and disaster recovery (HADR)](https://www.ibm.com/docs/en/db2/12.1?topic=hadr-high-availability-disaster-recovery)
