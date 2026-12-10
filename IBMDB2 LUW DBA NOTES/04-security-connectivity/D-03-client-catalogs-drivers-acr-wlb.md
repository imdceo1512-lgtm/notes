# D-03: Client Catalogs, Aliases, Drivers, Connection Configuration, and Reroute

```
Lesson ID: D-03
Domain: 04-security-connectivity
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (client host connecting to single-member or HADR LABDB)
Platform/Topology Notes:
  - Linux x86-64: CLP node/db catalogs (sqldbdir) vs DSN-less db2dsdriver.cfg; CLI/ODBC, JDBC Type 4, Python ibm_db.
  - AIX / Windows: Identical CLP CATALOG commands and db2dsdriver.cfg XML schema; Windows ODBC DSN registration via db2cli registerdsn.
  - DPF / pureScale: pureScale clients leverage Workload Balancing (WLB) across members via db2dsdriver.cfg (<WLB>) and ACR member lists.
Required Authority: Local client OS user (for client catalog / db2dsdriver.cfg); SYSADM/DBADM on server for UPDATE ALTERNATE SERVER.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Configure client-to-database connectivity using both classic CLP catalogs (`CATALOG TCPIP NODE` / `CATALOG DATABASE`) and modern driver XML configuration (`db2dsdriver.cfg`), validate DSNs with `db2cli validate`, and enable Automatic Client Reroute (ACR) and Workload Balancing (WLB) for seamless HADR/cluster failover.

**When to use:** Onboarding application servers, configuring JDBC Type 4 or Python `ibm_db` drivers, troubleshooting `SQL1013N` alias errors, or ensuring applications automatically reconnect to a new Primary after HADR takeover.

**Safest first step:** Inspect existing client definitions with `db2 list node directory`, `db2 list db directory`, and `db2cli validate -dsn <alias>` before modifying connection strings.

---

## 2. Learn the Concept

### Client Connection Models & Automatic Client Reroute (ACR)

Applications connect to Db2 via one of two mechanisms: **CLP Local Directory Catalogs** (stored binary directories under `sqllib/`) or **Driver Configuration (`db2dsdriver.cfg` / direct JDBC URL)** (lightweight, zero-instance client packages like IBM Data Server Driver).

```mermaid
flowchart LR
    subgraph ClientApp["Application / Client Host"]
        CLP["CLP Catalog (sqldbdir)\nCATALOG TCPIP NODE + DB"]
        Driver["Data Server Driver (CLI / ibm_db / JDBC)\ndb2dsdriver.cfg (DSN-less + ACR/WLB)"]
    end

    subgraph Network["TCP/IP or TLS (50000 / 50443)"]
        Conn["Active Session"]
        ACR["ACR Failover Redirect\n(SQL30108N Retry)"]
    end

    subgraph Servers["Db2 Server Pair (HADR)"]
        Primary["Primary Host (192.0.2.10:50000)"]
        Standby["Alternate Server / Standby (192.0.2.11:50000)"]
    end

    CLP --> Conn
    Driver --> Conn
    Conn --> Primary
    Primary -.->|"On Primary Crash / Takeover"| ACR
    ACR --> Standby
```

### Key Architectural Concepts:
1. **CLP Node & DB Directory vs. `db2dsdriver.cfg`:**
   - **CLP Directory:** Two-step catalog (`CATALOG TCPIP NODE` maps alias -> host:port; `CATALOG DB` maps alias -> node). Note: CLP caches directories in memory; changes require `db2 terminate` to refresh!
   - **`db2dsdriver.cfg`:** Modern XML file used by CLI, ODBC, .NET, PHP, Python (`ibm_db`), and Data Server Driver packages without needing a full Db2 client instance. Supports **ACR** (`<acr>`), **WLB** (`<wlb>`), and TLS settings natively.
2. **JDBC Type 4 vs. Type 2:** Always use **Type 4** pure-Java thin driver (`com.ibm.db2.jcc.DB2Driver` with `jdbc:db2://host:port/DBNAME`) in modern applications; it requires no native C libraries or local `sqllib` installation.
3. **Automatic Client Reroute (ACR) & Seamless Failover (`enableSeamlessFailover`):** Configured on the server (`UPDATE ALTERNATE SERVER FOR DATABASE LABDB USING HOSTNAME ... PORT ...`) and cached by the client upon first successful connection. If the primary fails or HADR executes a takeover, standard ACR throws **`SQL30108N`** (reconnected cleanly—application must retry the aborted transaction). For read-only/idempotent workloads using JDBC or CLI/ODBC, setting **`enableSeamlessFailover=1` (JDBC) / `enableSeamlessAcr` (`db2dsdriver.cfg`)** allows the driver to retry transparently without throwing an error **only** when the failure occurred outside an uncommitted transaction with no open held cursors or temp tables.

---

## 3. Choose an Approach

| Connectivity Method | Footprint | ACR & WLB Support | Best Suited For | Avoid When |
|---|---|---|---|---|
| **JDBC Type 4 (`db2jcc4.jar`)** | Single JAR file | Built-in (`enableClientReroute`, `enableSysplexWLB`) | Java / Spring Boot microservices | Legacy C/CLI binaries |
| **`db2dsdriver.cfg` (IBM Data Server Driver)** | Lightweight driver (~100 MB) | Full XML `<acr>` and `<wlb>` | Python (`ibm_db`), Node.js, Go, ODBC, modern containers | Interactive `db2` CLP shell scripting |
| **CLP Node/DB Catalog** | Full Db2 Client / Runtime | Server-pushed alternate server | DBA jumpboxes, legacy shell scripts running `db2` CLI | Containerized apps (too heavy, binary directory files) |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Server-Side Alternate Server Registration ]
   - On Primary: UPDATE ALTERNATE SERVER FOR DATABASE LABDB USING HOSTNAME <standby> PORT 50000.
         │
         ▼
[ Phase 2: Client Configuration (CLP or db2dsdriver.cfg) ]
   - CLP: CATALOG TCPIP NODE -> CATALOG DATABASE -> db2 TERMINATE.
   - Driver: Author db2dsdriver.cfg with <database>, <acr>, and <alternateserverlist>.
         │
         ▼
[ Phase 3: Validation & Smoke Test ]
   - Run db2cli validate -dsn <alias> (for driver) or db2 connect to <alias> (for CLP).
         │
         ▼
[ Phase 4: Failover / Reroute Behavior ]
   - Primary stops/takes over -> Client connection drops -> Driver tries alternate server ->
     Server returns SQL30108N (connection re-established) -> App retries UOW.
```

---

## 5. Do the Work

### Branch 1: CLP Node/DB Cataloging & Server Alternate Configuration
*Target:* Client Db2 CLP & Server Db2 CLP  
*Identity:* Client OS user / `db2inst1` on server  
*Required Authority:* Local catalog write access; `SYSADM`/`SYSCTRL` on server for `UPDATE ALTERNATE SERVER`

#### Step 1: Precheck Existing Client Catalogs
```bash
# Inspect current node and database directories
db2 "LIST NODE DIRECTORY"
db2 "LIST DATABASE DIRECTORY"
```

#### Step 2: Scoped Execution — Catalog Remote Node/DB & Configure ACR
```bash
# On Server (Primary): Register Standby host as Alternate Server for ACR
db2 "UPDATE ALTERNATE SERVER FOR DATABASE LABDB USING HOSTNAME 192.0.2.11 PORT 50000"

# On Client: Catalog TCP/IP Node and Database Alias
db2 "CATALOG TCPIP NODE n_lab REMOTE 192.0.2.10 SERVER 50000"
db2 "CATALOG DATABASE LABDB AS LABALIAS AT NODE n_lab AUTHENTICATION SERVER_ENCRYPT"

# Refresh CLP directory cache
db2 "TERMINATE"
```

#### Step 3: Expected Result
- Each catalog command returns `DB20000I`.
- `LIST DATABASE DIRECTORY` shows `Database alias = LABALIAS`, `Node name = N_LAB`, `Directory entry type = Remote`.

#### Step 4: Postcheck Verification
```bash
# Test remote connection using cataloged alias
db2 "CONNECT TO LABALIAS USER appuser"
db2 "VALUES CURRENT SERVER"
db2 "CONNECT RESET"
```

#### Step 5: Rollback / Escalation Boundary
If an alias points to the wrong host or port after testing:
```bash
db2 "UNCATALOG DATABASE LABALIAS"
db2 "UNCATALOG NODE n_lab"
db2 "TERMINATE"
```
*(Escalate to network/firewall owners if `nc -zv` fails to reach the server port.)*

---

### Branch 2: Configure DSN-less `db2dsdriver.cfg` with ACR and Validate
*Target:* Application / Client Host  
*Identity:* Application OS user  
*Required Authority:* Write access to `db2dsdriver.cfg`

#### Step 1: Precheck Existing Driver Configuration
```bash
echo "DB2DSDRIVER_CFG_PATH=${DB2DSDRIVER_CFG_PATH:-<unset>}"
ls -la ~/sqllib/cfg/db2dsdriver.cfg 2>/dev/null || echo "No default db2dsdriver.cfg present"
```

#### Step 2: Author `db2dsdriver.cfg`
Create `${DB2DSDRIVER_CFG_PATH}/db2dsdriver.cfg` (or default `~/sqllib/cfg/db2dsdriver.cfg`):
```xml
<configuration>
  <dsncollection>
    <dsn alias="LABALIAS" name="LABDB" host="192.0.2.10" port="50000"/>
  </dsncollection>
  <databases>
    <database name="LABDB" host="192.0.2.10" port="50000">
      <parameter name="CurrentSchema" value="APP"/>
      <parameter name="Authentication" value="SERVER_ENCRYPT"/>
      <acr>
        <parameter name="enableAcr" value="true"/>
        <parameter name="maxAcrRetries" value="5"/>
        <parameter name="acrRetryInterval" value="3"/>
        <alternateserverlist>
          <server name="standby" hostname="192.0.2.11" port="50000"/>
        </alternateserverlist>
      </acr>
    </database>
  </databases>
</configuration>
```

#### Step 3: Validate Configuration with `db2cli`
```bash
# Validate XML syntax, DSN resolution, and test live TCP connection
db2cli validate -dsn LABALIAS -connect -user appuser
```
*(Provide password interactively when prompted; avoid passing secrets on CLI flags).*

#### Step 4: Rollback / Uncatalog Boundary
If a catalog entry points to an old server:
```bash
db2 "UNCATALOG DATABASE LABALIAS"
db2 "UNCATALOG NODE n_lab"
db2 "TERMINATE"
```

---

## 6. Worked Example

### Realistic Scenario: Client Connection Fails with `SQL1013N` After Catalog Edit
A DBA updated a catalog entry in a script but forgot `db2 terminate`, or cataloged the wrong alias.

```bash
[appuser@app01 ~]$ db2 "CONNECT TO LAB_PROD USER appuser"
SQL1013N  The database alias name or database name "LAB_PROD" could not be found.  SQLSTATE=42705

[appuser@app01 ~]$ db2 "LIST DB DIRECTORY" | grep -iE "Database alias|Database name|Node name"
 Database alias                       = LABALIAS
 Database name                        = LABDB
 Node name                            = N_LAB

# Check if another alias was recently cataloged in another session without TERMINATE:
[appuser@app01 ~]$ db2 "TERMINATE"
DB20000I  The TERMINATE command completed successfully.

[appuser@app01 ~]$ db2 "CONNECT TO LABALIAS USER appuser"
Enter current password for appuser:
   Database Connection Information
 Database server        = DB2/LINUXX8664 12.1.0.0
 SQL authorization ID   = APPUSER
 Local database alias   = LABALIAS
```

**Interpretation:**
- `SQL1013N` occurred because the application targeted `LAB_PROD`, whereas the local directory defined `LABALIAS`.
- Running `LIST DB DIRECTORY` verified the exact alias and node mapping.

---

## 7. Diagnose Problems

### Issue 1: `SQL30108N` / Application Fails to Reconnect After HADR Takeover
- **Symptom:** After an HADR planned takeover, existing clients receive `SQL30081N` and stay disconnected instead of routing to the new primary.
- **Evidence Collection:**
  ```bash
  db2 "LIST DB DIRECTORY" | grep -i "Alternate"
  db2cli validate -dsn LABALIAS
  ```
- **Diagnostic Signature:** Alternate server hostname/port is blank on the server (`ALTERNATE_SERVER` not set), or `<acr>` is disabled in `db2dsdriver.cfg`.
- **Root Cause:** ACR requires *both* an initial alternate server definition (either pushed from Primary `UPDATE ALTERNATE SERVER` or configured in `db2dsdriver.cfg`) *and* client retry logic. Remember: ACR does **not** automatically replay uncommitted mid-flight SQL; it re-establishes the connection and returns `SQL30108N` so the app knows to retry its transaction!
- **Safe Correction:**
  1. Set `UPDATE ALTERNATE SERVER FOR DATABASE LABDB USING HOSTNAME <standby> PORT 50000` on Primary (and vice versa on Standby).
  2. Enable `enableAcr=true` in `db2dsdriver.cfg` or JDBC URL (`enableClientReroute=true`).
- **Recheck:** Test simulated primary stop and confirm client connects to standby.
- **Unsafe Fix to Avoid:** Do not rely on DNS CNAME flipping with high TTLs (>60s) as a substitute for ACR; connection pools cache resolved IP addresses!

### Issue 2: `SQL1005N` Database Alias Already Exists During Recatalog
- **Symptom:** Scripting `CATALOG DATABASE LABDB AS LABALIAS AT NODE n_lab` fails with `SQL1005N The database alias "LABALIAS" already exists`.
- **Evidence Collection:**
  ```bash
  db2 "LIST DB DIRECTORY"
  ```
- **Diagnostic Signature:** `LABALIAS` is already mapped to an obsolete node or IP.
- **Root Cause:** Attempting to overwrite an existing catalog entry without uncataloging it first.
- **Safe Correction:**
  1. Run `db2 "UNCATALOG DATABASE LABALIAS"` (and `UNCATALOG NODE ...` if changing host/port).
  2. Re-run `CATALOG` commands, followed by `db2 "TERMINATE"`.
- **Recheck:** Run `db2 "LIST DB DIRECTORY"` and confirm updated node target.
- **Unsafe Fix to Avoid:** Never manually delete files inside `~/sqllib/sqldbdir/` or `~/sqllib/sqlnodir/`.

---

## 8. Practice

### Guided Lab: Catalog Client Alias, Build `db2dsdriver.cfg`, and Validate

#### Lab Objectives:
1. Catalog a remote TCP/IP node and database alias using CLP.
2. Author a valid `db2dsdriver.cfg` with ACR settings.
3. Validate configuration with `db2cli validate`.

#### Step-by-Step Procedure:
```bash
# 1. Catalog loopback node and alias in CLP
db2 "CATALOG TCPIP NODE n_local REMOTE 127.0.0.1 SERVER 50000"
db2 "CATALOG DATABASE LABDB AS LAB_REM AT NODE n_local"
db2 "TERMINATE"

# 2. Verify directories
db2 "LIST NODE DIRECTORY"
db2 "LIST DATABASE DIRECTORY"

# 3. Create temporary db2dsdriver.cfg and validate
cat << 'EOF' > /tmp/test_dsdriver.cfg
<configuration>
  <dsncollection>
    <dsn alias="LAB_REM" name="LABDB" host="127.0.0.1" port="50000"/>
  </dsncollection>
  <databases>
    <database name="LABDB" host="127.0.0.1" port="50000">
      <acr>
        <parameter name="enableAcr" value="true"/>
        <alternateserverlist>
          <server name="alt1" hostname="127.0.0.1" port="50000"/>
        </alternateserverlist>
      </acr>
    </database>
  </databases>
</configuration>
EOF

DB2DSDRIVER_CFG_PATH=/tmp/test_dsdriver.cfg db2cli validate -dsn LAB_REM

# 4. Safe Failure Drill: Validate a non-existent DSN and test missing alias
DB2DSDRIVER_CFG_PATH=/tmp/test_dsdriver.cfg db2cli validate -dsn LAB_MISSING
db2 "CONNECT TO LAB_MISSING"
# Expect db2cli validation error for LAB_MISSING and SQL1013N from CLP!

# 5. Cleanup / Reset
rm -f /tmp/test_dsdriver.cfg
db2 "UNCATALOG DATABASE LAB_REM"
db2 "UNCATALOG NODE n_local"
db2 "TERMINATE"
```

**Expected Result:** `db2cli validate` reports valid XML and DSN resolution for `LAB_REM`, fails cleanly on `LAB_MISSING` (`SQL1013N` in CLP), and uncatalog + `TERMINATE` removes temporary entries cleanly.

**Explanation:** Separating CLP binary catalogs (`sqldbdir`) from driver XML (`db2dsdriver.cfg`) lets lightweight drivers use ACR/WLB without a full Db2 client instance, while `db2 TERMINATE` clears the CLP `db2bp` directory cache after catalog changes.

---

## 9. Check Understanding

1. **Why must you execute `db2 TERMINATE` after running `CATALOG TCPIP NODE` or `CATALOG DATABASE`?**  
   *Answer:* The Db2 CLP spawns a persistent background process (`db2bp`) that caches the node and database directories in memory. Without `db2 TERMINATE`, subsequent `CONNECT` commands in the same shell continue reading the stale cached directory.

2. **When Automatic Client Reroute (ACR) switches a client to the HADR Standby after a failover, what does `SQL30108N` tell the application?**  
   *Answer:* `SQL30108N` informs the application that the connection to the original server failed, **the driver successfully re-established the connection to the alternate server**, and any uncommitted transaction in flight was rolled back—meaning the application should cleanly re-execute its transaction from the beginning.

3. **Why is `db2dsdriver.cfg` preferred over CLP catalogs for Python (`ibm_db`), ODBC, and microservice containers?**  
   *Answer:* `db2dsdriver.cfg` is a plain-text, version-controllable XML file consumed directly by the lightweight IBM Data Server Driver without requiring a full Db2 client instance or binary `sqldbdir` directories, and it natively configures ACR, WLB, and TLS parameters per DSN.

---

## 10. Look It Up Later

### Client Connectivity Quick Reference:
- [ ] Catalog node: `db2 "CATALOG TCPIP NODE <node> REMOTE <host> SERVER <port>"`.
- [ ] Catalog DB: `db2 "CATALOG DATABASE <db> AS <alias> AT NODE <node>"`.
- [ ] Refresh CLP cache: `db2 "TERMINATE"`.
- [ ] Uncatalog DB/Node: `db2 "UNCATALOG DATABASE <alias>" && db2 "UNCATALOG NODE <node>"`.
- [ ] Set ACR on Server: `db2 "UPDATE ALTERNATE SERVER FOR DATABASE <db> USING HOSTNAME <alt_host> PORT <port>"`.
- [ ] Validate driver XML: `db2cli validate -dsn <alias>`.

### Related Lessons:
- [A-05: Networking, DNS, Ports, Firewalls, and Time](../01-host-linux-readiness/A-05-networking-dns-ports-firewalls-time.md)
- [D-04: TLS, Certificates, Keystores, and Encryption](D-04-tls-certificates-keystores-native-backup-encryption.md)
- [G-03: HADR Setup, Takeover, Reintegration, and Failback](../07-hadr-replication-topologies/G-03-hadr-setup-takeover-reintegration-failback.md)

### Authoritative References:
- [IBM Documentation: IBM Data Server Driver configuration file (`db2dsdriver.cfg`) location](https://www.ibm.com/docs/en/db2/12.1?topic=files-ibm-data-server-driver-configuration-file-location)
- [IBM Documentation: authentication — Authentication type configuration parameter](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-authentication-type-configuration-parameter)
