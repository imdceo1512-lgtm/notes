# D-06: Layer-by-Layer Security and Connectivity Failure Diagnosis

```
Lesson ID: D-06
Domain: 04-security-connectivity
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: 6-layer triage combining ss/nc/tcpdump, openssl/GSKit, PAM/db2diag, SYSCAT.*AUTH, RCAC/LBAC, and db2cli/db2trc.
  - AIX / Windows: Same 6-layer diagnostic model; replace ss/nc with netstat/Test-NetConnection on AIX/Windows.
  - DPF / pureScale: Verify connectivity and auth config uniformly across all cluster hosts/members and virtual IPs (VIPs).
Required Authority: Client OS user + Server db2inst1 (`db2diag`, `db2pd`, `db2trc`) + OS root (for `ss`, `firewall-cmd`, `/var/log/secure`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Isolate and resolve client connectivity and security failures systematically across **six sequential layers**—1) Network/DNS/Firewall, 2) TLS/GSKit, 3) Authentication/PAM/Plugins, 4) Authorities/Privileges, 5) RCAC/LBAC, and 6) Client Catalog/Driver—correlating client error codes with server-side evidence.

**When to use:** Any "application cannot connect" or "access denied" incident (`SQL30081N`, `SQL30082N`, `SQL1013N`, `SQL5043N`, `SQL0551N`), especially when application logs report vague driver timeouts.

**Safest first step:** Never guess or reboot the database first. Identify the **exact `SQLCODE` and reason code** on the client, match the UTC timestamp against `db2diag -H 30m`, and walk the 6 layers from bottom (TCP/DNS) to top (SQL/RCAC).

---

## 2. Learn the Concept

### The 6-Layer Connectivity & Security Triage Model

Every Db2 request traverses six layers in strict order. A failure at Layer 1 (`SQL30081N`) never reaches Layer 3 (`SQL30082N`); a failure at Layer 3 never reaches Layer 4 (`SQL0551N`).

```mermaid
flowchart TD
    L6["Layer 6: Client Catalog & Driver\nErrors: SQL1013N, SQL1531N\nEvidence: db2 list db directory, db2cli validate"]
    L1["Layer 1: DNS, TCP/IP & Firewall\nErrors: SQL30081N (rc=110/111/104)\nEvidence: getent hosts, nc -zv, ss -tulpn, tcpdump"]
    L2["Layer 2: TLS & GSKit Keystore\nErrors: SQL30081N (GSK rc=414/408), SQL5043N\nEvidence: openssl s_client, gsk8capicmd_64"]
    L3["Layer 3: Authentication & PAM/Plugins\nErrors: SQL30082N (rc=15/17/24)\nEvidence: db2diag -g sqlcode:=-30082, /var/log/secure"]
    L4["Layer 4: Authorities & Object Privileges\nErrors: SQL1060N, SQL0551N, SQL0552N\nEvidence: AUTH_LIST_AUTHORITIES_FOR_AUTHID, SYSCAT.*AUTH"]
    L5["Layer 5: Fine-Grained RCAC / LBAC\nSymptoms: 0 rows (+100) or masked values\nEvidence: SYSCAT.CONTROLS, SYSCAT.SECURITYPOLICIES"]

    L6 --> L1 --> L2 --> L3 --> L4 --> L5
```

### Critical Diagnostic Rules:
1. **Timestamp Correlation:** Always align client failure timestamps (in UTC) with server `db2diag.log` entries. If **zero** entries appear in `db2diag.log` on the server at the failure timestamp, the request died at **Layer 1 (Network/Firewall)** or **Layer 6 (Client misconfiguration pointing to the wrong host)**!
2. **Error Code Separation:**
   - `SQL30081N` = Network / Socket / TLS transport failure (Layers 1–2).
   - `SQL30082N` = Security / Authentication / Plugin failure (Layer 3).
   - `SQL1060N` = User authenticated OK, but lacks `CONNECT` privilege on database (Layer 4).
   - `SQL0551N` / `SQL0552N` = Connected OK, lacks object privilege or DB authority (Layer 4).
3. **`db2trc` as Last Resort:** For intermittent driver-level TLS or handshake bugs that `db2diag.log` does not explain, capture a short, bounded `db2trc` on the client (`db2trc on -t -f trace.dmp` -> reproduce -> `db2trc off`).

---

## 3. Choose an Approach

| Symptom / Error Pattern | Jump Directly To | Primary Client Evidence | Primary Server Evidence |
|---|---|---|---|
| **`SQL1013N` / Wrong host** | **Layer 6** (Catalog/Driver) | `db2 list db directory`, `db2dsdriver.cfg` | None (never reached server) |
| **`SQL30081N rc=110/111`** | **Layer 1** (TCP/DNS/Firewall) | `getent hosts`, `nc -zv <host> <port>` | `ss -tulpn`, `firewall-cmd --list-all`, `tcpdump` |
| **`SQL30081N` TLS / `GSK` error** | **Layer 2** (TLS/GSKit) | `openssl s_client -connect host:50443` | `gsk8capicmd_64 -cert -details`, `db2diag.log` |
| **`SQL30082N rc=15/17/24`** | **Layer 3** (Auth/PAM) | Client auth string / username | `db2diag -g sqlcode:=-30082`, `/var/log/secure`, `chage -l` |
| **`SQL1060N` / `SQL0551N`** | **Layer 4** (Authz/Grants) | Exact SQL & authID | `AUTH_LIST_AUTHORITIES_FOR_AUTHID`, `SYSCAT.TABAUTH` |
| **Missing rows / masked data** | **Layer 5** (RCAC/LBAC) | Query output vs expected | `SYSCAT.CONTROLS` |

---

## 4. Understand the Lifecycle

```
[ Step 1: Capture Exact Client Error ]
   - Record SQLCODE, SQLSTATE, protocol rc, target host/port, authID, and UTC time.
         │
         ▼
[ Step 2: Check Layer 6 & Layer 1 (Reachability) ]
   - Verify DSN/catalog points to intended host:port.
   - Run nc -zv <host> <port>. If blocked -> fix firewall/listener.
         │
         ▼
[ Step 3: Check Layer 2 (TLS Handshake) ]
   - If using SSL port, run openssl s_client. Fix expired/untrusted CA cert.
         │
         ▼
[ Step 4: Check Layer 3 (Authentication) ]
   - Inspect db2diag.log for SQL30082N reason code and PAM /var/log/secure.
         │
         ▼
[ Step 5: Check Layer 4 & Layer 5 (Authorization & RCAC) ]
   - Query AUTH_LIST_AUTHORITIES_FOR_AUTHID and SYSCAT.CONTROLS.
         │
         ▼
[ Step 6: End-to-End Verification ]
   - Re-run minimal client connection + smoke query and confirm SQLCODE = 0.
```

---

## 5. Do the Work

### Branch 1: Execute the 6-Layer Triage Playbook
*Target:* Client Host & Db2 Server Host  
*Identity:* Client OS user / `db2inst1` & `root` on server  
*Required Authority:* Client read access; server `SYSADM` / `SYSMON` + OS read on logs

#### Step 1: Precheck — Capture Exact Client Symptom, UTC Timestamp, and Scope
```bash
# Anchor diagnostic timeline in UTC and record exact SQLCODE/SQLSTATE, host, port, and authID
date -u
db2 "GET DBM CFG" | grep -iE "SVCENAME|SSL_SVCENAME|AUTHENTICATION"
```
*(Before modifying firewall, TLS, or authorization rules, confirm the exact failing `SQLCODE`, reason code, target alias/host/port, and `AUTHID`.)*

#### Step 2: Layer 6 & Layer 1 Verification (Client & Network)
```bash
# On Client: verify DSN/alias target and DNS + TCP reachability
db2cli validate -dsn LABALIAS
getent hosts db2node01.example.com
nc -zv 192.0.2.10 50000
```

#### Step 3: Layer 2 Verification (TLS Handshake, if port 50443)
```bash
# Probe TLS certificate chain and supported TLS version
openssl s_client -connect 192.0.2.10:50443 -showcerts </dev/null
```

#### Step 4: Layer 3 Verification (Server Authentication Logs)
```bash
# On Server: filter recent authentication errors in db2diag.log
db2diag -H 1h -g "sqlcode:=-30082"

# On Server (as root): inspect PAM authentication log
tail -n 30 /var/log/secure
```

#### Step 5: Layer 4 & Layer 5 Verification (Authorities & RCAC)
```bash
# On Server: verify effective rights and active RCAC controls for user APPUSER
db2 "SELECT * FROM TABLE(SYSPROC.AUTH_LIST_AUTHORITIES_FOR_AUTHID('APPUSER', 'U')) WHERE D_USER='Y' OR D_GROUP='Y' OR ROLE_USER='Y'"
db2 "SELECT TABNAME, CONTROLNAME, CONTROLTYPE, ENABLED FROM SYSCAT.CONTROLS WHERE TABSCHEMA='APP'"
```

#### Step 6: End-to-End Postcheck
```bash
# Minimal reproducible client test
db2 "CONNECT TO LABALIAS USER appuser"
db2 "SELECT CURRENT SERVER, SESSION_USER FROM SYSIBM.SYSDUMMY1"
db2 "CONNECT RESET"
```

#### Step 7: Escalation / Stop Boundary
- Stop probing lower layers once a layer fails (`nc -zv` timeout -> escalate to Network/Firewall team; TLS chain/CA failure -> escalate to PKI/Security team; PAM/AD failure -> escalate to OS/Identity team).
- Only use `db2trc` as a last resort for a short, bounded reproduction window (`db2trc on` -> single reproduce -> `db2trc off`) and remove temporary trace files immediately afterward.

---

## 6. Worked Example

### Realistic Scenario: Triaging a Multi-Symptom Application Outage
After a firewall and certificate maintenance window, `billing-svc` reports connection failures. We triage layer by layer.

```bash
# 1. Application log shows:
# com.ibm.db2.jcc.am.DisconnectNonTransientConnectionException:
# [jcc][t4][2043][11550] Exception java.net.SocketTimeoutException: Error opening socket to server 192.0.2.10 on port 50443. SQLCODE=-4499, SQLSTATE=08001

# 2. Layer 1 Check on Server:
[root@db2node01 ~]# ss -tulpn | grep 50443
tcp   LISTEN 0      128    0.0.0.0:50443   0.0.0.0:*   users:(("db2sysc",pid=14829,fd=33))
[root@db2node01 ~]# firewall-cmd --list-ports
50000/tcp   <-- Port 50443 is MISSING from firewalld!

# 3. Fix Layer 1:
[root@db2node01 ~]# firewall-cmd --permanent --add-port=50443/tcp && firewall-cmd --reload

# 4. Retest -> Now client receives a NEW error (Layer 2!):
# SQLCODE=-4499 ... javax.net.ssl.SSLHandshakeException: PKIX path building failed

# 5. Layer 2 Check:
[app@app01 ~]$ openssl s_client -connect 192.0.2.10:50443 </dev/null | grep -E "subject=|issuer="
subject=CN=db2node01.example.com
issuer=CN=Corp-Internal-CA-2026   <-- Server cert renewed under new 2026 CA!

# 6. Fix Layer 2: Import new Corp-Internal-CA-2026 root cert into app Java truststore (keytool -importcert)
# 7. Retest -> Client connects cleanly!
```

**Interpretation:**
- Two stacked issues existed: Layer 1 (firewall missing port 50443) masked Layer 2 (Java truststore missing the newly rotated CA certificate).
- Fixing Layer 1 exposed the Layer 2 TLS handshake failure, which `openssl s_client` isolated immediately.

---

## 7. Diagnose Problems

### Issue 1: Misdiagnosing `SQL1060N` as an Authentication Password Failure
- **Symptom:** User `qa_user` receives `SQL1060N User "QA_USER" does not have the CONNECT privilege. SQLSTATE=08004`, and the team repeatedly resets their Linux password.
- **Evidence Collection:**
  ```bash
  db2 "? SQL1060N"
  db2 "SELECT GRANTEE, GRANTEETYPE, CONNECTAUTH FROM SYSCAT.DBAUTH WHERE GRANTEE IN ('PUBLIC', 'QA_USER')"
  ```
- **Diagnostic Signature:** `SQLSTATE 08004` (`SQL1060N`), not `SQL30082N`.
- **Root Cause:** Layer 3 (password/PAM authentication) **succeeded**, and Db2 rejected the user at **Layer 4** because `CONNECT` was revoked from `PUBLIC` and never granted to `QA_USER` (or their role/group).
- **Safe Correction:**
  1. As `SECADM`, grant `CONNECT` to the user's assigned role:
     ```bash
     db2 "GRANT CONNECT ON DATABASE TO ROLE qa_role"
     ```
- **Recheck:** Retest `db2 "CONNECT TO LABDB USER qa_user"`.
- **Unsafe Fix to Avoid:** Do not re-grant `CONNECT` to `PUBLIC` if your security baseline explicitly restricts database access to named roles.

### Issue 2: Intermittent Driver Hang Requiring Bounded `db2trc` Capture
- **Symptom:** A CLI/ODBC application hangs intermittently during TLS or Kerberos handshake with no clear message in `db2diag.log`.
- **Evidence Collection:**
  ```bash
  # Capture bounded client trace (in dedicated debug window only!)
  db2trc on -t -f /tmp/cli_trc.dmp
  # Reproduce single failed connection attempt
  db2cli validate -dsn LABALIAS -connect -user appuser
  db2trc off
  db2trc flw /tmp/cli_trc.dmp /tmp/cli_trc.flw
  db2trc fmt /tmp/cli_trc.dmp /tmp/cli_trc.fmt
  ```
- **Diagnostic Signature:** `db2trc` flow/format output reveals the exact failing API return code (e.g., `gsk_secure_soc_init` error or `sqloGetEnv` missing path).
- **Root Cause:** Client driver library mismatch or missing `SSL_CLNT_KEYDB` path inside driver configuration.
- **Safe Correction:** Fix the exact missing client library/parameter shown in `cli_trc.fmt`, and immediately remove temporary trace files (`rm -f /tmp/cli_trc.*`).
- **Recheck:** Re-run `db2cli validate -dsn LABALIAS -connect`.
- **Unsafe Fix to Avoid:** Never leave `db2trc on` running continuously in production—`db2trc` writes massive memory/disk trace buffers and severely degrades throughput!

---

## 8. Practice

### Guided Lab: Diagnose Planted Breakages Across Layers 1, 3, and 4

#### Lab Objectives:
1. Distinguish `SQL30081N` (Layer 1), `SQL30082N` (Layer 3), and `SQL1060N` / `SQL0551N` (Layer 4).
2. Gather exact non-destructive evidence for each layer.
3. Verify end-to-end connectivity after remediation.

#### Step-by-Step Procedure:
```bash
# 1. Layer 1 Safe Failure Drill: Probe closed port to observe TCP refuse/timeout behavior
nc -zv 127.0.0.1 59999

# 2. Layer 2 Check: Verify TLS/TCP listener port state
ss -tulpn | grep -E "50000|50443"

# 3. Layer 3 Check: Inspect db2diag.log for any auth errors in last 24h
db2diag -H 24h -g "sqlcode:=-30082"

# 4. Layer 4 & Layer 6 Safe Failure Drill: Query effective authorities and trigger SQL1013N on unknown alias
db2 "CONNECT TO LABDB"
db2 "SELECT AUTHORITY, D_USER, ROLE_USER FROM TABLE(SYSPROC.AUTH_LIST_AUTHORITIES_FOR_AUTHID('DB2INST1', 'U'))"
db2 "CONNECT TO NONEXIST_ALIAS"
# Expect SQL1013N (Layer 6 client catalog error)!

# 5. Cleanup / Reset (Read-only lab)
db2 "CONNECT RESET"
db2 "TERMINATE"
```

**Expected Result:** Each probe cleanly isolates a specific layer (`nc` connection refused at Layer 1, `SQL1013N` at Layer 6, effective authorities at Layer 4) without modifying production configurations.

**Explanation:** Walking the 6-layer model from transport (`nc`/`ss`) to TLS (`openssl`), authentication (`db2diag`), authorization (`AUTH_LIST_AUTHORITIES_FOR_AUTHID`), and client catalog (`SQL1013N`) prevents wasted password resets when the actual failure occurs at an earlier or later layer.

---

## 9. Check Understanding

1. **If a remote Java app gets `SQL30081N` (`SocketTimeoutException`) and `db2diag.log` on the server shows zero entries at that timestamp, which layers are eliminated and where is the fault?**  
   *Answer:* Layers 3, 4, and 5 are eliminated because the connection never reached the Db2 authentication/SQL engine. The fault lies at **Layer 1** (firewall dropping packets, wrong IP/routing, or `db2sysc` not listening) or **Layer 6** (app URL points to the wrong host or port).

2. **How do you distinguish an authentication rejection (`SQL30082N`) from a missing `CONNECT` privilege (`SQL1060N`)?**  
   *Answer:* `SQL30082N` (Layer 3) means the identity/credentials failed verification in the security plugin or PAM (wrong password, locked OS user, expired password, auth mode mismatch). `SQL1060N` (Layer 4) means authentication **succeeded**, but the user lacks `CONNECT` privilege on the target database.

3. **What critical safety rule applies when using `db2trc` on a busy host?**  
   *Answer:* Always capture `db2trc` for the shortest bounded reproduction window possible (seconds, not hours), ensure enough disk space or memory buffer (`-m`), and immediately run `db2trc off` as soon as the single error reproduces—never leave `db2trc` active in steady-state production.

---

## 10. Look It Up Later

### 6-Layer Security & Connectivity Checklist:
- [ ] **Layer 6 (Client):** `db2 list db directory`, `db2cli validate -dsn <alias>`.
- [ ] **Layer 1 (Network):** `getent hosts <host>`, `nc -zv <host> <port>`, `ss -tulpn`, `firewall-cmd --list-all`.
- [ ] **Layer 2 (TLS):** `openssl s_client -connect <host>:<port>`, `gsk8capicmd_64 -cert -list`.
- [ ] **Layer 3 (Auth):** `db2diag -H 1h -g sqlcode:=-30082`, `/var/log/secure`, `chage -l <user>`.
- [ ] **Layer 4 (Authz):** `AUTH_LIST_AUTHORITIES_FOR_AUTHID('<USER>', 'U')`, `SYSCAT.DBAUTH`, `SYSCAT.TABAUTH`.
- [ ] **Layer 5 (RCAC/LBAC):** `SYSCAT.CONTROLS`, `SYSCAT.SECURITYPOLICIES`.

### Related Lessons:
- [A-05: Networking, DNS, Ports, Firewalls, and Time](../01-host-linux-readiness/A-05-networking-dns-ports-firewalls-time.md)
- [D-01: Authentication, OS Identity, and Security Plugins](D-01-authentication-os-identity-security-plugins.md)
- [D-03: Client Catalogs, Drivers, and ACR](D-03-client-catalogs-drivers-acr-wlb.md)
- [D-04: TLS, Certificates, Keystores, and Encryption](D-04-tls-certificates-keystores-native-backup-encryption.md)

### Authoritative References:
- [IBM Documentation: db2diag — db2diag logs analysis tool](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2diag-logs-analysis-tool)
- [IBM Documentation: Configuring TLS support in Db2 servers](https://www.ibm.com/docs/en/db2/12.1?topic=server-configuring-tls-support-db2)
- [IBM Documentation: authentication — Authentication type configuration parameter](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-authentication-type-configuration-parameter)
- [IBM Documentation: Authorization, privileges, and object ownership](https://www.ibm.com/docs/en/db2/12.1?topic=ownership-authorization-privileges-object)
