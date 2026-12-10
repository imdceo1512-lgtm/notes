# A-01: Host, Server, Virtualization, Capacity, and Failure Domains

```
Lesson ID: A-01
Domain: 01-host-linux-readiness
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: KVM, VMware ESXi, bare-metal; NUMA architecture via numactl/libnuma.
  - AIX: PowerVM LPARs, SMT-8, Dynamic LPAR (DLPAR), dedicated vs capped/uncapped shared processors.
  - Windows: Hyper-V, NUMA node spanning, Windows Server memory limits.
  - DPF / pureScale: Requires strict failure domain separation across physical server chassis, switches, and SAN fabrics.
Required Authority: OS root (for hardware/hypervisor audits); db2inst1 for instance checks.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Verify physical vs. virtual compute topologies, NUMA layout, CPU overcommit risk, and failure domain boundaries before deploying or sizing an IBM Db2 12.1 instance.

**When to use:** During greenfield hardware provisioning, pre-install operational readiness audits, post-migration performance triage (e.g., unexplained query degradation caused by CPU steal), or when architecting high-availability (HADR / pureScale) cluster pair isolation.

**Safest first step:** Run non-destructive hardware inspection commands (`lscpu`, `numactl --hardware`, and `systemd-detect-virt`) to identify whether the host is virtualized and whether NUMA boundaries are aligned with Db2 instance memory.

---

## 2. Learn the Concept

### Virtualization & Failure Domains in Db2

Db2 is an enterprise database engine engineered to scale vertically and horizontally. At the host layer, Db2 processes (`db2sysc`) spawn lightweight Engine Dispatchable Units (EDUs) as POSIX threads. The performance of these threads depends directly on consistent CPU scheduling and low-latency memory access.

```mermaid
flowchart TD
    subgraph Host["Physical Host Architecture"]
        Node0["NUMA Node 0 (Local Socket)"]
        Node1["NUMA Node 1 (Remote Socket)"]
        RAM0["Local RAM: 128 GB (Fast Access ~60ns)"]
        RAM1["Remote RAM: 128 GB (Cross-QPI/UPI ~140ns)"]
        Node0 --- RAM0
        Node1 --- RAM1
        Node0 <-->|"Interconnect Latency"| Node1
    end

    subgraph Db2Instance["Db2 12.1 Engine (db2sysc)"]
        BufferPool["Buffer Pool (IBMDEFAULTBP)"]
        LogBuffer["Log Buffer (LOGBUFSZ)"]
        Agents["Worker EDUs (db2agent)"]
    end

    BufferPool -.->|"Optimal: Memory pinned to Node 0"| RAM0
    BufferPool -.->|"Suboptimal: Cross-NUMA Traffic"| RAM1
```

### Core Architectural Concepts:
1. **Physical vs. Virtualized Compute:** Bare-metal hosts offer deterministic CPU clock cycles and dedicated memory channels. Virtual machines (VMware, KVM, Hyper-V) introduce an abstraction layer. If a hypervisor overcommits vCPUs, Db2 suffers from **CPU Steal (`%st`)**, where the physical CPU is yielded to another tenant while Db2 holds critical shared-memory latches.
2. **NUMA (Non-Uniform Memory Access):** Modern multi-socket servers partition RAM across physical CPU sockets. Accessing memory on the local socket takes ~60 ns; accessing remote memory across Intel UPI or AMD Infinity Fabric takes 120–160 ns. Db2's Self-Tuning Memory Manager (STMM) and bufferpools can experience severe latch degradation if thread execution bounces across NUMA nodes.
3. **Failure Domains:** A failure domain encompasses all components that fail together if a single fault occurs (power supply, top-of-rack switch, hypervisor host, blade chassis, SAN controller). Primary and Standby databases in an HADR pair **must never** share the same hypervisor host, blade enclosure, or SAN storage array.

---

## 3. Choose an Approach

| Topology Option | Primary Benefit | Operational Trade-off | Best Suited For | Avoid When |
|---|---|---|---|---|
| **Bare-Metal Physical Server** | Zero hypervisor overhead, deterministic memory access, max I/O throughput | Rigid capacity scaling, longer provisioning lead times | Multi-terabyte OLTP, maximum IOPS workloads, pureScale CF nodes | Small dynamic dev/test environments requiring instant resizing |
| **Virtual Machine (Pinned / Reserved)** | Snapshotting, rapid provisioning, hardware independence | Hypervisor layer latency (~2-5%), requires strict anti-affinity rules | Enterprise production tier, standard HADR primary/standby pairs | Hypervisor hosts with overcommitted CPU (>1:1 vCPU:pCPU) |
| **Virtual Machine (Unreserved / Burstable)** | High hardware utilization, lowest infrastructure cost | Severe risk of CPU steal, latch stalls, noisy neighbor impact | Non-critical dev, CI/CD automated test instances | Production databases, latency-critical OLTP |
| **IBM PowerVM LPAR (AIX)** | Sub-core micro-partitioning, extreme memory bandwidth, dynamic DLPAR | Vendor lock-in, specialized platform skillset | High-throughput AIX Db2 enterprise workloads | Standard commodity Linux x86 cloud migrations |

---

## 4. Understand the Lifecycle

The host provisioning and validation lifecycle follows four strict sequential phases:

```
[ Phase 1: Audit & Discovery ]
   - Detect hypervisor, physical sockets, cores, threads, NUMA topology.
   - Stop/Abort Gate: If CPU overcommit is detected or anti-affinity is missing, halt deployment.
         │
         ▼
[ Phase 2: Kernel & NUMA Configuration ]
   - Configure BIOS/hypervisor CPU pinning and disable memory ballooning.
   - Set Linux vm.zone_reclaim_mode=0 to prevent aggressive local page evictions.
         │
         ▼
[ Phase 3: Baseline Stress & Steal Verification ]
   - Execute synthetic CPU/memory saturation tests.
   - Record baseline %usr, %sys, and verify %st == 0.00%.
         │
         ▼
[ Phase 4: Production Hand-off & Monitoring ]
   - Lock configuration in OS configuration management (Ansible/Puppet).
   - Enable continuous alerting on CPU steal and NUMA imbalance.
```

---

## 5. Do the Work

### Branch 1: Linux x86-64 Virtualization and NUMA Audit
*Target:* Operating System Shell  
*Identity:* `root` or privileged user  
*Required Authority:* OS Read access to `/proc` and `/sys`

#### Step 1: Precheck Environment
```bash
# Verify virtualization platform
systemd-detect-virt

# Verify physical hardware, sockets, and cores per socket
lscpu | grep -E "Model name|Socket\(s\)|Core\(s\) per socket|Thread\(s\) per core|NUMA node\(s\)"
```

#### Step 2: Scoped Execution
```bash
# Check detailed NUMA topology and node distances
numactl --hardware

# Inspect NUMA allocation hit/miss ratios
numastat -c
```

#### Step 3: Expected Result
- `systemd-detect-virt` outputs `none` (bare metal), `kvm`, or `vmware`.
- `lscpu` shows 1 or 2 threads per core. (If HyperThreading is enabled, ensure DB sizing accounts for physical cores vs logical threads).
- `numactl --hardware` reports node memory sizes and a symmetrical distance matrix (e.g., node 0 to 0 is 10; node 0 to 1 is 21).

#### Step 4: Postcheck Verification
```bash
# Confirm NUMA zone reclaim is disabled in kernel (must be 0 for Db2)
sysctl vm.zone_reclaim_mode
```
*Expected Output:* `vm.zone_reclaim_mode = 0`

#### Step 5: Rollback / Escalation Boundary
If `vm.zone_reclaim_mode` is set to 1, apply temporary runtime fix:
```bash
sysctl -w vm.zone_reclaim_mode=0
# Persist to /etc/sysctl.d/99-db2.conf
echo "vm.zone_reclaim_mode=0" >> /etc/sysctl.d/99-db2.conf
```
If `systemd-detect-virt` indicates a VM and hypervisor CPU overcommit (`%st > 0`) or missing HADR anti-affinity is detected, stop Db2 provisioning and escalate to the virtualization/infrastructure team before running `db2icrt`.

---

## 6. Worked Example

### Realistic Scenario: Multi-Socket NUMA Audit on RHEL 9
We audit a production database host `db2node01.example.com` before creating database `LABDB`.

```bash
[root@db2node01 ~]# numactl --hardware
available: 2 nodes (0-1)
node 0 cpus: 0 1 2 3 4 5 6 7 16 17 18 19 20 21 22 23
node 0 size: 64188 MB
node 0 free: 42100 MB
node 1 cpus: 8 9 10 11 12 13 14 15 24 25 26 27 28 29 30 31
node 1 size: 64512 MB
node 1 free: 43250 MB
node distances:
node   0   1 
  0:  10  21 
  1:  21  10
```

**Interpretation:**
- Host has 2 NUMA nodes with ~64 GB RAM per node (Total 128 GB).
- Node distance to remote memory is `21`, meaning remote accesses incur more than double the memory latency of local socket accesses.
- Sizing decision: Set Db2 `INSTANCE_MEMORY` such that database bufferpools do not exceed available memory, and avoid binding all worker EDUs to a single socket while leaving the other idle.

---

## 7. Diagnose Problems

### Issue 1: High CPU Steal (`%st`) on Virtualized Db2 Node
- **Symptom:** Db2 response times spike intermittently. Applications report slow queries, but `db2pd -edus` shows low overall database CPU utilization.
- **Evidence Collection:**
  ```bash
  # Run vmstat sampling every 1 second for 10 iterations
  vmstat 1 10
  # Check mpstat across all vCPUs
  mpstat -P ALL 1 5
  ```
- **Diagnostic Signature:** `vmstat` column `st` (steal) is consistently greater than `5%` (e.g., `12-25%`).
- **Root Cause:** The underlying hypervisor (VMware/KVM) is overcommitted on physical cores. A "noisy neighbor" VM is consuming physical CPU time, causing the hypervisor to pause the Db2 virtual CPU.
- **Safe Correction:**
  1. Notify virtualization team to verify vCPU-to-pCPU ratios on the ESXi/KVM cluster.
  2. Implement **100% CPU Reservation** for the Db2 VM in the hypervisor management console.
  3. Set hypervisor latency sensitivity to "High" where supported.
- **Recheck:** Re-run `vmstat 1 10` during peak load. Confirm `st` drops to `0.00%`.
- **Unsafe Fix to Avoid:** Do not attempt to mask the problem by adding more vCPUs to the VM. Adding vCPUs exacerbates hypervisor co-scheduling latency and increases cross-vCPU wait times.

### Issue 2: Excessive Cross-NUMA Page Allocations (`numa_miss`)
- **Symptom:** High system CPU (`%sys`) in `top`, elevated Db2 latch wait times (`SQLO_LT_SQLB_BPD__bpdLatch`).
- **Evidence Collection:**
  ```bash
  numastat -c
  ```
- **Diagnostic Signature:** `numa_miss` and `numa_foreign` counters are rapidly increasing relative to `numa_hit`.
- **Root Cause:** Database memory was allocated on Node 1, while client connections and `db2agent` EDUs are predominantly executing on Node 0 CPUs.
- **Safe Correction:**
  1. Configure `db2set DB2_NUMA_SUPPORT=YES` to instruct Db2 12.1 to distribute bufferpool memory evenly across NUMA nodes.
  2. Restart the Db2 instance to apply the registry parameter.
- **Recheck:** Run `numastat -p $(pgrep db2sysc)` and verify balanced allocation across NUMA nodes.
- **Unsafe Fix to Avoid:** Do not bind the entire `db2sysc` process to a single NUMA node with `numactl --cpunodebind=0` if the database memory exceeds the physical RAM of a single socket. Doing so forces immediate OS swapping!

---

## 8. Practice

### Guided Lab: Audit Host Compute and Validate Failure Domains

#### Lab Objectives:
1. Identify server virtualization type and NUMA geometry.
2. Verify kernel settings for NUMA zone reclamation.
3. Validate that primary and standby storage paths do not share a single physical mount.

#### Step-by-Step Procedure:
```bash
# 1. Check virtualization
systemd-detect-virt

# 2. Extract CPU model and topology
lscpu | grep -E "Socket|Core|NUMA"

# 3. Query NUMA hardware allocation
numactl --hardware

# 4. Check kernel zone reclaim mode
cat /proc/sys/vm/zone_reclaim_mode

# 5. Safe Failure Drill: Temporarily simulate incorrect zone_reclaim_mode
sudo sysctl -w vm.zone_reclaim_mode=1
sysctl vm.zone_reclaim_mode

# 6. Cleanup / Reset: Restore optimal production value
sudo sysctl -w vm.zone_reclaim_mode=0
sysctl vm.zone_reclaim_mode
```

**Expected Result:** `systemd-detect-virt` identifies the hypervisor or physical layer; `vm.zone_reclaim_mode` temporarily flips to `1` during the drill and returns to `0` after cleanup.

**Explanation:** Setting `vm.zone_reclaim_mode=1` forces the Linux kernel to reclaim pages aggressively within a local NUMA node instead of allocating from adjacent nodes, which stalls Db2 bufferpool and heap allocations. Restoring `0` lets Db2 manage cross-node memory cleanly without premature page eviction.

---

## 9. Check Understanding

1. **Why is a CPU steal rate of 10% significantly more damaging to a relational database like Db2 than to a stateless web server?**  
   *Answer:* When a hypervisor steals CPU time from a web worker, a single HTTP request is slightly delayed. However, when CPU time is stolen from a Db2 EDU that currently holds an internal database latch (e.g., bufferpool hash bucket latch or log buffer latch), **all other EDUs waiting for that latch across all other CPU cores are blocked immediately**. This causes an instantaneous cascading thread stall across the entire database.

2. **In a high-availability HADR topology, why is deploying the Primary VM and the Standby VM on the same physical ESXi blade enclosure considered an architectural anti-pattern?**  
   *Answer:* A blade enclosure represents a single shared failure domain (redundant power supplies, backplane, and chassis cooling). If the enclosure backplane fails or power is cut, both the primary and standby databases crash simultaneously, rendering HADR completely useless.

3. **What does a NUMA distance of 10 vs 21 indicate in `numactl --hardware` output?**  
   *Answer:* Distance 10 represents local socket memory access (relative baseline cost 1.0). Distance 21 indicates that accessing memory across the inter-socket bus incurs roughly 2.1 times the latency of local access.

---

## 10. Look It Up Later

### Host Readiness Verification Checklist:
- [ ] Run `systemd-detect-virt` to confirm compute platform.
- [ ] Run `lscpu` and document physical sockets vs logical threads.
- [ ] Run `numactl --hardware` and check memory symmetry.
- [ ] Ensure `sysctl vm.zone_reclaim_mode` is set to `0`.
- [ ] Verify hypervisor CPU reservation is 100% (zero CPU steal).
- [ ] Confirm HADR primary and standby are pinned to separate physical failure domains.

### Related Lessons:
- [A-02: Linux Identity, Permissions, and Limits](A-02-linux-identity-permissions-limits.md)
- [A-03: CPU, Memory, Paging, and Db2 EDU Diagnosis](A-03-cpu-memory-paging-edu-diagnosis.md)
- [G-01: HA vs DR vs Backup Failure Domains](../07-hadr-replication-topologies/G-01-ha-dr-backup-failure-domains-sla.md)

### Authoritative References:
- [IBM Documentation: Installation prerequisites for Db2 database servers (Linux and UNIX)](https://www.ibm.com/docs/en/db2/12.1?topic=installation-prerequisites-database-server-linux-unix)
- [IBM Documentation: Installation prerequisites for Db2 database servers (Windows)](https://www.ibm.com/docs/en/db2/12.1?topic=installation-prerequisites-database-server-windows)
- [Red Hat Enterprise Linux: Documentation Portal](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/)
