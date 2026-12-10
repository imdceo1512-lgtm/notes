# A-02: Linux Identity, Filesystems, Permissions, Limits, and Services

```
Lesson ID: A-02
Domain: 01-host-linux-readiness
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (RHEL 9 / SLES 15)
Platform/Topology Notes:
  - Linux x86-64: PAM authentication, /etc/security/limits.d/ vs systemd service unit overrides (LimitNOFILE, LimitNPROC).
  - AIX: User identity via mkuser/chuser/lsuser; limits in /etc/security/limits (fsize = -1, data = -1, stack = -1).
  - Windows: Local or Domain Windows Service Account; membership in local DB2ADMNS / DB2USERS groups.
  - DPF / pureScale: Requires identical UIDs and GIDs across all participating cluster hosts, plus passwordless SSH for instance owner.
Required Authority: OS root (user creation, PAM, mount options, systemd units); db2inst1 for instance validation.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Provision and enforce standard operating system identities, filesystem mount options, systemd limits, and background services required to run an enterprise IBM Db2 12.1 engine without encountering `SQL1042C` or `SQL1224N` resource exhaustion errors.

**When to use:** Server provisioning prior to running `db2icrt`, troubleshooting instance startup failures under systemd, fixing "too many open files" errors, or hardening filesystem permissions for database storage paths.

**Safest first step:** Inspect the current user limits and active process limits using `id db2inst1`, `ulimit -a`, and `/proc/$(pgrep -o db2sysc)/limits`.

---

## 2. Learn the Concept

### Operating System Identity & Privilege Model

Db2 separates administrative engine duties from external code execution through dedicated OS users and groups:

```mermaid
flowchart TD
    subgraph OSGroups["Linux Security Groups"]
        G_SYSADM["db2iadm1 (Instance Admin / SYSADM)"]
        G_SYSCTRL["db2fadm1 (Fenced Code Admin)"]
        G_USERS["db2users (Standard Database Users)"]
    end

    subgraph OSUsers["Operating System Users"]
        U_INST["db2inst1 (Instance Owner)"]
        U_FENC["db2fenc1 (Fenced User)"]
    end

    subgraph Processes["Db2 Engine Processes"]
        P_SYSC["db2sysc (Engine Process) - Runs as db2inst1"]
        P_FMP["db2fmp (Fenced Mode Process) - Runs as db2fenc1"]
    end

    U_INST -->|Primary Group| G_SYSADM
    U_FENC -->|Primary Group| G_SYSCTRL
    P_SYSC -->|Execution Identity| U_INST
    P_FMP -->|Isolated Execution| U_FENC
```

### Critical Architectural Nuances:
1. **The Fenced Sandbox (`db2fmp`):** Untrusted or user-written C/Java stored procedures run under the unprivileged `db2fenc1` identity in a separate address space (`db2fmp`). If a user procedure encounters a segmentation fault, only `db2fmp` crashes—the database engine `db2sysc` remains completely unaffected.
2. **Systemd vs. `limits.conf`:** On modern Linux distributions (RHEL 8/9, SLES 15, Ubuntu 22.04+), processes started via `systemd` **completely ignore `/etc/security/limits.conf`**. Limits must be explicitly defined inside `/etc/systemd/system/db2.service.d/override.conf` using `LimitNOFILE`, `LimitNPROC`, and `LimitMEMLOCK`.
3. **Filesystem Mount Options:** Db2 performs its own file caching and page buffer management. Running database filesystems with `noatime,nodiratime` eliminates unnecessary disk write operations every time a page is read.

---

## 3. Choose an Approach

| Component | Standard / Recommended | Alternate / Legacy | When to Use Alternate | Avoid When |
|---|---|---|---|---|
| **Filesystem Type** | **XFS** (Linux standard) | **ext4** | Small filesystems (<2 TB) where ext4 resizing tools are preferred | ext3 (lacks extent allocation) |
| **Mount Options** | `noatime,nodiratime` | Default `relatime` | Never on DB volumes; default is only acceptable for OS root (`/`) | Latency-sensitive database storage |
| **Limit Enforcement** | **systemd overrides** | `/etc/security/limits.d/` | Interactive shell login sessions via SSH | Running Db2 under systemd supervision |
| **Instance Management** | `systemd` service unit | `db2fmcd` (Db2 Fault Monitor) | Traditional bare-metal environments lacking systemd integration | Modern enterprise cloud/Linux platforms |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Group & User Provisioning ]
   - Create db2iadm1, db2fadm1 groups.
   - Create db2inst1, db2fenc1 users with matching UIDs/GIDs across nodes.
         │
         ▼
[ Phase 2: Filesystem Mount & Perms ]
   - Mount /db2data, /db2log, /db2arch with noatime,nodiratime.
   - Set ownership: chown -R db2inst1:db2iadm1 /db2data /db2log.
         │
         ▼
[ Phase 3: Resource Limit Configuration ]
   - Deploy /etc/security/limits.d/99-db2.conf for interactive sessions.
   - Deploy systemd drop-in override for service daemon limits.
         │
         ▼
[ Phase 4: Runtime Verification & Service Enablement ]
   - Start instance and inspect /proc/<pid>/limits.
   - Verify LimitNOFILE >= 65536 and LimitDATA == unlimited.
```

---

## 5. Do the Work

### Branch 1: Complete Linux Identity and Systemd Limits Configuration
*Target:* Operating System Shell  
*Identity:* `root`  
*Required Authority:* OS root privileges

#### Step 1: Precheck Environment
```bash
# Verify if Db2 users or groups already exist
id db2inst1 2>/dev/null || echo "db2inst1 does not exist"
id db2fenc1 2>/dev/null || echo "db2fenc1 does not exist"
```

#### Step 2: Scoped Execution
```bash
# 1. Create standard Db2 administrative groups
groupadd -g 1001 db2iadm1
groupadd -g 1002 db2fadm1

# 2. Create instance and fenced users
useradd -u 1001 -g db2iadm1 -m -d /home/db2inst1 -s /bin/bash db2inst1
useradd -u 1002 -g db2fadm1 -m -d /home/db2fenc1 -s /bin/bash db2fenc1

# 3. Configure interactive shell limits in /etc/security/limits.d/99-db2.conf
cat << 'EOF' > /etc/security/limits.d/99-db2.conf
db2inst1         soft    nofile          65536
db2inst1         hard    nofile          65536
db2inst1         soft    nproc           unlimited
db2inst1         hard    nproc           unlimited
db2inst1         soft    data            unlimited
db2inst1         hard    data            unlimited
db2inst1         soft    fsize           unlimited
db2inst1         hard    fsize           unlimited
EOF

# 4. Configure systemd service limits (for systemd-managed Db2 instances)
mkdir -p /etc/systemd/system/db2.service.d/
cat << 'EOF' > /etc/systemd/system/db2.service.d/override.conf
[Service]
LimitNOFILE=65536
LimitNPROC=infinity
LimitDATA=infinity
LimitFSIZE=infinity
LimitMEMLOCK=infinity
EOF
systemctl daemon-reload

# 5. Configure Linux kernel IPC parameters (shmmax, shmall, sem, msgmni) for Db2 shared memory
cat << 'EOF' > /etc/sysctl.d/99-db2-ipc.conf
kernel.shmmni = 4096
kernel.shmmax = 68719476736
kernel.shmall = 16777216
kernel.sem = 250 256000 32 4096
kernel.msgmni = 16384
kernel.msgmax = 65536
kernel.msgmnb = 65536
EOF
sysctl -p /etc/sysctl.d/99-db2-ipc.conf
# Verify active IPC limits: ipcs -l
```

#### Step 3: Expected Result
- Users and groups created with distinct numeric IDs (`1001`, `1002`).
- Both PAM shell limits and systemd drop-in unit files active.

#### Step 4: Postcheck Verification
```bash
# Switch to db2inst1 and verify interactive shell limits
su - db2inst1 -c "ulimit -a"
```
*Expected Output:*
```
open files                      (-n) 65536
max user processes              (-u) unlimited
data seg size           (kbytes, -d) unlimited
file size               (blocks, -f) unlimited
```

#### Step 5: Rollback / Escalation Boundary
If user creation was misconfigured with wrong IDs:
```bash
userdel -r db2inst1
userdel -r db2fenc1
groupdel db2iadm1
groupdel db2fadm1
rm -f /etc/security/limits.d/99-db2.conf
rm -rf /etc/systemd/system/db2.service.d/
systemctl daemon-reload
```

---

## 6. Worked Example

### Realistic Scenario: Validating Active `db2sysc` Limits on Production RHEL 9
We verify that the running Db2 instance has correctly inherited the 65,536 file descriptor limit rather than the default Linux limit of 1024.

```bash
[root@db2node01 ~]# pgrep -o db2sysc
14829

[root@db2node01 ~]# cat /proc/14829/limits | grep -E "Max open files|Max processes"
Max processes             unlimited            unlimited            processes 
Max open files            65536                65536                files     
```

**Interpretation:**
- PID `14829` (`db2sysc`) possesses a hard and soft limit of 65,536 open files.
- Process limit is `unlimited`. The engine will not throw `SQL1042C` during high-concurrency database connection spikes.

---

## 7. Diagnose Problems

### Issue 1: `SQL1042C` / `SQL1224N` Due to Low Systemd File Descriptor Limits
- **Symptom:** Db2 starts successfully when launched manually via `su - db2inst1 -c "db2start"`, but crashes or throws `SQL1042C An unexpected system error occurred` when started as a systemd service under heavy client connection load.
- **Evidence Collection:**
  ```bash
  # Check limits of the systemd-spawned db2sysc process
  cat /proc/$(pgrep -o db2sysc)/limits | grep "Max open files"
  ```
- **Diagnostic Signature:**
  `Max open files` displays `1024` instead of `65536`.
- **Root Cause:** The DBA added limits to `/etc/security/limits.conf`, but the instance is supervised by `systemd`, which bypasses PAM and enforces its own default of 1024 file descriptors.
- **Safe Correction:**
  1. Add `LimitNOFILE=65536` to the systemd service file or drop-in directory `/etc/systemd/system/db2.service.d/override.conf`.
  2. Execute `systemctl daemon-reload`.
  3. Gracefully stop and restart the Db2 service: `systemctl restart db2`.
- **Recheck:** Re-inspect `/proc/$(pgrep -o db2sysc)/limits` to verify `65536`.
- **Unsafe Fix to Avoid:** Never set `ulimit -n 65536` inside `~db2inst1/sqllib/db2profile`. Modifying `db2profile` directly can be overwritten during fix pack updates (`db2iupdt`).

### Issue 2: Storage Mount Fails Due to Stale Relatime I/O Write Contention
- **Symptom:** Elevated disk I/O latency on `/db2data` during read-heavy reporting queries.
- **Evidence Collection:**
  ```bash
  mount | grep db2data
  ```
- **Diagnostic Signature:** Mount options show `relatime` instead of `noatime,nodiratime`.
- **Root Cause:** Standard mount options write access timestamps back to disk inodes every time a data file is read, turning pure read workloads into mixed read/write operations.
- **Safe Correction:**
  1. Edit `/etc/fstab` to include `noatime,nodiratime`.
  2. Remount filesystem dynamically: `mount -o remount,noatime,nodiratime /db2data`.
- **Recheck:** Run `mount | grep db2data` and confirm `noatime,nodiratime`.
- **Unsafe Fix to Avoid:** Do not attempt unmounting active database storage while the Db2 instance is running; always use `mount -o remount` or stop the database first.

---

## 8. Practice

### Guided Lab: Configure and Validate User Limits for Db2

#### Lab Objectives:
1. Validate user groups and permissions for `db2inst1` and `db2fenc1`.
2. Apply PAM security limits in `/etc/security/limits.d/`.
3. Test limit application and verify behavior under interactive vs non-interactive shells.

#### Step-by-Step Procedure:
```bash
# 1. Audit current limits for db2inst1
su - db2inst1 -c "ulimit -n"

# 2. Safe Failure Drill: Temporarily inject low file descriptor limit (1024)
sudo bash -c 'echo "db2inst1 soft nofile 1024" > /etc/security/limits.d/99-test.conf'
sudo bash -c 'echo "db2inst1 hard nofile 1024" >> /etc/security/limits.d/99-test.conf'

# 3. Open a new session and verify degraded limit
su - db2inst1 -c "ulimit -n"
# Output will display 1024

# 4. Cleanup / Reset: Remove test override and enforce production standard
sudo rm -f /etc/security/limits.d/99-test.conf
su - db2inst1 -c "ulimit -n"
```

**Expected Result:** The temporary limit drops file descriptors to `1024`; removing `/etc/security/limits.d/99-test.conf` restores the production threshold of `65536`.

**Explanation:** Interactive login shells (`su - db2inst1`) read `/etc/security/limits.d/` via `pam_limits.so`, so a stray low limit immediately degrades `ulimit -n` and risks `SQL1042C`. By contrast, `systemd`-managed services bypass PAM and require `LimitNOFILE=65536` in unit overrides.

---

## 9. Check Understanding

1. **Why does IBM Db2 LUW require a separate fenced user (`db2fenc1`) in addition to the instance owner (`db2inst1`)?**  
   *Answer:* The fenced user executes user-defined functions (UDFs) and external stored procedures in a separate process space (`db2fmp`). This process sandboxing ensures that malfunctioning, poorly written, or malicious third-party code cannot corrupt the main database engine memory (`db2sysc`) or compromise database storage files.

2. **Why does modifying `/etc/security/limits.conf` fail to resolve file descriptor exhaustion when Db2 is launched by systemd?**  
   *Answer:* `/etc/security/limits.conf` is parsed exclusively by the `pam_limits.so` module during interactive user login sessions (such as SSH). The `systemd` daemon initializes before PAM and starts system services directly with its own default resource limits unless explicitly overridden via `LimitNOFILE` in the unit configuration.

3. **What is the operational consequence of mounting a high-volume Db2 tablespace filesystem with default `relatime` instead of `noatime`?**  
   *Answer:* With `relatime`, the Linux kernel generates physical disk write operations to update inode access timestamps even for read-only database page lookups. This introduces unnecessary metadata write I/O and locks the filesystem journal, severely degrading read performance.

---

## 10. Look It Up Later

### Identity & OS Limits Quick Checklist:
- [ ] Primary instance owner (`db2inst1`) belongs to group `db2iadm1`.
- [ ] Fenced user (`db2fenc1`) belongs to group `db2fadm1`.
- [ ] `nofile` hard and soft limits set to `65536`.
- [ ] `data`, `nproc`, and `fsize` set to `unlimited`.
- [ ] Systemd override configured with `LimitNOFILE=65536`.
- [ ] Database filesystems mounted with `noatime,nodiratime`.

### Related Lessons:
- [A-01: Host Virtualization and Failure Domains](A-01-host-virtualization-failure-domains.md)
- [A-04: Storage, Filesystems, and I/O Diagnosis](A-04-storage-filesystems-multipath-io.md)
- [B-02: Installation Copies, Licensing, and Instance Lifecycle](../02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md)

### Authoritative References:
- [IBM Documentation: Installation prerequisites for Db2 database servers (Linux and UNIX)](https://www.ibm.com/docs/en/db2/12.1?topic=installation-prerequisites-database-server-linux-unix)
- [systemd.exec — Execution environment configuration (LimitNOFILE)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
