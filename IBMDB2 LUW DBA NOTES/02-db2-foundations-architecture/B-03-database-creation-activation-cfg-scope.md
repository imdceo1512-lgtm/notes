# B-03: Database Creation, Activation, Connections, and Configuration Scope

```
Lesson ID: B-03
Domain: 02-db2-foundations-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member instance db2inst1)
Platform/Topology Notes:
  - Linux x86-64: Standard UTF-8 codeset; Automatic Storage managed paths on local/SAN mount points.
  - AIX: Codeset selection; big-endian catalog formatting; JFS2 storage groups.
  - Windows: Automatic storage drive letters (C:\, D:\); Windows collation sequences.
  - DPF / pureScale: In DPF, CREATE DATABASE automatically provisions catalog partition 0 and data partitions defined in db2nodes.cfg; pureScale creates shared database memory across cluster members.
Required Authority: SYSADM or SYSCTRL (for CREATE/DROP DATABASE, DBM CFG); DBADM or SECADM (for DB CFG).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Create enterprise-grade Db2 12.1 databases using Automatic Storage and UTF-8 encoding, control database memory lifecycle via explicit activation (`ACTIVATE DATABASE`), and navigate the multi-tier configuration hierarchy (`db2set`, `DBM CFG`, `DB CFG`) while distinguishing immediate from deferred parameter changes using `SHOW DETAIL`.

**When to use:** Provisioning new production or lab databases, pre-allocating bufferpool memory to avoid first-connection latency spikes, modifying runtime engine parameters without incurring unnecessary restarts, or decommissioning retired databases.

**Safest first step:** Inspect the current database manager and database configuration scopes using `db2 get dbm cfg show detail` and `db2 get db cfg for <dbname> show detail` to identify whether parameters support online dynamic modification.

---

## 2. Learn the Concept

### Configuration Hierarchy & Activation Lifecycle

Db2 organizes settings into a three-tier configuration scope: Registry Variables (`db2set`), Database Manager Configuration (`DBM CFG`), and Database Configuration (`DB CFG`).

```mermaid
flowchart TD
    subgraph Registry["Db2 Profile Registry (db2set)"]
        R_COMM["DB2COMM=TCPIP"]
        R_PAR["DB2_WORKLOAD=ANALYTICS"]
    end

    subgraph DBM["Database Manager Configuration (DBM CFG)"]
        D_MEM["INSTANCE_MEMORY"]
        D_PORT["SVCENAME=50000"]
        D_AUTH["AUTHENTICATION=SERVER_ENCRYPT"]
    end

    subgraph DB1["Database: LABDB (DB CFG)"]
        DB_LOG["LOGARCHMETH1"]
        DB_STMM["SELF_TUNING_MEM"]
        DB_LOCK["LOCKTIMEOUT"]
    end

    subgraph DB2["Database: PRODDB (DB CFG)"]
        DB2_LOG["LOGARCHMETH1"]
        DB2_STMM["SELF_TUNING_MEM"]
    end

    Registry --> DBM
    DBM --> DB1
    DBM --> DB2
```

### Critical Architectural Nuances:
1. **Implicit vs. Explicit Database Activation:**
   - **Implicit Activation:** When an application issues `CONNECT TO LABDB`, Db2 initializes database shared memory, allocates bufferpools, and loads catalogs. When the last client disconnects, Db2 unceremoniously deallocates all memory and writes dirty pages to disk. This causes severe connection latency spikes for subsequent transactions.
   - **Explicit Activation (`ACTIVATE DATABASE`):** Pre-allocates and locks database memory in RAM. The memory remains permanently allocated even when zero applications are connected, providing instantaneous sub-millisecond connection times.
2. **Immediate vs. Deferred Parameters (`SHOW DETAIL`):**
   - **Immediate (`AUTOMATIC` / Dynamic):** Takes effect the moment the command is issued (e.g., `LOCKTIMEOUT`).
   - **Deferred:** Requires either an instance restart (`db2stop` / `db2start` for `DBM CFG`) or database reactivation (`DEACTIVATE` / `ACTIVATE` for `DB CFG`). `SHOW DETAIL` displays `Current Value` vs. `Delayed Value`.
3. **Automatic Storage:** In Db2 12.1, databases default to Automatic Storage. Db2 automatically provisions, extends, and balances tablespace container files across storage paths defined in the default storage group (`IBMSTOGROUP`).

---

## 3. Choose an Approach

| Feature / Scope | Recommended Standard | Fallback / Alternative | Operational Rationale |
|---|---|---|---|
| **Database Activation** | **Explicit Activation** (`ACTIVATE DB`) | Implicit (Connect-driven) | Eliminates memory thrashing and connection delays between batch jobs |
| **Storage Management** | **Automatic Storage** (`AUTOMATIC STORAGE YES`) | Manual DMS Containers | Db2 manages tablespace growth and path rebalancing automatically |
| **Default Encoding** | **UTF-8** (`CODESET UTF-8`) | Single-byte ASCII/Latin | Supports universal multilingual character sets and international compliance |
| **Parameter Tuning** | `UPDATE DB CFG ... IMMEDIATE` | Deferred (`DEFERRED`) | Avoids unnecessary application downtime or maintenance window restarts |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Database Creation ]
   - Validate storage paths (/db2data/LABDB).
   - Execute CREATE DATABASE with UTF-8 and Automatic Storage.
         │
         ▼
[ Phase 2: Explicit Database Activation ]
   - Execute ACTIVATE DATABASE LABDB.
   - Verify presence in db2 list active databases.
         │
         ▼
[ Phase 3: Configuration Audit & Modification ]
   - Inspect parameter: db2 get db cfg for LABDB show detail.
   - Update parameter with IMMEDIATE flag where supported.
   - If Delayed Value != Current Value, schedule reactivation.
         │
         ▼
[ Phase 4: Safe Decommissioning / Deactivation ]
   - Terminate connections: db2 force applications all.
   - Execute DEACTIVATE DATABASE LABDB.
   - Drop database if retiring: db2 drop database LABDB.
```

---

## 5. Do the Work

### Branch 1: Create Database, Activate Memory, and Tune Dynamic Parameter
*Target:* Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `SYSCTRL` (Creation); `DBADM` (Tuning)

#### Step 1: Precheck Active Instance and Free Storage
```bash
# Verify instance is running
db2 get instance

# Check available filesystem space (minimum 5 GB required for catalog allocation)
df -h /db2data
```

#### Step 2: Scoped Execution — Create Database & Explicitly Activate
```bash
# 1. Create database with Automatic Storage on /db2data
db2 "CREATE DATABASE LABDB \
     AUTOMATIC STORAGE YES \
     ON '/db2data' \
     DBPATH ON '/db2data' \
     USING CODESET UTF-8 TERRITORY US \
     COLLATE USING SYSTEM \
     PAGESIZE 32768"

# 2. Explicitly activate database memory
db2 "ACTIVATE DATABASE LABDB"

# 3. Update dynamic configuration parameter (Immediate)
db2 "UPDATE DATABASE CONFIGURATION FOR LABDB USING LOCKTIMEOUT 30 IMMEDIATE"
```

#### Step 3: Expected Result
- `CREATE DATABASE` returns: `DB20000I The CREATE DATABASE command completed successfully.`
- `ACTIVATE DATABASE` returns: `DB20000I The ACTIVATE DATABASE command completed successfully.`
- `UPDATE DATABASE CONFIGURATION` returns: `DB20000I The UPDATE DATABASE CONFIGURATION command completed successfully.`

#### Step 4: Postcheck Verification — Inspect Configuration Details
```bash
# Verify database is active in memory
db2 list active databases

# Verify dynamic configuration value matches current value
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -i locktimeout
```
*Expected Output:*
```
 Lock timeout (sec)                    (LOCKTIMEOUT) = 30           30
```
*(Both `Current Value` and `Delayed Value` display `30`).*

#### Step 5: Rollback / Deactivation Boundary
If the database was misconfigured and must be dropped:
```bash
# Force any existing sessions, deactivate, and drop
db2 "FORCE APPLICATIONS ALL"
db2 "DEACTIVATE DATABASE LABDB"
db2 "DROP DATABASE LABDB"
```

---

## 6. Worked Example

### Realistic Scenario: Resolving Deferred Parameter Mismatch with `SHOW DETAIL`
A DBA attempts to increase the transaction log file size (`LOGFILSIZ`) from 4096 (16 MB) to 16384 (64 MB) on `LABDB`. Because `LOGFILSIZ` is an allocate-on-open parameter, it cannot be updated dynamically while transaction logs are in use.

```bash
[db2inst1@db2node01 ~]$ db2 "UPDATE DB CFG FOR LABDB USING LOGFILSIZ 16384"
DB20000I  The UPDATE DATABASE CONFIGURATION command completed successfully.

[db2inst1@db2node01 ~]$ db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -i LOGFILSIZ
 Log file size (4KB)                 (LOGFILSIZ) = 4096                 16384

[db2inst1@db2node01 ~]$ db2 list applications for db LABDB
# Shows connected users...

[db2inst1@db2node01 ~]$ db2 "DEACTIVATE DATABASE LABDB"
SQL1025N  The database manager was not stopped because databases are still active.

[db2inst1@db2node01 ~]$ db2 "FORCE APPLICATIONS (ALL)"
DB20000I  The FORCE APPLICATION command completed successfully.

[db2inst1@db2node01 ~]$ db2 "DEACTIVATE DATABASE LABDB"
DB20000I  The DEACTIVATE DATABASE command completed successfully.

[db2inst1@db2node01 ~]$ db2 "ACTIVATE DATABASE LABDB"
DB20000I  The ACTIVATE DATABASE command completed successfully.

[db2inst1@db2node01 ~]$ db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -i LOGFILSIZ
 Log file size (4KB)                 (LOGFILSIZ) = 16384                16384
```

**Interpretation:**
- `UPDATE DB CFG` updated the database configuration on disk, but `SHOW DETAIL` revealed `Current Value = 4096` and `Delayed Value = 16384`.
- Attempting `DEACTIVATE` failed due to active connections (`SQL1025N`).
- Forcing connections, deactivating, and reactivating the database forced Db2 to reread the configuration file, bringing `Current Value` into alignment with `16384`.

---

## 7. Diagnose Problems

### Issue 1: `SQL1025N Active databases exist / cannot deactivate or drop`
- **Symptom:** Executing `DEACTIVATE DATABASE LABDB` or `DROP DATABASE LABDB` fails with:
  `SQL1025N The database manager was not stopped because databases are still active. SQLSTATE=55025`
- **Evidence Collection:**
  ```bash
  db2 list applications for db LABDB
  ```
- **Diagnostic Signature:** `db2 list applications` displays active connection handles.
- **Root Cause:** Application connection pools or background monitoring scripts are maintaining active connections to the database.
- **Safe Correction:**
  1. Quiesce database to prevent new incoming connections:
     ```bash
     db2 "QUIESCE DATABASE IMMEDIATE FORCE CONNECTIONS"
     ```
  2. Terminate all remaining connections:
     ```bash
     db2 "FORCE APPLICATIONS ALL"
     ```
  3. Deactivate database:
     ```bash
     db2 "DEACTIVATE DATABASE LABDB"
     ```
- **Recheck:** Run `db2 list active databases`. `LABDB` should no longer appear.
- **Unsafe Fix to Avoid:** Do not run `db2stop force` if other independent databases are active in the same instance; use database-level `FORCE` instead.

### Issue 2: Parameter Appears Updated but Engine Behaves on Old Value
- **Symptom:** The DBA updated a memory heap parameter (e.g., `SORTHEAP`), but memory allocation errors persist.
- **Evidence Collection:**
  ```bash
  db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -i sortheap
  ```
- **Diagnostic Signature:** Left column (`Current Value`) displays the old size; right column (`Delayed Value`) displays the new size.
- **Root Cause:** The parameter requires database reactivation or is governed by `STMM` (`AUTOMATIC`), overriding static values.
- **Safe Correction:**
  1. If static: Schedule database reactivation (`DEACTIVATE` followed by `ACTIVATE`).
  2. If dynamic: Issue command with explicit `IMMEDIATE` keyword where supported:
     ```bash
     db2 "UPDATE DB CFG FOR LABDB USING SORTHEAP 2048 IMMEDIATE"
     ```
- **Recheck:** Verify that `Current Value` matches `Delayed Value` in `SHOW DETAIL`.
- **Unsafe Fix to Avoid:** Never edit the binary `SQLDBCON` configuration file directly using text editors.

---

## 8. Practice

### Guided Lab: Create Database, Activate Memory, and Test Dynamic Configuration

#### Lab Objectives:
1. Create a UTF-8 automatic storage database named `LABDB`.
2. Inspect the behavior of implicit vs explicit activation.
3. Compare immediate vs deferred configuration parameters with `SHOW DETAIL`.

#### Step-by-Step Procedure:
```bash
# 1. Source instance profile
. ~/sqllib/db2profile

# 2. Create the database
db2 "CREATE DATABASE LABDB USING CODESET UTF-8 TERRITORY US PAGESIZE 32768"

# 3. Explicitly activate database
db2 "ACTIVATE DATABASE LABDB"
db2 list active databases

# 4. Update immediate parameter
db2 "UPDATE DB CFG FOR LABDB USING LOCKTIMEOUT 45 IMMEDIATE"
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -i locktimeout

# 5. Safe Failure Drill: Update deferred parameter and observe Current vs Delayed mismatch
db2 "UPDATE DB CFG FOR LABDB USING LOGFILSIZ 8192"
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -i logfilsiz

# 6. Reactivate database to synchronize values
db2 "DEACTIVATE DATABASE LABDB"
db2 "ACTIVATE DATABASE LABDB"
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -i logfilsiz

# 7. Cleanup / Reset: Restore baseline LOCKTIMEOUT/LOGFILSIZ (or drop LABDB only if disposable)
db2 "UPDATE DB CFG FOR LABDB USING LOCKTIMEOUT -1 IMMEDIATE"
db2 "TERMINATE"
```

**Expected Result:** `LOCKTIMEOUT` updates immediately; `LOGFILSIZ` shows differing `Current Value` and `Delayed Value` until database deactivation/reactivation aligns them.

**Explanation:** Immediate parameters take effect in shared memory right away, whereas allocate-on-open parameters like `LOGFILSIZ` are persisted to `SQLDBCON` as `Delayed Value` and require `DEACTIVATE`/`ACTIVATE` before the engine applies them.

---

## 9. Check Understanding

1. **Why should all enterprise production databases be explicitly activated using `ACTIVATE DATABASE`?**  
   *Answer:* Without explicit activation, database memory (bufferpools, package cache, lock lists) is allocated on the first connection and deallocated when the last application disconnects. For workloads with intermittent batch jobs or microservice connection pooling cycles, this causes constant memory thrashing, disk flushing, and severe connection latency spikes. Explicit activation keeps database memory permanently resident in RAM.

2. **In `GET DB CFG FOR <db> SHOW DETAIL`, what is the exact operational meaning of the two output columns?**  
   *Answer:* The left column represents the **Current Value** (the parameter value currently active and enforced in running database memory). The right column represents the **Delayed Value** (the value written to the configuration file on disk). If the values differ, the parameter is deferred and will only become effective after database reactivation.

3. **What is the scope difference between `db2set`, `DBM CFG`, and `DB CFG`?**  
   *Answer:* `db2set` configures global or instance-level profile registry variables (e.g., communication protocols, operating system optimizations). `DBM CFG` configures the Database Manager instance (memory, listeners, authentication) affecting all databases in that instance. `DB CFG` configures specific database-level attributes (logging paths, bufferpool defaults, lock timeouts) isolated to that single database.

---

## 10. Look It Up Later

### Database Creation & Configuration Checklist:
- [ ] Create DB: `CREATE DATABASE <name> AUTOMATIC STORAGE YES ON '<path>' USING CODESET UTF-8 TERRITORY US`.
- [ ] Explicitly activate: `ACTIVATE DATABASE <name>`.
- [ ] Inspect config: `db2 get db cfg for <name> show detail`.
- [ ] Apply dynamic change: `UPDATE DB CFG FOR <name> USING <param> <value> IMMEDIATE`.
- [ ] Check active databases: `db2 list active databases`.
- [ ] Graceful deactivation: `db2 force applications all && db2 deactivate db <name>`.

### Related Lessons:
- [B-01: Instances, Databases, Members, and Request Path](B-01-instances-databases-members-request-path.md)
- [B-05: Agents, EDUs, Units of Work, and Memory Areas](B-05-agents-edus-uow-memory-areas.md)
- [F-01: Circular and Archive Logging Architecture](../06-logging-backup-recovery/F-01-circular-archive-logging-chains-log-full.md)

### Authoritative References:
- [IBM Documentation: CREATE DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-create-database)
- [IBM Documentation: Configuration parameters summary](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-configuration-summary)
- [IBM Documentation: db2set — Db2 profile registry command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2set-db2-profile-registry)
