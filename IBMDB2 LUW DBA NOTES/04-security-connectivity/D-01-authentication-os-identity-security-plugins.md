# D-01: Authentication, Operating-System Identity, Providers, and Security Plugins

```
Lesson ID: D-01
Domain: 04-security-connectivity
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Default OS PAM authentication (ibmosauth); GROUP_PLUGIN / LOCAL_GROUP; JWT TOKEN authentication in 12.1.
  - AIX: Standard AIX LAM/authenticate() via OS security (/etc/security/user); Kerberos via NAS/KRB5.
  - Windows: Windows Security Accounts Manager (SAM) / Active Directory domain authentication; SSPI / Kerberos.
  - DPF / pureScale: Authentication settings in DBM CFG and security plugin libraries must be identical across all nodes/members.
Required Authority: SYSADM (to update DBM CFG authentication parameters); OS root (to configure PAM or Kerberos keytabs).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Configure how IBM Db2 12.1 verifies user identity (`AUTHENTICATION` in `DBM CFG`) and resolves OS/directory group memberships (`GROUP_PLUGIN`), choosing safely among `SERVER`, `SERVER_ENCRYPT`, `KERBEROS`, `GSSPLUGIN`, and `TOKEN` (JWT) without storing credentials in Db2 itself.

**When to use:** Securing new database instances, transitioning away from plaintext `SERVER` authentication, integrating enterprise SSO/LDAP/PAM/Kerberos, or troubleshooting `SQL30082N` authentication failures.

**Safest first step:** Inspect current instance authentication and plugin parameters using `db2 get dbm cfg | grep -iE "AUTHENTICATION|PLUGIN|CLNT_PW_PLUGIN"` before changing modes (changing `AUTHENTICATION` is deferred and requires `db2stop`/`db2start`).

---

## 2. Learn the Concept

### How Db2 Delegates Authentication & Group Resolution

Unlike some databases that store user passwords inside internal tables, **Db2 LUW does not store passwords**. Instead, Db2 delegates credential verification and group lookup to external security plugins—by default, the operating system (Linux PAM, AIX LAM, or Windows AD/SAM).

```mermaid
sequenceDiagram
    autonumber
    participant Client as Client Driver (CLI/JDBC)
    participant Db2 as Db2 Listener & Agent
    participant AuthPlugin as Userid/Password or GSS/TOKEN Plugin
    participant GroupPlugin as Group Plugin (OS / LDAP)

    Client->>Db2: CONNECT TO LABDB USER appuser (Encrypted Creds / Ticket / JWT)
    Db2->>AuthPlugin: Validate Identity via DBM CFG AUTHENTICATION
    alt Valid Credentials
        AuthPlugin-->>Db2: Auth OK (Canonical AuthID)
        Db2->>GroupPlugin: Lookup Groups for AuthID
        GroupPlugin-->>Db2: Returns Group List (e.g. APP_RO, DB2IADM1)
        Db2-->>Client: Connection Established
    else Invalid / Expired / Plugin Mismatch
        AuthPlugin-->>Db2: Error RC (e.g. rc=15, rc=24)
        Db2-->>Client: SQL30082N Security processing failed
    end
```

### Key Architectural Concepts:
1. **`AUTHENTICATION` Modes (`DBM CFG`):**
   - **`SERVER`:** Username and password are sent in **cleartext** (safe *only* when wrapped inside TLS!).
   - **`SERVER_ENCRYPT`:** Client and server negotiate an encrypted exchange (AES/DES) for username/password over non-TLS sockets, or use TLS directly.
   - **`CLIENT`:** Server trusts the client OS to have already authenticated the user (legacy/high-risk unless restricted to trusted app servers via `TRUST_CLNTAUTH`).
   - **`KERBEROS` / `GSSPLUGIN`:** Passwordless ticket-based authentication via Active Directory/MIT KDC.
   - **`TOKEN` (Db2 11.5.4+ / 12.1):** Authenticates clients presenting signed JSON Web Tokens (JWT) from an external Identity Provider (IdP).
2. **`SYSADM_GROUP`, `SYSCTRL_GROUP`, `SYSMAINT_GROUP`, `SYSMON_GROUP`:** Instance-level authorities in `DBM CFG` are bound to **OS/directory groups**, not individual usernames.
3. **Linux PAM & Locked Accounts:** On Linux, `db2ckpw` / `ibmosauth` validates credentials against PAM (`/etc/pam.d/db2`). An expired OS password (`chage -l appuser`) or PAM tally lockout immediately triggers `SQL30082N`, even if the password string is correct!

---

## 3. Choose an Approach

| Auth Mode (`DBM CFG`) | Wire Protection | Identity Provider | Best Suited For | Avoid When |
|---|---|---|---|---|
| **`SERVER_ENCRYPT`** | Encrypted password handshake | Local OS / PAM / LDAP | Standard non-TLS or mixed client environments | Strict zero-password SSO or TLS-only policies |
| **`SERVER` + TLS 1.2/1.3** | Full TLS tunnel | Local OS / PAM / LDAP | Modern TLS-enforced environments (avoids double encryption) | Unencrypted TCP/50000 listeners (cleartext passwords!) |
| **`KERBEROS` / `GSSPLUGIN`** | Kerberos mutual auth | Enterprise AD / KDC | Single sign-on, Windows/Linux AD integration | Workloads lacking KDC/keytab infrastructure |
| **`TOKEN` (JWT)** | Bearer token (requires TLS) | OIDC / OAuth2 IdP | Cloud-native microservices and short-lived tokens | Legacy clients without token support |
| **`CLIENT`** | None (trusts client) | Client OS | Never recommended without `TRUST_ALLCLNTS=NO` | Any untrusted network or multi-user client host |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Inspect Current Auth & Plugin Config ]
   - Check DBM CFG: AUTHENTICATION, SRVCON_AUTH, GROUP_PLUGIN, SYSADM_GROUP.
   - Verify OS PAM rules (/etc/pam.d/db2 or system-auth) and user account status.
         │
         ▼
[ Phase 2: Update DBM CFG Authentication Mode ]
   - db2 "UPDATE DBM CFG USING AUTHENTICATION SERVER_ENCRYPT".
   - Note: DBM CFG AUTHENTICATION is DEFERRED (Delayed Value != Current Value).
         │
         ▼
[ Phase 3: Maintenance Window Instance Restart ]
   - db2stop (graceful) -> db2start.
   - Plugins are loaded into db2sysc memory at startup.
         │
         ▼
[ Phase 4: Remote Verification & Negative Testing ]
   - Test remote TCP connection with valid user -> Success.
   - Test invalid/expired user -> Confirm SQL30082N and check db2diag.log.
```

---

## 5. Do the Work

### Branch 1: Configure `SERVER_ENCRYPT` and Validate PAM/OS Group Lookup
*Target:* Db2 CLP & Linux Shell  
*Identity:* `db2inst1` (Db2) / `root` (OS user verification)  
*Required Authority:* `SYSADM` (`DBM CFG`); OS `root` for account checks

#### Step 1: Precheck Current Authentication Settings
```bash
# Inspect DBM authentication, plugin, and SYS* group parameters
db2 "GET DBM CFG SHOW DETAIL" | grep -iE "AUTHENTICATION|PLUGIN|SYSADM_GROUP|TRUST"
```

#### Step 2: Scoped Execution — Set `SERVER_ENCRYPT` and Restart Instance
```bash
# 1. Update DBM CFG to SERVER_ENCRYPT
db2 "UPDATE DBM CFG USING AUTHENTICATION SERVER_ENCRYPT"

# 2. Check Delayed vs Current Value
db2 "GET DBM CFG SHOW DETAIL" | grep -i "AUTHENTICATION"

# 3. Restart instance to load authentication mode
db2stop
db2start
```

#### Step 3: Expected Result
- `UPDATE DBM CFG` returns `DB20000I`.
- After `db2start`, `GET DBM CFG SHOW DETAIL` shows `Current Value = SERVER_ENCRYPT` and `Delayed Value = SERVER_ENCRYPT`.

#### Step 4: Postcheck Verification — Test Remote Authentication & Group Mapping
```bash
# Test remote TCP/IP loopback authentication (prompting for password safely, never on CLI)
db2 "CONNECT TO LABDB USER appuser"

# Inside Db2, verify resolved groups for the connected user
db2 "SELECT GROUP FROM TABLE(SYSPROC.AUTH_LIST_GROUPS_FOR_AUTHID('APPUSER'))"
db2 "CONNECT RESET"
```

#### Step 5: Rollback / Escalation Boundary
If an application driver cannot negotiate `SERVER_ENCRYPT` and you must temporarily revert during a change window:
```bash
db2 "UPDATE DBM CFG USING AUTHENTICATION SERVER"
db2stop && db2start
```
*(Ensure TLS `SSL_SVCENAME` is enforced if reverting to `SERVER`.)*

---

## 6. Worked Example

### Realistic Scenario: Diagnosing `SQL30082N rc=24` and `rc=15` During User Onboarding
A newly provisioned service account `svc_etl` fails to connect to `LABDB` over TCP/IP.

```bash
[db2inst1@db2node01 ~]$ db2 "CONNECT TO LABDB USER svc_etl"
Enter current password for svc_etl:
SQL30082N  Security processing failed with reason "24" ("USERNAME AND/OR PASSWORD INVALID").  SQLSTATE=08001

# Check OS account status as root:
[root@db2node01 ~]# chage -l svc_etl
Last password change                                    : password must be changed
Password expires                                        : password must be changed
Account expires                                         : never

# Fix expired password policy on Linux:
[root@db2node01 ~]# passwd svc_etl
# (Enter non-expired password interactively)
[root@db2node01 ~]# chage -M 99999 svc_etl

# Retest connection:
[db2inst1@db2node01 ~]$ db2 "CONNECT TO LABDB USER svc_etl"
Enter current password for svc_etl:
   Database Connection Information
 Database server        = DB2/LINUXX8664 12.1.0.0
 SQL authorization ID   = SVC_ETL
 Local database alias   = LABDB
```

**Interpretation:**
- `SQL30082N rc=24` (`USERNAME AND/OR PASSWORD INVALID`) occurred even with the right initial password because Linux flagged `password must be changed` (`chage -l`), causing PAM to reject non-interactive authentication.
- Clearing the forced-change flag and setting a valid password resolved authentication immediately.

---

## 7. Diagnose Problems

### Issue 1: `SQL30082N rc=15` (`PROCESSING FAILURE`) Due to PAM or `db2ckpw` Permissions
- **Symptom:** Every remote connection fails with `SQL30082N Security processing failed with reason "15" ("PROCESSING FAILURE"). SQLSTATE=08001`.
- **Evidence Collection:**
  ```bash
  db2diag -H 1h -g sqlcode:=-30082
  ls -l ~/sqllib/security/db2ckpw
  tail -n 30 /var/log/secure
  ```
- **Diagnostic Signature:** `/var/log/secure` reports PAM failure for `db2`, or `db2ckpw` lacks `setuid` root ownership (`-r-s--x--x root`).
- **Root Cause:** Non-root permission tampering on `sqllib/security/db2ckpw` (or missing `/etc/pam.d/db2` config) prevents `db2sysc` from verifying `/etc/shadow` hashes.
- **Safe Correction:**
  1. As `root`, repair instance security permissions using `db2iupdt` (do not guess `chmod` flags manually):
     ```bash
     /opt/ibm/db2/V12.1/instance/db2iupdt db2inst1
     ```
  2. Verify `/etc/pam.d/db2` references valid PAM stacks (`password-auth` / `system-auth`).
- **Recheck:** Retest `db2 "CONNECT TO LABDB USER svc_etl"`.
- **Unsafe Fix to Avoid:** Never make `/etc/shadow` world-readable (`chmod 644 /etc/shadow`) to work around PAM failures.

### Issue 2: `SQL30082N rc=17` (`UNSUPPORTED FUNCTION`) from Client/Server Auth Mismatch
- **Symptom:** Older client or misconfigured driver fails with `SQL30082N ... reason "17" ("UNSUPPORTED FUNCTION")`.
- **Evidence Collection:**
  ```bash
  db2 "GET DBM CFG" | grep -iE "AUTHENTICATION|CLNT_PW_PLUGIN"
  ```
- **Diagnostic Signature:** Server enforces `KERBEROS` or `TOKEN`, while client attempts standard password auth (or client `AUTHENTICATION` in local catalog mismatches server `AUTHENTICATION`).
- **Root Cause:** Client driver security mechanism does not match server `DBM CFG AUTHENTICATION`.
- **Safe Correction:**
  1. Align client connection string / catalog authentication type (`SECURITY=KERBEROS` or `AUTHENTICATION SERVER_ENCRYPT`) with the server's `DBM CFG`.
  2. If transitioning to TLS, keep `AUTHENTICATION SERVER_ENCRYPT` or `SERVER` inside TLS as documented by IBM.
- **Recheck:** Reconnect and inspect `MON_GET_CONNECTION` for `CLIENT_AUTH_TYPE`.
- **Unsafe Fix to Avoid:** Do not downgrade the entire server to `AUTHENTICATION CLIENT` to silence driver mismatches.

---

## 8. Practice

### Guided Lab: Verify Authentication Mode, OS Identity, and Group Resolution

#### Lab Objectives:
1. Inspect `DBM CFG` authentication parameters with `SHOW DETAIL`.
2. Verify OS group mapping for a database user via `AUTH_LIST_GROUPS_FOR_AUTHID`.
3. Safely simulate and diagnose a `SQL30082N` failure using a locked test OS user.

#### Step-by-Step Procedure:
```bash
# 1. Inspect DBM CFG authentication configuration
db2 "GET DBM CFG SHOW DETAIL" | grep -iE "AUTHENTICATION|SYSADM_GROUP|GROUP_PLUGIN"

# 2. As root, create a temporary OS user with no DB privileges
sudo useradd -m lab_auth_test
sudo passwd lab_auth_test

# 3. Test authentication against LABDB (should connect if PUBLIC has CONNECT, or fail with SQL1060N if revoked)
db2 "CONNECT TO LABDB USER lab_auth_test"
db2 "SELECT * FROM TABLE(SYSPROC.AUTH_LIST_GROUPS_FOR_AUTHID('LAB_AUTH_TEST'))"
db2 "CONNECT RESET"

# 4. Safe Failure Drill: Lock the OS account and observe SQL30082N
sudo usermod -L lab_auth_test
db2 "CONNECT TO LABDB USER lab_auth_test"
# Expect SQL30082N!

# 5. Cleanup
sudo userdel -r lab_auth_test
```

**Expected Result:** Active user authenticates and resolves groups; locked OS account immediately triggers `SQL30082N`.

**Explanation:** Locking `lab_auth_test` via `usermod -L` simulates an expired or locked OS/PAM account without modifying Db2 configuration; `db2ckpw` / PAM rejects the credential handshake at Layer 3 (`SQL30082N`) even when the password string is valid.

---

## 9. Check Understanding

1. **Does Db2 LUW store user passwords inside its system catalog tables? How does it authenticate users by default?**  
   *Answer:* No. Db2 LUW delegates user authentication to external security plugins. By default on Linux, Db2 uses the OS authentication plugin (`ibmosauth`/`db2ckpw`) via PAM, validating credentials and account expiration against Linux OS or integrated directory (LDAP/SSSD) accounts.

2. **Why is `AUTHENTICATION = SERVER` dangerous over plain TCP/IP port 50000, and when is it acceptable?**  
   *Answer:* `SERVER` transmits usernames and passwords in cleartext over the network, exposing them to packet sniffing. It is acceptable **only** when all network connections are wrapped inside an encrypted TLS (`SSL_SVCENAME`) tunnel; otherwise use `SERVER_ENCRYPT`, `KERBEROS`, or `TOKEN`.

3. **If you update `AUTHENTICATION` in `DBM CFG`, why does a connected test immediately after still behave under the old setting?**  
   *Answer:* `AUTHENTICATION` is a **deferred** instance-level parameter. Security plugins are loaded into `db2sysc` shared memory only at `db2start`, so you must run `db2stop` and `db2start` for the new setting to take effect.

---

## 10. Look It Up Later

### Authentication Quick Reference:
- [ ] Check auth config: `db2 "GET DBM CFG SHOW DETAIL" | grep -iE "AUTH|PLUGIN|GROUP"`.
- [ ] Update auth mode: `db2 "UPDATE DBM CFG USING AUTHENTICATION SERVER_ENCRYPT"` (requires `db2stop` / `db2start`).
- [ ] Check resolved user groups: `SELECT * FROM TABLE(SYSPROC.AUTH_LIST_GROUPS_FOR_AUTHID('<USER>'))`.
- [ ] Explain security error: `db2 "? SQL30082N"`.
- [ ] Check `db2diag.log` for auth failures: `db2diag -H 1h -g sqlcode:=-30082`.

### Related Lessons:
- [A-02: Linux Identity, Permissions, and Limits](../01-host-linux-readiness/A-02-linux-identity-permissions-limits.md)
- [D-02: Authorities, Privileges, Roles, and Effective Access](D-02-authorities-privileges-roles-effective-access.md)
- [D-04: TLS, Certificates, Keystores, and Native Encryption](D-04-tls-certificates-keystores-native-backup-encryption.md)
- [D-06: Layer-by-Layer Security and Connectivity Diagnosis](D-06-layered-security-connectivity-diagnosis.md)

### Authoritative References:
- [IBM Documentation: authentication — Authentication type configuration parameter](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-authentication-type-configuration-parameter)
- [IBM Documentation: Authorization, privileges, and object ownership](https://www.ibm.com/docs/en/db2/12.1?topic=ownership-authorization-privileges-object)
- [IBM Documentation: db2diag — db2diag logs analysis tool](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2diag-logs-analysis-tool)
