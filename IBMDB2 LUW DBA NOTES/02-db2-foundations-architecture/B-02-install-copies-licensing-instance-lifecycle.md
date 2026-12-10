# B-02: Installation Copies, Licensing, Instance Creation, Profiles, and Service Lifecycle

```
Lesson ID: B-02
Domain: 02-db2-foundations-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member instance db2inst1)
Platform/Topology Notes:
  - Linux x86-64: Multi-copy support (/opt/ibm/db2/V12.1); root vs non-root installs; PAM-based authentication; systemd vs db2fmcu fault monitor.
  - AIX: Multi-copy support in /usr/opt/db2_12_01; SRC (System Resource Controller) or inittab integration for fault monitoring.
  - Windows: Single active copy per major version; instances registered as Windows Services; db2admin command.
  - DPF / pureScale: Requires uniform binary install path across all cluster hosts; pureScale instances require db2icrt -instance_shared_dir.
Required Authority: OS root (for db2ls, db2icrt, db2iupdt, db2idrop, db2licm); db2inst1 for db2start, db2stop.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Manage Db2 12.1 software installations, apply enterprise license certificates, create and configure instances using `db2icrt`, source shell runtime environments (`db2profile`), and manage the engine lifecycle (`db2start` and `db2stop force`) cleanly without leaving orphaned IPC resources.

**When to use:** Deploying a new database server, updating fix pack copies, registering production license keys with `db2licm`, creating secondary instances, or recovering from hung instance stop operations.

**Safest first step:** Run non-destructive environment checks (`db2ls -c`, `db2licm -l`, and `ps -ef | grep db2sysc`) to determine installed software copies, active license compliance, and running instance processes.

---

## 2. Learn the Concept

### Db2 Installation Copies, Instances & Lifecycle

Db2 allows multiple independent binary installations (install copies) on the same operating system. An **Instance** is created from an install copy and represents an independent engine environment with its own configuration files, diagnostic logs, and databases.

```mermaid
stateDiagram-v2
    [*] --> Stopped: Instance Created (db2icrt)
    
    Stopped --> Starting: db2start issued
    Starting --> Active: System EDUs & Listeners Spawned (SQL1063N)
    
    Active --> Quiescing: db2stop (Graceful)
    Quiescing --> Stopped: All Applications Disconnected
    
    Active --> Forcing: db2stop force
    Forcing --> Stopped: Connections Severed, Crash Recovery Flagged
    
    Stopped --> Upgraded: db2iupdt (Fix Pack Applied)
    Upgraded --> Stopped
    
    Stopped --> [*]: db2idrop (Instance Destroyed)
```

### Critical Architectural Nuances:
1. **Multi-Copy Architecture (`db2ls`):** Enterprise servers can host Db2 11.5 and Db2 12.1 concurrently in different directories (e.g., `/opt/ibm/db2/V11.5` and `/opt/ibm/db2/V12.1`). The global registry `/usr/local/bin/db2ls` tracks all installed copies, fix pack levels, and installation paths.
2. **License Enforcement & Architect Rules (`db2licm`):** Db2 ships with an unlicensed 90-day trial certificate. Production deployments must register a valid license (`.lic`) via `db2licm -a` aligned with edition entitlements (**Community**, **Standard** VPC/memory caps, **Advanced** unlimited VPC/RAM/DPF/pureScale). For HADR architectures, verify whether the Standby is strictly idle (warm failover) or active (**Reads on Standby `DB2_HADR_ROS`**, which generally requires full VPC licensing!).
3. **The `sqllib` Directory & `db2profile`:** When `db2icrt` runs, it creates symbolic links and control files in the instance owner's home directory under `~/sqllib`. Sourcing `~/sqllib/db2profile` in `.bashrc` configures `$PATH`, `$DB2INSTANCE`, and `$LD_LIBRARY_PATH`. Without this step, all `db2` commands fail with `command not found`.

---

## 3. Choose an Approach

| Installation / Lifecycle Mode | Recommended Standard | Alternative | Why Choose the Standard |
|---|---|---|---|
| **Installation Type** | **Root Installation** | Non-root Installation (`db2rfe`) | Root installation allows multiple instances, raw devices, PAM security plugins, and standard port 50000 binding; non-root installs require `db2rfe` to enable root-only features |
| **Instance Lifecycle** | **Graceful `db2stop`** | `db2stop force` | Graceful stop allows in-flight transactions to commit/rollback cleanly, ensuring zero crash recovery on next start |
| **Instance Updates** | **Out-of-Place Patching** | In-place Patching | Out-of-place installs the new fix pack in a new path, allowing rapid rollback by pointing `db2iupdt` back to the old path |
| **Instance Auto-Start** | **systemd Service** | `db2fmcd` (Fault Monitor) | Integrates natively with Linux service management, cgroups, logging, and system dependencies |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Software Installation & License Application ]
   - Execute db2_install to install binaries into /opt/ibm/db2/V12.1.
   - Apply permanent license: db2licm -a db2std_o.lic.
         │
         ▼
[ Phase 2: Instance Creation (db2icrt) ]
   - Ensure db2inst1 and db2fenc1 users exist with matching groups.
   - Run: /opt/ibm/db2/V12.1/instance/db2icrt -u db2fenc1 db2inst1.
         │
         ▼
[ Phase 3: Environment Profile Configuration ]
   - Verify ~/.bashrc sources /home/db2inst1/sqllib/db2profile.
   - Export DB2INSTANCE=db2inst1.
         │
         ▼
[ Phase 4: Runtime Service Management ]
   - Start instance: db2start.
   - Normal shutdown: db2stop (or db2stop force during maintenance windows).
```

---

## 5. Do the Work

### Branch 1: Binary Verification, Licensing, and Instance Creation
*Target:* Linux Host Shell  
*Identity:* `root` (for install/licensing/instance creation) / `db2inst1` (for runtime)  
*Required Authority:* OS root + Db2 `SYSADM`

#### Step 1: Precheck Installed Copies and License
```bash
# Verify existing Db2 copies on host
/usr/local/bin/db2ls -c

# Check existing license status
/opt/ibm/db2/V12.1/adm/db2licm -l
```

#### Step 2: Scoped Execution — Apply License & Create Instance
```bash
# 1. Apply enterprise license file
/opt/ibm/db2/V12.1/adm/db2licm -a /root/licenses/db2adv_o.lic

# 2. Create the instance
/opt/ibm/db2/V12.1/instance/db2icrt -u db2fenc1 db2inst1
```

#### Step 3: Expected Result
- `db2licm -a` returns: `LIC1402I License added successfully.`
- `db2icrt` returns: `DBI1070I Program db2icrt completed successfully.`

#### Step 4: Postcheck Verification — Start Instance as `db2inst1`
```bash
# Switch to db2inst1, source profile, and start instance
su - db2inst1
. ~/sqllib/db2profile
db2start
```
*Expected Output:* `SQL1063N DB2START processing was successful.`

#### Step 5: Rollback / Drop Boundary
If the instance was created with wrong parameters or must be removed:
```bash
# As db2inst1:
db2stop force
# As root:
/opt/ibm/db2/V12.1/instance/db2idrop -f db2inst1
```

---

## 6. Worked Example

### Realistic Scenario: Applying License and Performing Safe Instance Restart
We inspect license compliance on `db2node01` and perform a controlled instance recycle.

```bash
[root@db2node01 ~]# /opt/ibm/db2/V12.1/adm/db2licm -l
Product name:                     "Db2 Advanced Edition"
License type:                     "License not registered"
Expiry date:                      "Permanent"
Product signature:                "0513"
Status:                           "Trial"

[root@db2node01 ~]# /opt/ibm/db2/V12.1/adm/db2licm -a /root/db2adv_o.lic
LIC1402I License added successfully.

[root@db2node01 ~]# /opt/ibm/db2/V12.1/adm/db2licm -l
Product name:                     "Db2 Advanced Edition"
License type:                     "CPU Option"
Expiry date:                      "Permanent"
Product signature:                "0513"
Status:                           "Licensed"

[db2inst1@db2node01 ~]$ db2stop
SQL1025N  The database manager was not stopped because databases are still active.

[db2inst1@db2node01 ~]$ db2stop force
02/10/2026 14:40:12     0   0   SQL1064N  DB2STOP processing was successful.
SQL1064N  DB2STOP processing was successful.

[db2inst1@db2node01 ~]$ db2start
02/10/2026 14:40:18     0   0   SQL1063N  DB2START processing was successful.
SQL1063N  DB2START processing was successful.
```

**Interpretation:**
- `db2licm -a` converted the trial install into a fully licensed production instance.
- Standard `db2stop` was blocked by connected sessions (`SQL1025N`).
- `db2stop force` severed all active connections and shut down the engine cleanly.
- `db2start` initialized system EDUs and restored operational status.

---

## 7. Diagnose Problems

### Issue 1: `SQL8000N A valid license key was not found` / License Expiry
- **Symptom:** Applications fail to connect or database features fail with:
  `SQL8000N A valid license key was not found for the requested function. SQLSTATE=42968`
- **Evidence Collection:**
  ```bash
  db2licm -l
  ```
- **Diagnostic Signature:** `Status: Expired` or `License type: "License not registered"`.
- **Root Cause:** The 90-day trial evaluation period expired, or a new fix pack installation reset the license pointer.
- **Safe Correction:**
  1. Obtain the official `.lic` license file from the IBM Passport Advantage portal.
  2. Register the license file as root:
     ```bash
     /opt/ibm/db2/V12.1/adm/db2licm -a /path/to/license.lic
     ```
  3. Validate compliance: `db2licm -l`.
- **Recheck:** Run `db2 connect to LABDB` and confirm error is resolved.
- **Unsafe Fix to Avoid:** Do not attempt to reset trial periods by altering host system clocks. Jumping system time breaks transaction log LSN sequencing.

### Issue 2: `db2: command not found` / Environment Not Initialized
- **Symptom:** Running `db2`, `db2level`, or `db2start` in a bash shell returns:
  `-bash: db2: command not found`
- **Evidence Collection:**
  ```bash
  echo $PATH
  echo $DB2INSTANCE
  ```
- **Diagnostic Signature:** `$DB2INSTANCE` is empty and `/home/db2inst1/sqllib/bin` is missing from `$PATH`.
- **Root Cause:** The user shell did not source `~/sqllib/db2profile`, common when scripts run via cron or non-login SSH sessions.
- **Safe Correction:**
  1. Add explicit sourcing to `~/.bashrc` or directly in the automation script:
     ```bash
     if [ -f /home/db2inst1/sqllib/db2profile ]; then
         . /home/db2inst1/sqllib/db2profile
     fi
     ```
  2. Source immediately in current shell: `. /home/db2inst1/sqllib/db2profile`.
- **Recheck:** Run `which db2` and verify it resolves to `/home/db2inst1/sqllib/bin/db2`.
- **Unsafe Fix to Avoid:** Do not manually copy the `db2` binary into `/usr/bin/` or `/usr/local/bin/`. Db2 relies on dynamic library paths (`sqllib/lib64`) resolved by `db2profile`.

---

## 8. Practice

### Guided Lab: Inspect Install Copies, License Compliance, and Lifecycle States

#### Lab Objectives:
1. Audit Db2 binary copies using `db2ls`.
2. Inspect license status using `db2licm`.
3. Practice controlled instance stop and start operations.

#### Step-by-Step Procedure:
```bash
# 1. Audit all installed copies on host
/usr/local/bin/db2ls -p -c

# 2. Check license compliance details
/opt/ibm/db2/V12.1/adm/db2licm -l

# 3. Source instance environment
. ~/sqllib/db2profile

# 4. Check instance status
db2 get instance

# 5. Safe Failure Drill: Activate LABDB and observe graceful db2stop refusal (SQL1025N)
db2 "ACTIVATE DATABASE LABDB"
db2stop || echo "Expected SQL1025N while LABDB is active"

# 6. Stop instance cleanly using force
db2stop force

# 7. Verify process table has no running db2sysc
pgrep db2sysc || echo "Instance is stopped"

# 8. Cleanup / Reset: Start instance and restore LABDB active state
db2start
db2 "ACTIVATE DATABASE LABDB"
```

**Expected Result:** `db2ls` lists the 12.1 install directory; graceful `db2stop` refuses with `SQL1025N` while `LABDB` is active; `db2stop force` terminates `db2sysc`; `db2start` and `ACTIVATE DATABASE` restore normal service.

**Explanation:** Graceful `db2stop` refuses to shut down while databases remain explicitly activated or connected (`SQL1025N`) to protect in-flight work; `db2stop force` severs connections and triggers crash recovery if needed on the next startup.

---

## 9. Check Understanding

1. **What is the operational consequence of running `db2stop force` instead of a graceful `db2stop`?**  
   *Answer:* A graceful `db2stop` waits for all active transactions to complete, writes dirty bufferpool pages to disk, and closes files cleanly. `db2stop force` immediately aborts and rolls back active connections, killing worker threads. The database is left in a crash state; upon the next `db2start` or connection, Db2 must execute **Crash Recovery** (replaying the log from the last checkpoint) before accepting new transactions.

2. **Why is out-of-place fix pack patching preferred over in-place updating in production environments?**  
   *Answer:* Out-of-place patching installs the new fix pack into a separate directory (e.g., `/opt/ibm/db2/V12.1_FP1`) while keeping the existing production copy untouched. The instance is updated using `db2iupdt`. If an unforeseen defect or regression occurs after the update, the DBA can instantly roll back to the previous fix pack simply by running `db2iupdt` pointing back to the original binary path, avoiding a lengthy software reinstallation.

3. **Where does `db2profile` set library search paths on Linux x86-64, and why is manual symlinking dangerous?**  
   *Answer:* `db2profile` exports `$LD_LIBRARY_PATH` pointing to `~/sqllib/lib64` and `~/sqllib/lib32`. Manually symlinking binaries into system paths (like `/usr/lib64`) bypasses version-specific library resolution, potentially linking the database engine against incompatible OS C-runtime libraries or breaking multi-instance environments running on different fix packs.

---

## 10. Look It Up Later

### Lifecycle & Licensing Quick Checklist:
- [ ] Check install copies: `/usr/local/bin/db2ls -c`.
- [ ] Check license status: `db2licm -l`.
- [ ] Apply enterprise license: `db2licm -a <file.lic>`.
- [ ] Create instance: `/opt/ibm/db2/V12.1/instance/db2icrt -u <fenced> <instance>`.
- [ ] Source profile: `. ~db2inst1/sqllib/db2profile`.
- [ ] Safe instance restart: `db2stop force && db2start`.
- [ ] Check version details: `db2level`.

### Related Lessons:
- [A-02: Linux Identity, Permissions, and Limits](../01-host-linux-readiness/A-02-linux-identity-permissions-limits.md)
- [B-01: Instances, Databases, Members, and Request Path](B-01-instances-databases-members-request-path.md)
- [I-02: Fix Packs, Software Maintenance, and Install Copies](../09-change-upgrades-migration-architecture/I-02-fix-packs-install-copies-topology-sequencing.md)

### Authoritative References:
- [IBM Documentation: db2icrt — Create instance command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2icrt-create-instance)
- [IBM Documentation: Creating an instance using db2icrt](https://www.ibm.com/docs/en/db2/12.1?topic=instances-creating-an-instance-using-db2icrt)
- [IBM Documentation: db2start — Start Db2 command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2start-start-command)
- [IBM Documentation: Installation prerequisites for Db2 database servers (Linux and UNIX)](https://www.ibm.com/docs/en/db2/12.1?topic=installation-prerequisites-database-server-linux-unix)
