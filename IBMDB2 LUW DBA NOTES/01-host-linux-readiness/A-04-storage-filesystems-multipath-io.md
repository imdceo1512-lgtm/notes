# A-04: Storage, Filesystems, Multipath, Capacity, and I/O Diagnosis

```
Lesson ID: A-04
Domain: 01-host-linux-readiness
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (RHEL 9 / SLES 15)
Platform/Topology Notes:
  - Linux x86-64: dm-multipath for SAN LUNs; XFS with Direct I/O (NO FILE SYSTEM CACHING); LVM striping across PVs.
  - AIX: Concurrent I/O (CIO) on JFS2; native MPIO; chpv / mkvg / mklv.
  - Windows: NTFS formatted with 64 KB allocation unit size (matching Db2 extent size); MPIO service.
  - DPF / pureScale: DPF requires dedicated filesystems per partition; pureScale requires GPFS / IBM Storage Scale shared cluster filesystem.
Required Authority: OS root (multipath, LVM, mkfs, mount); db2inst1 for tablespace storage group verification.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Architect, provision, and diagnose enterprise database storage, multipath failover paths, LVM volume striping, and Direct I/O configurations to ensure transaction log write latency (`w_await`) remains under 5 ms and tablespace read latency (`r_await`) remains under 15 ms.

**When to use:** Provisioning SAN LUNs or NVMe arrays for new databases, troubleshooting `SQL0968C File system is full` or `SQL0289N Cannot allocate new pages in tablespace` errors, diagnosing disk queue stalls in `iostat`, or resolving multipath path failover degradation.

**Safest first step:** Inspect storage capacity and real-time disk service times with `df -hT` and `iostat -xz 1 5` to isolate whether an issue is storage capacity exhaustion or physical device latency.

---

## 2. Learn the Concept

### Db2 Storage Hierarchy & I/O Flow

Db2 reads and writes data through tablespaces, which map to storage containers (files or raw devices) situated on OS filesystems and physical block storage:

```mermaid
flowchart TD
    subgraph Db2Layer["Db2 Database Engine"]
        TS["Tablespaces (USERSPACE1, SYSCATSPACE)"]
        Logs["Active Transaction Logs (/db2log)"]
    end

    subgraph OSFilesystem["Linux OS & Filesystem Layer"]
        XFS_Data["XFS Filesystem (/db2data) - NO FILE SYSTEM CACHING (Direct I/O)"]
        XFS_Log["XFS Filesystem (/db2log) - Dedicated Mount"]
        LVM["LVM Volume Group (vg_db2) - Striped Logical Volumes"]
    end

    subgraph BlockLayer["SAN / Multipath Block Subsystem"]
        MPath["Device Mapper Multipath (/dev/mapper/mpatha)"]
        HBA1["HBA Port 1 (Path A)"]
        HBA2["HBA Port 2 (Path B)"]
        SAN["SAN Fabric / Storage Controller"]
    end

    TS --> XFS_Data
    Logs --> XFS_Log
    XFS_Data --> LVM
    XFS_Log --> LVM
    LVM --> MPath
    MPath --> HBA1
    MPath --> HBA2
    HBA1 --> SAN
    HBA2 --> SAN
```

### Critical Architectural Nuances:
1. **Direct I/O (`NO FILE SYSTEM CACHING`):** When Db2 writes to a tablespace defined with `NO FILE SYSTEM CACHING`, it bypasses the operating system page cache entirely, issuing direct asynchronous DMA writes to the storage driver. This eliminates double buffering and kernel CPU overhead.
2. **Dedicated Log Paths:** Transaction logs (`/db2log`) perform pure sequential writes with immediate fsync flushing. Tablespace containers (`/db2data`) experience high-volume random reads and asynchronous batch writes. **Transaction logs must never share physical disks or LUNs with tablespace data.**
3. **Multipathing Redundancy (`dm-multipath`):** Enterprise SAN storage presents LUNs across redundant Fibre Channel HBAs or iSCSI interfaces. If HBA 1 fails, `multipathd` must seamlessly reroute I/O to HBA 2 without timing out Db2 write requests.

---

## 3. Choose an Approach

| Storage Layer | Recommended Practice | Antipattern | Operational Consequence of Antipattern |
|---|---|---|---|
| **Tablespace Caching** | `NO FILE SYSTEM CACHING` | `FILE SYSTEM CACHING` | RAM wasted by double buffering; kernel page flushes stall query execution |
| **Log Storage Placement** | Dedicated physical LUNs/NVMe | Colocated on `/db2data` | High random data I/O blocks sequential log flushes, driving up commit latency |
| **Filesystem Type** | XFS formatted with `sunit`/`swidth` | ext3 or unaligned XFS | Filesystem allocation lock contention during high-speed parallel table inserts |
| **Multipath Policy** | `round-robin 0` or `service-time 0` | Single-path raw devices | Cable or switch failure instantly crashes the Db2 database instance |

---

## 4. Understand the Lifecycle

```
[ Phase 1: LUN Discovery & Multipath Verification ]
   - Scan SCSI buses via /sys/class/scsi_host/.
   - Verify multipathd status and ensure redundant active paths exist.
         │
         ▼
[ Phase 2: LVM Physical & Logical Volume Creation ]
   - Create Physical Volumes (pvcreate) and Volume Groups (vgcreate).
   - Create striped Logical Volumes (lvcreate -i <stripes> -I 64k).
         │
         ▼
[ Phase 3: Filesystem Formatting & Mount Configuration ]
   - Format with XFS: mkfs.xfs -K /dev/vg_db2/lv_data.
   - Configure /etc/fstab with noatime,nodiratime,logbufs=8,logbsize=256k.
         │
         ▼
[ Phase 4: Runtime Monitoring & Capacity Protection ]
   - Monitor disk service latency using iostat -xz.
   - Alert when filesystem space exceeds 80% to prevent SQL0968C.
```

---

## 5. Do the Work

### Branch 1: Multipath Audit and I/O Latency Diagnosis
*Target:* Linux Operating System Shell  
*Identity:* `root` or storage administrator  
*Required Authority:* OS root privileges

#### Step 1: Precheck Storage Paths
```bash
# Check status of dm-multipath daemon
systemctl status multipathd

# List all active multipath devices and path priority groups
multipath -ll
```

#### Step 2: Scoped Execution — Measure Real-Time I/O Latency
```bash
# Sample extended I/O statistics every 2 seconds for 5 iterations
iostat -xz 2 5
```

#### Step 3: Expected Result
- `multipath -ll` displays devices with `features='0'` or `queue_if_no_path` and all paths reporting `active ready running`.
- `iostat -xz`:
  - `w_await` (write latency) on transaction log volumes is `< 5.00` ms.
  - `r_await` (read latency) on data volumes is `< 15.00` ms.
  - `%util` (disk utilization) is balanced across devices, not pegged at `100%`.

#### Step 4: Postcheck Verification — Filesystem Capacity & Inodes
```bash
# Verify disk space utilization
df -hT /db2data /db2log /db2arch

# Verify inode availability (exhausted inodes cause SQL0968C even with free space)
df -i /db2data /db2log /db2arch
```

#### Step 5: Rollback / Escalation Boundary
If a multipath device shows failing paths (`failed` or `faulty`):
```bash
# Force re-scan of SCSI devices
for host in /sys/class/scsi_host/host*/scan; do echo "- - -" > ${host}; done
# Re-trigger multipath discovery
multipath -r
```
**Escalation Boundary:** If paths remain `failed`/`faulty` or zero active paths remain (`queue_if_no_path` stalls I/O), stop database writes and escalate immediately to SAN/storage engineering. Never `kill -9` `db2sysc` during a storage hang or delete container files on disk.

---

## 6. Worked Example

### Realistic Scenario: Diagnosing Write Stalls on Transaction Log Volume
During a peak financial processing batch, commit operations begin timing out. We inspect storage metrics on `db2node01`.

```bash
[root@db2node01 ~]# df -hT /db2log
Filesystem                Type  Size  Used Avail Use% Mounted on
/dev/mapper/vg_db2-lv_log xfs    50G   18G   32G  36% /db2log

[root@db2node01 ~]# iostat -xz 1 3 | grep -E "Device|dm-2"
Device            r/s     w/s     rkB/s     wkB/s  r_await  w_await   aqu-sz  %util
dm-2             0.00 1850.00      0.00 118400.00     0.00    24.80    18.20  98.40
dm-2             0.00 1920.00      0.00 122880.00     0.00    26.10    19.40  99.10
dm-2             0.00 1810.00      0.00 115840.00     0.00    23.50    17.80  98.00
```

**Interpretation:**
- Space is healthy (36% used, 32 GB available).
- However, write service latency `w_await` is **24.8 ms** (5x above the 5 ms maximum operational threshold) and `%util` is pegged at **99%**.
- Queue size `aqu-sz` is ~18, indicating the underlying SAN LUN controller cache is saturated or failing over.
- Operational action: Alert SAN storage engineering to inspect physical write cache batteries and LUN tiering.

---

## 7. Diagnose Problems

### Issue 1: `SQL0968C File system is full` on Data Mount
- **Symptom:** Applications receive `SQL0968C The file system is full` during data inserts or `CREATE TABLE` statements.
- **Evidence Collection:**
  ```bash
  df -h /db2data
  df -i /db2data
  ```
- **Diagnostic Signature:** `Use%` displays `100%` in `df -h`, or `IUse%` displays `100%` in `df -i`.
- **Root Cause:** A batch transaction loaded unexpected volume, or a Classic offline REORG created a shadow table copy that exhausted available disk space.
- **Safe Correction:**
  1. Identify and remove stale core dumps or old temporary files in `/db2data/tmp`:
     ```bash
     find /db2data/ -name "core.*" -type f -mtime +7 -delete
     ```
  2. If running under LVM, extend the logical volume and grow the filesystem online:
     ```bash
     lvextend -L +100G /dev/vg_db2/lv_data
     xfs_growfs /db2data
     ```
- **Recheck:** Run `df -h /db2data` and verify free space is `> 20%`.
- **Unsafe Fix to Avoid:** Never delete active `.NDX`, `.DAT`, or container files directly from the filesystem! Doing so corrupts the database tablespace permanently.

### Issue 2: SAN Multipath Path Failure Causing I/O Hang
- **Symptom:** Db2 engine locks up completely. `db2diag.log` shows I/O write errors. Operating system reports `hung_task_timeout_secs`.
- **Evidence Collection:**
  ```bash
  multipath -ll | grep -E "mpath|prio|status"
  dmesg -T | grep -i -E "multipath|scsi|hba"
  ```
- **Diagnostic Signature:**
  `multipath -ll` shows `[failed][faulty]` on active paths, leaving zero healthy paths in the priority group.
- **Root Cause:** Fiber channel switch port failure or storage array controller reboot with misconfigured `no_path_retry` settings.
- **Safe Correction:**
  1. Verify physical switch and cable connectivity.
  2. Ensure `/etc/multipath.conf` has `no_path_retry queue` or `fail` according to storage vendor specifications:
     ```
     defaults {
         path_grouping_policy    multibus
         path_checker            tur
         features                "1 queue_if_no_path"
     }
     ```
  3. Reload multipath: `systemctl reload multipathd`.
- **Recheck:** Confirm `multipath -ll` displays all paths as `active ready running`.
- **Unsafe Fix to Avoid:** Do not issue `kill -9` to `db2sysc` during a storage hang. Killing the process while I/O requests are in-flight in kernel space forces the system into an unrecoverable D-state zombie thread, requiring a physical host reboot.

---

## 8. Practice

### Guided Lab: Inspect Storage Multipathing and Measure I/O Latency

#### Lab Objectives:
1. Audit block storage devices and multipath state.
2. Measure baseline read/write latency using `iostat`.
3. Check filesystem mount parameters for database paths.

#### Step-by-Step Procedure:
```bash
# 1. Audit block devices and filesystem types
lsblk -f

# 2. Check multipath configuration status
sudo multipath -ll

# 3. Sample 5 iterations of I/O latency metrics
iostat -xz 1 5

# 4. Check mount options for active database volumes
mount | grep -E "db2data|db2log"

# 5. Safe Failure Drill: Run a tiny synchronous write test and inspect capacity/VG headroom
dd if=/dev/zero of=/tmp/db2_io_drill.tmp bs=4k count=256 oflag=dsync 2>&1
sudo vgs

# 6. Cleanup / Reset: Remove temporary test file (storage/multipath inspection is read-only)
rm -f /tmp/db2_io_drill.tmp
```

**Expected Result:** Block devices are identified, `iostat` reports latency within production limits (`w_await < 5 ms` on log devices), filesystems report `noatime,nodiratime`, and the temporary drill file is removed.

**Explanation:** Synchronous `dsync` writes simulate transaction log flush behavior (`db2loggw`), exposing storage write-cache or path latency bottlenecks without touching active Db2 containers or modifying LVM state.

---

## 9. Check Understanding

1. **Why must Db2 transaction log files (`/db2log`) be isolated on separate physical disks from tablespace data containers (`/db2data`)?**  
   *Answer:* Transaction logging relies on strictly sequential, low-latency disk writes followed by synchronous flush calls (`fsync`) to guarantee ACID durability upon transaction commit. Tablespace data containers experience high-volume, concurrent random reads and writes. If both reside on the same physical disks, disk head contention and controller write queue starvation will cause log write latency (`w_await`) to spike, throttling commit throughput across the entire database.

2. **What occurs when a tablespace filesystem reaches 100% capacity during an offline table `REORG`?**  
   *Answer:* A Classic offline table `REORG` constructs a complete shadow copy of the table before swapping page pointers. If the filesystem exhausts available space during this process, the reorganization fails immediately with `SQL0968C`, the transaction is rolled back, the shadow copy is cleared, and the original fragmented table remains in place.

3. **In `iostat -xz` output, what does an `aqu-sz` (average queue size) of 20 combined with a `w_await` of 35 ms signify?**  
   *Answer:* This indicates severe storage subsystem saturation. Applications are queuing 20 simultaneous I/O requests faster than the storage controller or physical disks can service them, resulting in unacceptably high write latency (35 ms vs the desired <5 ms threshold).

---

## 10. Look It Up Later

### Storage & I/O Production Checklist:
- [ ] Separate physical LUNs for `/db2data`, `/db2log`, and `/db2arch`.
- [ ] Format XFS filesystems with `noatime,nodiratime`.
- [ ] Ensure `NO FILE SYSTEM CACHING` is enabled on data tablespaces.
- [ ] Verify SAN multipathing: `multipath -ll` shows all paths `active`.
- [ ] Validate I/O latency: `w_await < 5ms` for logs, `r_await < 15ms` for data.
- [ ] Configure automated storage alerting at 80% filesystem capacity.

### Related Lessons:
- [A-02: Linux Identity, Permissions, and Limits](A-02-linux-identity-permissions-limits.md)
- [C-04: Tablespaces, Storage Groups, and Space Reclamation](../03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md)
- [F-01: Circular and Archive Logging Architecture](../06-logging-backup-recovery/F-01-circular-archive-logging-chains-log-full.md)

### Authoritative References:
- [IBM Documentation: CREATE TABLESPACE statement](https://www.ibm.com/docs/en/db2/12.1?topic=statements-create-tablespace)
- [IBM Documentation: MON_GET_TABLESPACE table function](https://www.ibm.com/docs/en/db2/12.1?topic=functions-mon-get-tablespace)
- [Red Hat Enterprise Linux: Documentation Portal (DM Multipath)](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/)
