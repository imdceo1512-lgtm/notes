# A-03: CPU, Memory, Process, Paging, and Db2 EDU Diagnosis

```
Lesson ID: A-03
Domain: 01-host-linux-readiness
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (RHEL 9 / SLES 15)
Platform/Topology Notes:
  - Linux x86-64: db2sysc runs as multi-threaded process; EDUs map to POSIX threads (TIDs); Transparent HugePages (THP) must be disabled.
  - AIX: Multi-threaded db2sysc; AIX Large Pages (16 MB / 16 GB) via vmo; CPU diagnostics via topas / vmstat -v.
  - Windows: db2sysc runs as a multi-threaded Windows process; EDU threads visible via Process Explorer or PerfMon; VirtualLock memory.
  - DPF / pureScale: Multiple db2sysc processes per physical host in DPF; pureScale has dedicated Cluster Caching Facility (CF) processes.
Required Authority: OS root (for kernel sysctl, THP tuning, dmesg inspection); db2inst1 for db2pd commands.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Diagnose host CPU bottlenecks, page swapping, memory contention, and correlate operating system threads (TIDs) with internal Db2 Engine Dispatchable Units (EDUs) to isolate runaway queries without restarting the database.

**When to use:** Server CPU utilization spikes to 100%, database response times stall, OS reports swapping (`si`/`so` in `vmstat`), or the Linux Out-Of-Memory (OOM) killer threatens the `db2sysc` engine process.

**Safest first step:** Run non-destructive memory and thread diagnostics (`vmstat 1 5`, `free -m`, and `db2pd -edus`) to capture live thread IDs and paging rates before issuing service-affecting commands.

---

## 2. Learn the Concept

### Db2 Thread Architecture & OS Memory Management

In Db2 12.1, the engine process `db2sysc` is a single multi-threaded process. All engine components—client connection coordinators (`db2agent`), background prefetchers (`db2pfchr`), asynchronous page cleaners (`db2pclnr`), and transaction log writers (`db2loggw`)—operate as internal Engine Dispatchable Units (EDUs).

```mermaid
flowchart TD
    subgraph OSLevel["Linux Kernel & Host Memory"]
        OS_CPU["Physical / Virtual CPU Cores"]
        OS_Paging["Linux Swap Space (/dev/dm-swap)"]
        OS_PageCache["Linux Page Cache (Filesystem Buffers)"]
    end

    subgraph Db2Engine["Db2 Process: db2sysc (PID 14829)"]
        EDU_LogGW["db2loggw (TID 14835) - Flushes Logs"]
        EDU_Agent1["db2agent (TID 14840) - Executes SQL"]
        EDU_PClnr["db2pclnr (TID 14838) - Flushes Dirty Pages"]
        
        Db2Mem["Database Memory (Buffer Pools, Package Cache, Sort)"]
    end

    OS_CPU <-->|"Context Switches"| EDU_Agent1
    OS_CPU <-->|"Disk I/O Flush"| EDU_LogGW
    Db2Mem -.->|"STMM Memory Allocation"| OS_PageCache
    Db2Mem -.->|"DANGER: Kernel Paging"| OS_Paging
```

### Critical Architectural Nuances:
1. **Thread ID (TID) to EDU Mapping:** The Linux kernel monitors execution threads by their OS Thread ID (LWP/TID). Db2 assigns an internal integer `EDUID` to each thread. To identify which specific SQL statement or application is consuming 100% of a CPU core, you must correlate the OS TID from `top -H` with the `db2pd -edus` output.
2. **Transparent HugePages (THP) Hazard:** Linux Transparent HugePages dynamically merges standard 4 KB memory pages into 2 MB huge pages. During runtime, the kernel daemon `khugepaged` locks large contiguous memory ranges, causing massive shared-memory latch stalls (`SQLO_LT_SQLB_BPD`) inside Db2. **THP must always be disabled on Db2 hosts.**
3. **Double Buffering:** By default, if filesystem caching is active, pages read into Db2 bufferpools are also duplicated in the Linux Page Cache. This cuts usable host RAM in half and provokes unnecessary swap paging.

---

## 3. Choose an Approach

| Memory / Paging Mechanism | Recommended Configuration | Problematic Alternative | Why the Alternative Fails |
|---|---|---|---|
| **Transparent HugePages (THP)** | `never` (Disabled in GRUB) | `always` (Default Linux) | `khugepaged` page compaction halts Db2 worker threads, inducing false hangs |
| **Linux Swappiness** | `vm.swappiness = 1` or `10` | Default `vm.swappiness = 60` | Kernel aggressively pages out database memory even when free RAM exists |
| **Filesystem Caching** | Direct I/O (`NO FILE SYSTEM CACHING`) | Buffered I/O | Wastes host memory via double buffering; page cache evictions stall I/O |
| **Db2 Memory Manager** | Automatic STMM (`SELF_TUNING_MEM=ON`) | Fixed memory allocations | Fails to adapt dynamically when sort or bufferpool demands shift |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Kernel Memory Baseline ]
   - Disable Transparent HugePages in /sys/kernel/mm/transparent_hugepage/.
   - Configure vm.swappiness <= 10.
         │
         ▼
[ Phase 2: Runtime Observation & Metric Collection ]
   - Sample vmstat 1 5 to verify zero paging (si=0, so=0).
   - Sample mpstat -P ALL to identify single-core CPU saturation.
         │
         ▼
[ Phase 3: High-CPU / Thread Isolation ]
   - Run top -H -p $(pgrep db2sysc) to locate hot OS Thread ID (TID).
   - Match TID to Db2 EDUID using db2pd -edus.
   - Query MON_GET_ACTIVITY or db2pd -applications to locate rogue SQL.
         │
         ▼
[ Phase 4: Safe Intervention ]
   - Force rogue application handle if non-responsive: db2 "FORCE APPLICATION (<handle>)".
   - Verify thread termination and CPU normalization.
```

---

## 5. Do the Work

### Branch 1: Thread Isolation and High-CPU Troubleshooting
*Target:* Operating System Shell & Db2 CLP  
*Identity:* `root` (for OS thread analysis) / `db2inst1` (for Db2 diagnostics)  
*Required Authority:* OS read access; `SYSADM` or `SYSMON` in Db2

#### Step 1: Precheck System CPU and Paging Rates
```bash
# Check CPU distribution and swap in/out (si / so)
vmstat 1 5
```
*Verification:* Ensure columns `si` and `so` remain `0`.

#### Step 2: Scoped Execution — Locate Top OS Thread ID (TID)
```bash
# Locate db2sysc PID
DB2PID=$(pgrep -o db2sysc)
echo "Db2 Engine PID: ${DB2PID}"

# Find the top CPU-consuming thread within db2sysc
top -b -n 1 -H -p ${DB2PID} | grep -E "PID|db2" | head -n 5
```

#### Step 3: Match OS TID to Db2 Engine Dispatchable Unit (EDU)
```bash
# Switch to instance owner and inspect EDUs
su - db2inst1 -c "db2pd -edus" | grep -E "EDU ID|TID|db2agent"
```

#### Step 4: Postcheck Verification — Locate Offending Application
```bash
# If EDU is a db2agent, find the corresponding application handle
su - db2inst1 -c "db2pd -agents" | grep "<EDUID>"
```

#### Step 5: Rollback / Escalation Boundary
This diagnostic workflow is read-only until you intervene on a session. If a single runaway query is saturating CPU and cannot wait for tuning, disconnect only that application handle:
```bash
# Safely disconnect the single offending application handle
su - db2inst1 -c "db2 'FORCE APPLICATION (<AppHandle>)'"
```
**Escalation Boundary:** Never `kill -9` an individual `db2agent` TID or `db2sysc` (which crashes the entire instance and forces crash recovery). If OS swapping (`so > 0`) or OOM risk persists across the host after forcing rogue handles, capture `vmstat 1 5` and `free -m` and escalate to infrastructure/capacity engineering to add RAM or lower `INSTANCE_MEMORY`.

---

## 6. Worked Example

### Realistic Scenario: Resolving 100% CPU Saturation on Host
A reporting query enters an infinite nested-loop join, pegging a single CPU core at 100%.

```bash
[root@db2node01 ~]# top -b -n 1 -H -p 14829 | head -n 8
    PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
  15210 db2inst1  20   0   18.4g   8.2g   7.1g R  99.9  12.8   4:12.80 db2sysc

[db2inst1@db2node01 ~]$ db2pd -edus | grep 15210
15210      48         db2agent (LABDB) 0

[db2inst1@db2node01 ~]$ db2pd -agents | grep " 48 "
0x00007f9c24018080 48         14829      15210      932        LABDB

[db2inst1@db2node01 ~]$ db2 "SELECT APPLICATION_HANDLE, APPLICATION_NAME, ELAPSED_TIME_SEC FROM TABLE(MON_GET_CONNECTION(932, -2))"

APPLICATION_HANDLE   APPLICATION_NAME     ELAPSED_TIME_SEC
-------------------- -------------------- --------------------
                 932 db2clp_batch                         1240

[db2inst1@db2node01 ~]$ db2 "FORCE APPLICATION (932)"
DB20000I  The FORCE APPLICATION command completed successfully.
```

**Interpretation:**
- OS Thread ID `15210` was consuming 99.9% CPU.
- `db2pd -edus` mapped TID `15210` to `EDUID 48` (`db2agent`).
- `db2pd -agents` revealed `AppHandle 932`.
- `FORCE APPLICATION (932)` terminated the rogue query without restarting `db2sysc`.

---

## 7. Diagnose Problems

### Issue 1: Linux Out-Of-Memory (OOM) Killer Terminates `db2sysc`
- **Symptom:** Db2 abruptly crashes without writing an entry to `db2diag.log`. Clients disconnect with `SQL30081N`.
- **Evidence Collection:**
  ```bash
  dmesg -T | grep -i -E "oom|killed process"
  grep -i oom /var/log/messages
  ```
- **Diagnostic Signature:**
  `Out of memory: Kill process 14829 (db2sysc) score ... or sacrifice child`
- **Root Cause:** Host physical RAM was overcommitted. Db2 `INSTANCE_MEMORY` was set higher than physical memory, or another process consumed memory, forcing the kernel OOM killer to terminate the largest memory consumer (`db2sysc`).
- **Safe Correction:**
  1. Set Db2 `INSTANCE_MEMORY` to a fixed percentage (e.g., 75-80% of physical RAM) instead of unconstrained memory:
     ```bash
     db2 update dbm cfg using INSTANCE_MEMORY 80 AUTOMATIC
     ```
  2. Increase Linux `vm.min_free_kbytes` to ensure kernel memory reservations are maintained:
     ```bash
     sysctl -w vm.min_free_kbytes=1048576
     ```
  3. Start Db2: `db2start`.
- **Recheck:** Run `free -m` and monitor `dmesg` during peak load.
- **Unsafe Fix to Avoid:** Do not add massive swap files as a substitute for real RAM. When Db2 bufferpools swap to disk, latency jumps from nanoseconds to milliseconds, crashing query throughput.

### Issue 2: Transparent HugePages (THP) Inducing Latch Stalls
- **Symptom:** Periodic database freezes lasting 10 to 60 seconds. `db2diag.log` shows latch wait warnings (`SQLO_LT_SQLB_BPD`).
- **Evidence Collection:**
  ```bash
  cat /sys/kernel/mm/transparent_hugepage/enabled
  cat /sys/kernel/mm/transparent_hugepage/defrag
  ```
- **Diagnostic Signature:** Output displays `[always] madvise never` instead of `always madvise [never]`.
- **Root Cause:** The Linux kernel dynamically attempts to defragment memory to form 2 MB pages, locking memory pages currently used by Db2 bufferpools.
- **Safe Correction:**
  1. Temporarily disable THP at runtime:
     ```bash
     echo never > /sys/kernel/mm/transparent_hugepage/enabled
     echo never > /sys/kernel/mm/transparent_hugepage/defrag
     ```
  2. Persist in GRUB kernel arguments (`/etc/default/grub`):
     Append `transparent_hugepage=never` to `GRUB_CMDLINE_LINUX` and re-generate `grub.cfg`.
- **Recheck:** Verify `cat /sys/kernel/mm/transparent_hugepage/enabled` shows `[never]`.
- **Unsafe Fix to Avoid:** Do not leave `defrag` set to `always` even if `enabled` is set to `madvise`.

---

## 8. Practice

### Guided Lab: Correlate Linux OS Threads with Db2 EDUs

#### Lab Objectives:
1. Identify the master `db2sysc` process and child EDU threads.
2. Correlate an active worker thread with a client connection.
3. Validate kernel HugePages settings.

#### Step-by-Step Procedure:
```bash
# 1. Locate db2sysc PID
pgrep -o db2sysc

# 2. Display all active threads within db2sysc
ps -T -p $(pgrep -o db2sysc) -o pid,tid,class,rtprio,comm | head -n 10

# 3. Dump Db2 internal EDU table
db2pd -edus

# 4. Check THP status and swappiness
cat /sys/kernel/mm/transparent_hugepage/enabled
cat /proc/sys/vm/swappiness

# 5. Safe Failure Drill: Simulate a traceable long-running session and verify EDU-to-handle correlation
db2 "CONNECT TO LABDB"
db2 "CALL DBMS_ALERT.WAITONE('LAB_DRILL_EVT', ?, ?, 30)" >/dev/null 2>&1 &
DRILL_BG_PID=$!
sleep 1
TEST_HANDLE=$(db2 -x "SELECT APPLICATION_HANDLE FROM TABLE(MON_GET_CONNECTION(NULL, -2)) WHERE APPLICATION_NAME LIKE 'db2bp%' FETCH FIRST 1 ROWS ONLY")
echo "Target Handle: ${TEST_HANDLE}"
db2pd -agents | grep -E "AppHandl|${TEST_HANDLE}"
db2 "FORCE APPLICATION (${TEST_HANDLE})"
wait ${DRILL_BG_PID} 2>/dev/null

# 6. Cleanup / Reset: Read-only host audit; close CLP backend and clear temp shell vars
db2 "TERMINATE"
unset DRILL_BG_PID TEST_HANDLE
```

**Expected Result:** Every active TID in `ps -T` maps to an EDU in `db2pd -edus`, THP reports `[never]`, and forcing the drill `AppHandle` terminates only the test session without affecting `db2sysc`.

**Explanation:** Correlating OS Thread IDs (`ps -T` / `top -H`) with `db2pd -edus` and `db2pd -agents` pinpoints the exact Db2 `APPLICATION_HANDLE` responsible for CPU consumption so you can isolate and force a single rogue connection safely.

---

## 9. Check Understanding

1. **Why must Transparent HugePages (THP) be disabled on Linux servers hosting Db2 databases?**  
   *Answer:* The background Linux memory defragmentation daemon (`khugepaged`) locks large contiguous blocks of virtual memory to consolidate 4 KB pages into 2 MB pages. When these locks intersect with Db2's shared memory (bufferpools and lock lists), database worker threads stall waiting for memory access, creating cascading internal latch timeouts and intermittent application freezes.

2. **If `top` reports that `db2sysc` is consuming 95% CPU, why is it incorrect to immediately kill or force the entire `db2sysc` process?**  
   *Answer:* `db2sysc` is the container process for the entire database engine, housing dozens or hundreds of EDU threads. Killing `db2sysc` crashes the entire database instance for all users. The correct operational approach is to inspect thread-level CPU via `top -H`, identify the single rogue `db2agent` thread ID, map it to an application handle via `db2pd -edus`, and force only that specific rogue connection.

3. **What is indicated by non-zero values in the `so` (swap-out) column of `vmstat 1 5` on a production Db2 host?**  
   *Answer:* Non-zero `so` indicates that the Linux kernel is actively evicting memory pages from RAM to physical disk swap space. If Db2 database memory is swapped out, sub-microsecond in-memory page reads are transformed into high-latency disk reads, resulting in catastrophic database slowdowns.

---

## 10. Look It Up Later

### Memory & EDU Diagnostic Checklist:
- [ ] Confirm THP is disabled: `cat /sys/kernel/mm/transparent_hugepage/enabled` is `[never]`.
- [ ] Set `sysctl vm.swappiness` to `1` or `10`.
- [ ] Monitor paging: `vmstat 1 5` must maintain `si=0` and `so=0`.
- [ ] Isolate hot threads: `top -H -p $(pgrep db2sysc)`.
- [ ] Map TID to EDU: `db2pd -edus`.
- [ ] Map EDU to AppHandle: `db2pd -agents`.
- [ ] Eliminate rogue session: `db2 "FORCE APPLICATION (<handle>)"`.

### Related Lessons:
- [A-01: Host Virtualization and Failure Domains](A-01-host-virtualization-failure-domains.md)
- [B-05: Agents, EDUs, Units of Work, and Memory Areas](../02-db2-foundations-architecture/B-05-agents-edus-uow-memory-areas.md)
- [E-04: Connections, Applications, and Long-Running Work](../05-monitoring-diagnostics/E-04-connections-applications-uow-long-running.md)

### Authoritative References:
- [IBM Documentation: Installation prerequisites for Db2 database servers (Linux and UNIX)](https://www.ibm.com/docs/en/db2/12.1?topic=installation-prerequisites-database-server-linux-unix)
- [IBM Documentation: Configuration parameters summary](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-configuration-summary)
- [IBM Support: Disabling Transparent HugePages for Db2 on Linux](https://www.ibm.com/support/pages/node/628173)
