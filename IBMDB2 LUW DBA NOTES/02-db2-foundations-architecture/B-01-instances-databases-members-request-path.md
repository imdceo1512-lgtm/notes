# B-01: Instances, Databases, Members, Agents, and Db2 Request Path

```
Lesson ID: B-01
Domain: 02-db2-foundations-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Single-member baseline; IPC shared memory via POSIX/sysv IPC; db2sysc POSIX threads.
  - AIX: Shared memory via AIX Large Pages; IPC latching; DLPAR dynamic memory resize.
  - Windows: Named pipes for local IPC; db2sysc runs as Windows Service.
  - DPF / pureScale: In DPF, each partition runs an independent db2sysc; in pureScale, members and Cluster Caching Facilities (CF) communicate via RDMA.
Required Authority: db2inst1 (instance owner) for CLI commands; SYSADM for engine inspection.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Understand the structural hierarchy of Db2 instances, databases, members, and worker agents, and trace the lifecycle of an application request from initial network handshake to query result transmission.

**When to use:** Designing database instance topology, diagnosing connection establishment bottlenecks, isolating agent allocation failures (`SQL1224N`), or resolving instance accessibility errors (`SQL1031N`, `SQL1032N`).

**Safest first step:** Run non-destructive instance inspection commands (`db2ilist`, `db2 get instance`, `db2 list active databases`, and `db2pd -agents`) to verify instance ownership and active agent allocation.

---

## 2. Learn the Concept

### The Db2 Structural Hierarchy & Request Path

In Db2, the **Instance** is the overarching server process environment (`db2sysc`), which hosts one or more **Databases**. Within an instance, **Members** process transactions, and **Agents** (Engine Dispatchable Units) execute SQL on behalf of connected client applications.

```mermaid
sequenceDiagram
    autonumber
    participant App as Client Application (JDBC / CLI)
    participant Listener as Listener EDU (db2tcpcm)
    participant Pool as Agent Pool (NUM_POOLAGENTS)
    participant CoordAgent as Coordinator Agent (db2agent)
    participant Engine as Db2 Bufferpool / Storage Engine
    participant LogGW as Log Writer (db2loggw)

    App->>Listener: Connect Request (TCP/IP Port 50000)
    Listener->>Pool: Request Worker Agent
    alt Idle Agent Available in Pool
        Pool-->>Listener: Assign Cached db2agent
    else Pool Empty & Under MAX_COORDAGENTS
        Listener->>CoordAgent: Spawn New db2agent EDU
    end
    Listener-->>App: Connection Acknowledged (Assign AppHandle)
    App->>CoordAgent: Execute SQL (e.g., INSERT / SELECT)
    CoordAgent->>Engine: Read/Modify Pages in Buffer Pool
    CoordAgent->>LogGW: Write Transaction Log Record
    LogGW-->>CoordAgent: Log Buffer Updated
    CoordAgent-->>App: Return SQL Result Set & SQLCA
```

### Critical Architectural Nuances:
1. **Local IPC vs. Remote TCP/DRDA:** Local applications running on the same host connect via Inter-Process Communication (IPC) shared memory (`db2ipccm`), completely bypassing the network stack for maximum throughput. Remote applications connect over TCP/IP (DRDA protocol) to the `db2tcpcm` listener EDU.
2. **Coordinator Agents (`db2agent`):** When a client connects, Db2 allocates a dedicated coordinator agent (`db2agent`). This EDU coordinates SQL compilation, locks, subagents (in DPF or intra-partition parallelism), and returns result sets to the client.
3. **Fenced Sandbox (`db2fmp`):** Stored procedures or user-defined functions marked `FENCED` execute inside the separate `db2fmp` process space, isolated from the core database engine shared memory.

---

## 3. Choose an Approach

| Component | Standard / Recommended Practice | Fallback / Variant | Why Choose the Standard |
|---|---|---|---|
| **Connection Path** | **TCP/IP** (Universal network standard) | Local IPC / Shared Memory | TCP/IP enables security auditing, TLS encryption, and client reroute (ACR) |
| **Agent Allocation** | **Pooled Agents** (`NUM_POOLAGENTS > 0`) | Non-pooled (`NUM_POOLAGENTS = 0`) | Agent pooling avoids expensive thread creation/destruction overhead during connection storms |
| **Procedure Execution** | **FENCED** (`db2fmp`) | `NOT FENCED` (Unfenced) | Fenced execution prevents buggy application C/Java code from corrupting `db2sysc` engine RAM |
| **Topology** | **Single-Member** (Standard OLTP) | DPF or pureScale | Simpler operational model, lower hardware overhead for standard workloads (<10 TB) |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Instance Initialization ]
   - Source db2profile to set PATH, DB2INSTANCE, and shared library paths.
   - Execute db2start: spawns db2sysc, starts system EDUs and listeners (db2tcpcm).
         │
         ▼
[ Phase 2: Database Activation / First Connect ]
   - First connection or explicit ACTIVATE DATABASE allocates Database Memory.
   - Bufferpools, lock list, and log buffers are initialized in shared RAM.
         │
         ▼
[ Phase 3: Client Connect & Agent Assignment ]
   - db2tcpcm accepts TCP handshake; assigns db2agent from pool.
   - Application handle (AppHandle) is assigned; UOW begins.
         │
         ▼
[ Phase 4: SQL Execution & Commit ]
   - db2agent compiles/executes SQL, acquires locks, updates bufferpool.
   - db2loggw writes log records to disk upon COMMIT.
         │
         ▼
[ Phase 5: Disconnect & Agent Pooling ]
   - Client disconnects; db2agent releases database memory locks.
   - Agent returns to pool (idle) or terminates if pool is full.
```

---

## 5. Do the Work

### Branch 1: Instance Audit and Agent Request Path Inspection
*Target:* Db2 CLP on Linux host  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `SYSMON`

#### Step 1: Precheck Active Instance Environment
```bash
# Verify active environment variables
echo "Current DB2INSTANCE: ${DB2INSTANCE}"
which db2

# List all instances installed on the host
db2ilist
```

#### Step 2: Scoped Execution — Verify Instance State & Agent Population
```bash
# Check if the database manager is started
db2 get instance

# List active databases in memory
db2 list active databases

# Inspect active agents and pool statistics
db2pd -agents
```

#### Step 3: Expected Result
- `db2 get instance` returns: `The current database manager instance is: db2inst1`.
- `db2 list active databases` shows database `LABDB` with active connections.
- `db2pd -agents` displays active `db2agent` EDUs with mapped `AppHandl` values, plus idle pool agents.

#### Step 4: Postcheck Verification — Catalog Directory Integrity
```bash
# Inspect the local system database directory
db2 list database directory
```
*Expected Output:* `Database alias = LABDB`, `Directory entry type = Indirect` (or `Home`).

#### Step 5: Rollback / Recovery Boundary
If the instance is unresponsive or in an inconsistent state:
```bash
# Force disconnect all rogue connections and recycle instance
db2 force applications all
db2stop force
db2start
```

---

## 6. Worked Example

### Realistic Scenario: Tracing a Client Connection from Listener to Agent
A client connects from IP `192.0.2.77` to database `LABDB`. We trace the internal EDU and agent allocation.

```bash
[db2inst1@db2node01 ~]$ db2 "SELECT APPLICATION_HANDLE, APPLICATION_NAME, CLIENT_IPADDR, COORD_AGENT_PID FROM TABLE(MON_GET_CONNECTION(NULL, -2))"

APPLICATION_HANDLE   APPLICATION_NAME     CLIENT_IPADDR        COORD_AGENT_PID
-------------------- -------------------- -------------------- --------------------
                 841 java_app             192.0.2.77                          14829

[db2inst1@db2node01 ~]$ db2pd -agents | grep " 841 "
Address            AppHandl   PID        TID        EDUID      Type
0x00007f8a10024a00 841        14829      15342      52         Coord

[db2inst1@db2node01 ~]$ db2pd -edus | grep " 52 "
52         15342      db2agent (LABDB) 0
```

**Interpretation:**
- Client application `java_app` from `192.0.2.77` is assigned `AppHandle 841`.
- Engine process PID is `14829` (`db2sysc`).
- `db2pd -agents` reveals `AppHandle 841` is actively serviced by `EDUID 52` (OS TID `15342`).
- `db2pd -edus` confirms `EDUID 52` is a dedicated `db2agent (LABDB)` coordinator thread.

---

## 7. Diagnose Problems

### Issue 1: `SQL1032N The database manager is not started`
- **Symptom:** Running any Db2 command or connection attempt fails immediately with:
  `SQL1032N The database manager is not started. SQLSTATE=57019`
- **Evidence Collection:**
  ```bash
  db2 get instance
  ps -ef | grep db2sysc
  ```
- **Diagnostic Signature:** No `db2sysc` process is present in the Linux process table.
- **Root Cause:** The Db2 instance has not been started following a server reboot, or was stopped by an administrative task.
- **Safe Correction:**
  1. Ensure the instance environment is sourced: `. ~/sqllib/db2profile`.
  2. Issue start command:
     ```bash
     db2start
     ```
  3. Verify message `SQL1063N DB2START processing was successful.`
- **Recheck:** Re-run `db2 get instance` and test local connection: `db2 connect to LABDB`.
- **Unsafe Fix to Avoid:** Do not attempt to run `db2icrt` or re-create the instance when `SQL1032N` occurs; simply execute `db2start`.

### Issue 2: `SQL1031N The database directory cannot be found`
- **Symptom:** Connecting to a database fails with `SQL1031N The database directory cannot be found on the indicated drive. SQLSTATE=42705`.
- **Evidence Collection:**
  ```bash
  echo $DB2INSTANCE
  ls -ld ~/sqllib
  db2 list db directory
  ```
- **Diagnostic Signature:** `db2 list db directory` returns `SQL1031N`, or the user session has an unassigned or incorrect `$DB2INSTANCE` variable.
- **Root Cause:** The shell session did not source `~db2inst1/sqllib/db2profile`, or the user's home directory / database directory filesystem was unmounted.
- **Safe Correction:**
  1. Explicitly source the profile:
     ```bash
     . /home/db2inst1/sqllib/db2profile
     ```
  2. Verify that `/home/db2inst1` filesystem is mounted and owned by `db2inst1:db2iadm1`.
- **Recheck:** Run `db2 list database directory` and verify catalog entries are displayed.
- **Unsafe Fix to Avoid:** Never delete or manually edit the binary files inside the `sqldbdir/` directory.

---

## 8. Practice

### Guided Lab: Trace Client Connection Request Path to Worker Agent

#### Lab Objectives:
1. Verify instance operational status and catalog directories.
2. Establish a connection to `LABDB` and locate its `AppHandle`.
3. Correlate the connection to its internal `db2agent` EDU.

#### Step-by-Step Procedure:
```bash
# 1. Source instance profile
. ~/sqllib/db2profile

# 2. Verify instance is started
db2 get instance

# 3. Establish a local connection
db2 connect to LABDB

# 4. In a second terminal, inspect connection and active agent
db2 "SELECT APPLICATION_HANDLE, APPLICATION_NAME, SESSION_AUTH_ID FROM TABLE(MON_GET_CONNECTION(NULL, -2))"

# 5. Extract active EDU details for the connection
db2pd -agents

# 6. Safe Failure Drill: Simulate an uninitialized DB2INSTANCE environment in a subshell
(unset DB2INSTANCE; db2 list database directory) || echo "Observed expected SQL1031N/missing instance context"

# 7. Cleanup / Reset: Read-only inspection; disconnect CLP backend and confirm active instance
db2 terminate
db2pd -agents
db2 get instance
```

**Expected Result:** The live connection maps to an `AppHandle` and `db2agent` EDU; the subshell drill fails cleanly without disturbing the main shell; `terminate` returns the agent to the pool.

**Explanation:** Tracing `APPLICATION_HANDLE` from `MON_GET_CONNECTION` into `db2pd -agents` connects SQL-level sessions to engine threads, while the subshell drill shows why missing `db2profile` / `DB2INSTANCE` breaks directory lookup (`SQL1031N`).

---

## 9. Check Understanding

1. **What is the operational difference between a local IPC connection and a remote TCP/IP connection in Db2?**  
   *Answer:* A local connection uses Inter-Process Communication (IPC) via shared memory segments (`db2ipccm`), bypassing the network socket layer entirely for minimal latency. A remote connection connects over the network to the `db2tcpcm` listener EDU using the DRDA protocol, requiring TCP handshakes, firewall validation, and optional TLS encryption.

2. **Why does Db2 utilize an Agent Pool (`NUM_POOLAGENTS`) instead of destroying and recreating threads for every transaction?**  
   *Answer:* Spawning and destroying OS threads incurs operating system kernel context switching and memory allocation overhead. Under high-frequency connection turnover, thread creation latency throttles database throughput. The agent pool keeps pre-allocated, idle `db2agent` EDUs in memory, ready to service incoming requests instantaneously.

3. **What is the function of the `db2fmp` process and why is it separated from `db2sysc`?**  
   *Answer:* `db2fmp` (Fenced Mode Process) executes external stored procedures, user-defined functions (UDFs), and external libraries under an unprivileged user identity (`db2fenc1`). By running outside the `db2sysc` process memory, any segmentation fault, memory leak, or crash in the user procedure is contained within `db2fmp`, protecting the main database engine from crashing.

---

## 10. Look It Up Later

### Instance & Request Path Quick Checklist:
- [ ] Source profile: `. ~db2inst1/sqllib/db2profile`.
- [ ] Check active instance: `db2 get instance`.
- [ ] Verify manager started: `ps -ef | grep db2sysc` or `db2start`.
- [ ] List active databases: `db2 list active databases`.
- [ ] Inspect agent pool and active workers: `db2pd -agents`.
- [ ] Verify system database directory: `db2 list database directory`.

### Related Lessons:
- [A-02: Linux Identity, Permissions, and Limits](../01-host-linux-readiness/A-02-linux-identity-permissions-limits.md)
- [B-02: Installation Copies, Licensing, and Instance Lifecycle](B-02-install-copies-licensing-instance-lifecycle.md)
- [B-05: Agents, EDUs, Units of Work, and Memory Areas](B-05-agents-edus-uow-memory-areas.md)
- [E-04: Connections, Applications, and Long-Running Work](../05-monitoring-diagnostics/E-04-connections-applications-uow-long-running.md)

### Authoritative References:
- [IBM Documentation: db2start — Start Db2 command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2start-start-command)
- [IBM Documentation: Configuration parameters summary](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-configuration-summary)
- [IBM Documentation: MON_GET_DATABASE table function](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
