# D-04: TLS, Certificates, Keystores, Native Database Encryption, and Backup Encryption

```
Lesson ID: D-04
Domain: 04-security-connectivity
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: GSKit (`gsk8capicmd_64` in Db2 12.1.0–12.1.4; `gsk9certutil` in Db2 12.1.5+ with IBM GSKit 9) for CMS (`.kdb`/`.sth`) and PKCS#12 (`.p12`) keystores; TLS 1.2/1.3; KMIP centralized key managers.
  - AIX / Windows: Identical GSKit CLI (`gsk8capicmd_64` / `gsk9certutil` in 12.1.5+) and DBM/DB CFG SSL_* / KEYSTORE_* parameters.
  - DPF / pureScale: All partitions/members must share or maintain synchronized keystores (PKCS#12 or KMIP) and TLS server certificates.
Required Authority: SYSADM (TLS DBM CFG & keystore creation); SECADM (master key rotation via ADMIN_ROTATE_MASTER_KEY); OS db2inst1.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Protect data in transit using TLS 1.2/1.3 (`SSL_SVCENAME`, GSKit keystores) and protect data at rest using **Db2 Native Database Encryption** (`CREATE DATABASE ... ENCRYPT`) and **Encrypted Backups** (`BACKUP DATABASE ... ENCRYPT`), including secure master-key custody and rotation.

**When to use:** Hardening client/server and HADR connections against eavesdropping, satisfying PCI-DSS/HIPAA/GDPR encryption-at-rest compliance, rotating master keys, or troubleshooting `SQL5043N` / `SQL1728N` keystore errors.

**Safest first step:** Separate **data-in-transit TLS** (`SSL_SVR_KEYDB` in `DBM CFG`) from **data-at-rest Native Encryption** (`KEYSTORE_LOCATION` in `DBM CFG`), and **always back up your `.p12` keystore and `.sth` stash files offline** before encrypting any database.

---

## 2. Learn the Concept

### Two Independent Encryption Architectures: TLS vs. Native Encryption

A common beginner mistake is confusing TLS (wire encryption) with Native Encryption (disk encryption). They use separate parameters, separate key lifecycles, and solve different threat models—though both use IBM Global Security Kit (`gsk8capicmd_64` in Db2 12.1.0–12.1.4; starting in Db2 12.1.5, IBM GSKit 9 replaces `gsk8capicmd` with `gsk9certutil`).

```mermaid
flowchart TD
    subgraph Transit["Data in Transit: TLS 1.2 / 1.3"]
        Client["Client (SSL_CLNT_KEYDB / Truststore)"]
        SSLPort["Db2 TLS Listener (SSL_SVCENAME = 50443)"]
        TLSKeydb["Server Keystore (.p12 or .kdb + .sth)\nDBM CFG: SSL_SVR_KEYDB"]
        Client <-->|"Encrypted TLS Handshake"| SSLPort
        SSLPort --- TLSKeydb
    end

    subgraph Rest["Data at Rest: Native DB & Backup Encryption"]
        Keystore["Encryption Keystore (.p12 or KMIP)\nDBM CFG: KEYSTORE_LOCATION"]
        MasterKey["Master Key (MK Label in Keystore)"]
        DEK["Data Encryption Key (DEK inside DB/Backup)"]
        Disk[("Encrypted Tablespaces, Logs & Backups")]
        Keystore -->|"Unwraps"| MasterKey
        MasterKey -->|"Protects"| DEK
        DEK -->|"AES-256 Encrypts"| Disk
    end
```

### Critical Architectural Concepts:
1. **TLS (Data in Transit):**
   - Configured via `DBM CFG`: `SSL_SVCENAME` (e.g. `50443`), `SSL_SVR_KEYDB`, `SSL_SVR_STASH` (or `SSL_SVR_KEYDB` `.p12` + `SSL_SVR_STASH`), `SSL_SVR_LABEL`, `SSL_VERSIONS` (`TLSV12,TLSV13`), and `DB2COMM=SSL` (or `TCPIP,SSL` during migration).
   - Clients validate the server's CA certificate (self-signed or Enterprise CA) using `SSL_CLNT_KEYDB` or Java truststore (`sslConnection=true`).
2. **Native Database Encryption (Data at Rest):**
   - Uses a two-tier key hierarchy: the **Master Key (MK)** sits outside the database in a PKCS#12 (`.p12`) local keystore or enterprise KMIP server; the **Data Encryption Key (DEK)** sits encrypted inside the database/backup image and encrypts all tablespaces and transaction logs using AES-256.
   - **Important:** Native encryption is chosen at `CREATE DATABASE ... ENCRYPT` or via `RESTORE DATABASE ... ENCRYPT`. You cannot encrypt an existing unencrypted database in place without backup/restore!
   - **Key Custody Warning:** If you lose the `.p12` keystore (and have no backup of it), **every encrypted database and encrypted backup protected by its Master Key is permanently unrecoverable!**

---

## 3. Choose an Approach

| Control Area | Recommended Production Option | Lab / Dev Option | Critical Warning |
|---|---|---|---|
| **TLS Protocol** | `SSL_VERSIONS=TLSV12,TLSV13` | `TLSV12` | Never allow TLS 1.0/1.1 or SSLv3 |
| **TLS Certificates** | Enterprise CA-signed cert in `.p12` | Self-signed cert (`gsk8capicmd_64`) | Always verify SAN (`subjectAltName`) matches hostname/VIP |
| **Native Keystore** | Centralized **KMIP** KMS (or backed-up `.p12`) | Local PKCS#12 (`.p12`) + `.sth` | Back up `.p12` & `.sth` to secure off-host vault on every MK rotation |
| **Dual Listener** | `DB2COMM=SSL` (TLS only) | `DB2COMM=TCPIP,SSL` (migration window) | Disable plain `TCPIP` once all clients migrate to TLS |

---

## 4. Understand the Lifecycle

### TLS Activation Lifecycle
```
Create .p12/.kdb keystore + stash -> Generate CSR / Import CA & Signed Cert ->
Set DBM CFG (SSL_SVCENAME, SSL_SVR_KEYDB, SSL_SVR_STASH, SSL_SVR_LABEL, SSL_VERSIONS) ->
Set db2set DB2COMM=TCPIP,SSL -> db2stop / db2start -> Verify with openssl s_client
```

### Native Encryption Lifecycle
```
Create PKCS#12 keystore (.p12 + .sth) -> Set KEYSTORE_TYPE=PKCS12 & KEYSTORE_LOCATION ->
db2stop / db2start -> CREATE DATABASE ENCDB ENCRYPT -> Backup keystore immediately ->
Periodic Master Key rotation (CALL SYSPROC.ADMIN_ROTATE_MASTER_KEY(NULL)) -> Re-backup keystore
```

---

## 5. Do the Work

### Branch 1: Configure TLS 1.2/1.3 Listener with GSKit PKCS#12 Keystore
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM`

#### Step 1: Precheck GSKit Binary & TLS Ports
```bash
# Verify GSKit tool (gsk8capicmd_64 on Db2 12.1.0-12.1.4; gsk9certutil starting in Db2 12.1.5 / GSKit 9)
which gsk8capicmd_64 gsk9certutil 2>/dev/null
ss -tulpn | grep 50443 || echo "Port 50443 available"
```

#### Step 2: Scoped Execution — Create Keystore, Self-Signed/CA Cert & Enable TLS
```bash
# 1. Create dedicated secure directory
mkdir -p /home/db2inst1/keystore
chmod 700 /home/db2inst1/keystore

# 2. Create PKCS#12 keystore with stash (replace interactive prompt cleanly)
gsk8capicmd_64 -keydb -create -db /home/db2inst1/keystore/db2_tls.p12 -type pkcs12 -stash -pw "<strong_keystore_pw>"

# 3. For lab: create self-signed cert (for prod: generate -certreq, sign via CA, and -cert -receive)
gsk8capicmd_64 -cert -create -db /home/db2inst1/keystore/db2_tls.p12 -stashed \
  -label "db2_tls_srv" -dn "CN=db2node01.example.com,O=Example,C=US" -size 2048 -sigalg SHA256WithRSA -expire 365

# 4. Extract public cert to distribute to clients
gsk8capicmd_64 -cert -extract -db /home/db2inst1/keystore/db2_tls.p12 -stashed \
  -label "db2_tls_srv" -target /home/db2inst1/keystore/db2_tls_pub.arm -format ascii

# 5. Lock permissions
chmod 600 /home/db2inst1/keystore/db2_tls.*

# 6. Configure Db2 DBM CFG and registry
db2 "UPDATE DBM CFG USING SSL_SVR_KEYDB /home/db2inst1/keystore/db2_tls.p12"
db2 "UPDATE DBM CFG USING SSL_SVR_STASH /home/db2inst1/keystore/db2_tls.sth"
db2 "UPDATE DBM CFG USING SSL_SVR_LABEL db2_tls_srv"
db2 "UPDATE DBM CFG USING SSL_SVCENAME 50443"
db2 "UPDATE DBM CFG USING SSL_VERSIONS TLSV12,TLSV13"
db2set DB2COMM=TCPIP,SSL

# 7. Restart instance to bind TLS port
db2stop
db2start
```

#### Step 3: Postcheck Verification — Probe TLS Handshake
```bash
ss -tulpn | grep 50443
openssl s_client -connect 127.0.0.1:50443 -tls1_2 </dev/null
```
*Expected Output:* `openssl s_client` shows `Verify return code` and `Protocol : TLSv1.2` (or `TLSv1.3`).

---

### Branch 2: Configure Native Database Encryption, Master Key Rotation & Encrypted Backup
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1` (`SYSADM`) / `SECADM`  
*Required Authority:* `SYSADM` (keystore & `CREATE DB`); `SECADM` (`ADMIN_ROTATE_MASTER_KEY`)

#### Step 1: Precheck Existing Keystore Settings & Directory
```bash
db2 "GET DBM CFG" | grep -iE "KEYSTORE_TYPE|KEYSTORE_LOCATION"
mkdir -p /home/db2inst1/keystore && chmod 700 /home/db2inst1/keystore
```

#### Step 2: Create Encryption Keystore and Enable Instance Keystore Config
```bash
# 1. Create dedicated keystore for data-at-rest master keys
gsk8capicmd_64 -keydb -create -db /home/db2inst1/keystore/db2_enc.p12 -type pkcs12 -stash -pw "<strong_enc_pw>"
chmod 600 /home/db2inst1/keystore/db2_enc.*

# 2. Configure DBM CFG
db2 "UPDATE DBM CFG USING KEYSTORE_TYPE PKCS12"
db2 "UPDATE DBM CFG USING KEYSTORE_LOCATION /home/db2inst1/keystore/db2_enc.p12"
db2stop && db2start
```

#### Step 3: Create Encrypted Database, Rotate Key & Run Encrypted Backup
```bash
# 1. Create encrypted database (automatically generates Master Key in db2_enc.p12)
db2 "CREATE DATABASE ENCDB ENCRYPT"

# 2. Verify encryption status via SQL
db2 "CONNECT TO ENCDB"
db2 "SELECT OBJECT_NAME, OBJECT_TYPE, ALGORITHM, KEY_LENGTH, MASTER_KEY_LABEL \
     FROM TABLE(SYSPROC.ADMIN_GET_ENCRYPTION_INFO())"

# 3. Rotate Master Key (requires SECADM)
db2 "CALL SYSPROC.ADMIN_ROTATE_MASTER_KEY(NULL)"

# 4. Run an explicitly encrypted backup (or inherits DB encryption)
db2 "BACKUP DATABASE ENCDB TO /db2bkp ENCRYPT"
```

#### Step 4: Rollback / Escalation Boundary
- If TLS fails to start (`SQL5043N`), remove `SSL` from `db2set DB2COMM=TCPIP` and restart so plain TCP/IP stays available while fixing certificates.
- **Never** delete `db2_enc.p12` to "reset" an encrypted database; restore the `.p12` from vault backup if damaged.

---

## 6. Worked Example

### Realistic Scenario: Verifying Encrypted Database Master Key & Rotation
After creating `ENCDB`, the security auditor requires proof of AES-256 encryption and a documented master key rotation.

```bash
[db2inst1@db2node01 ~]$ db2 "CONNECT TO ENCDB"
[db2inst1@db2node01 ~]$ db2 "SELECT OBJECT_TYPE, ALGORITHM, KEY_LENGTH, SUBSTR(MASTER_KEY_LABEL,1,36) AS MK_LABEL FROM TABLE(SYSPROC.ADMIN_GET_ENCRYPTION_INFO())"

OBJECT_TYPE          ALGORITHM        KEY_LENGTH  MK_LABEL
-------------------- ---------------- ----------- ------------------------------------
DATABASE             AES                      256 DB2_SYSGEN_db2inst1_ENCDB_2026-12-10

[db2inst1@db2node01 ~]$ db2 "CALL SYSPROC.ADMIN_ROTATE_MASTER_KEY(NULL)"

  Value of output parameters
  --------------------------
  Parameter Name  : NEW_MASTER_KEY_LABEL
  Parameter Value : DB2_SYSGEN_db2inst1_ENCDB_2026-12-10-16.05.11

  Return Status = 0

# Verify new label inside PKCS#12 keystore:
[db2inst1@db2node01 ~]$ gsk8capicmd_64 -cert -list -db /home/db2inst1/keystore/db2_enc.p12 -stashed
Certificates found
* default, - personal, ! trusted, # secret key
#       DB2_SYSGEN_db2inst1_ENCDB_2026-12-10
#       DB2_SYSGEN_db2inst1_ENCDB_2026-12-10-16.05.11
```

**Interpretation:**
- `ADMIN_GET_ENCRYPTION_INFO()` confirmed `AES` `256`-bit encryption on the database.
- `ADMIN_ROTATE_MASTER_KEY(NULL)` re-wrapped the internal DEK under a newly generated master key without re-encrypting the entire database or requiring downtime!
- Both old and new master key labels remain in `db2_enc.p12` (so older backups can still be restored!).

---

## 7. Diagnose Problems

### Issue 1: `SQL5043N` Support for TLS Communication Protocol Failed to Start
- **Symptom:** `db2start` starts the engine with warning `SQL5043N Support for one or more communications protocols failed to start successfully. However, core database manager functionality started successfully.` Clients cannot reach port 50443.
- **Evidence Collection:**
  ```bash
  db2diag -H 30m -g sqlcode:=-5043
  gsk8capicmd_64 -cert -details -db /home/db2inst1/keystore/db2_tls.p12 -stashed -label db2_tls_srv
  ```
- **Diagnostic Signature:** `db2diag.log` shows GSKit error (e.g. `GSK_ERROR_BAD_KEYFILE_PASSWORD`, `GSK_KEY_LABEL_NOT_FOUND`, or `certificate expired`).
- **Root Cause:** Wrong `SSL_SVR_LABEL` spelling, expired certificate, missing `.sth` stash file, or `SSL_SVCENAME` port already bound by another process.
- **Safe Correction:**
  1. Verify exact label name with `gsk8capicmd_64 -cert -list -db ... -stashed`.
  2. Check ownership (`db2inst1:db2iadm1`) and permissions (`600`) on `.p12` and `.sth`.
  3. Update `SSL_SVR_LABEL` or recreate stash (`gsk8capicmd_64 -keydb -stashpw`), then `db2stop && db2start`.
- **Recheck:** Run `ss -tulpn | grep 50443` and `openssl s_client -connect 127.0.0.1:50443`.
- **Unsafe Fix to Avoid:** Do not disable TLS permanently in production to bypass `SQL5043N`.

### Issue 2: `SQL1728N` / `SQL1729N` Keystore Inaccessible During `ACTIVATE DB` or `RESTORE`
- **Symptom:** Connecting or activating `ENCDB` fails with `SQL1728N The keystore cannot be accessed` or `SQL1729N`.
- **Evidence Collection:**
  ```bash
  db2 "GET DBM CFG" | grep -i KEYSTORE
  ls -la /home/db2inst1/keystore/
  ```
- **Diagnostic Signature:** `db2_enc.sth` is missing, unreadable by `db2inst1`, or a restored backup requires a Master Key label absent from the target host's `.p12` keystore.
- **Root Cause:** Attempting to restore an encrypted backup onto another host without copying/merging the source `.p12` keystore, or missing stash file.
- **Safe Correction:**
  1. Restore the `.p12` and `.sth` files from the secure vault, or import the source Master Key into the target `.p12` via `gsk8capicmd_64 -secretkey -import` (or `RESTORE ... ENCRYPT` using the target keystore).
  2. Verify `KEYSTORE_LOCATION` points to the exact path and permissions are `600` owned by `db2inst1`.
- **Recheck:** Run `db2 "ACTIVATE DATABASE ENCDB"` and query `ADMIN_GET_ENCRYPTION_INFO()`.
- **Unsafe Fix to Avoid:** Never delete old master keys from the `.p12` keystore after rotation if historical encrypted backups still depend on them!

---

## 8. Practice

### Guided Lab: Create PKCS#12 Keystores, Verify TLS Handshake, and Inspect Encryption Info

#### Lab Objectives:
1. Create a GSKit PKCS#12 keystore and stash file with strict permissions.
2. Extract and verify certificate validity dates with `gsk8capicmd_64`.
3. Create an encrypted test database (if disk space permits) and verify `ADMIN_GET_ENCRYPTION_INFO()`.

#### Step-by-Step Procedure:
```bash
# 1. Create isolated lab keystore directory
mkdir -p /tmp/lab_ks && chmod 700 /tmp/lab_ks

# 2. Create PKCS#12 keystore + self-signed cert
gsk8capicmd_64 -keydb -create -db /tmp/lab_ks/test.p12 -type pkcs12 -stash -pw "LabTestOnly_ChangeMe!"
gsk8capicmd_64 -cert -create -db /tmp/lab_ks/test.p12 -stashed -label "lab_cert" \
  -dn "CN=localhost,O=Lab,C=US" -size 2048 -sigalg SHA256WithRSA -expire 30

# 3. Verify certificate details and stash access
gsk8capicmd_64 -cert -details -db /tmp/lab_ks/test.p12 -stashed -label "lab_cert"

# 4. Safe Failure Drill: Move stash file aside and verify keystore access fails
mv /tmp/lab_ks/test.sth /tmp/lab_ks/test.sth.bak
gsk8capicmd_64 -cert -list -db /tmp/lab_ks/test.p12 -stashed
# Expect error accessing stashed password!

# 5. Cleanup / Reset: Restore stash and remove temporary lab keystore directory
mv /tmp/lab_ks/test.sth.bak /tmp/lab_ks/test.sth
gsk8capicmd_64 -cert -list -db /tmp/lab_ks/test.p12 -stashed
rm -rf /tmp/lab_ks
```

**Expected Result:** Certificate lists cleanly with stash present, fails predictably when stash is missing, and cleans up safely.

**Explanation:** Stashed GSKit operations (`-stashed`) rely on the matching `.sth` file alongside the `.p12` keystore; removing or misplacing `.sth` (or breaking permissions) immediately prevents Db2 from opening the keystore at `db2start` or `ACTIVATE DATABASE`.

---

## 9. Check Understanding

1. **If you rotate the Master Key via `CALL SYSPROC.ADMIN_ROTATE_MASTER_KEY(NULL)`, why must you keep the *previous* master key inside the `.p12` keystore?**  
   *Answer:* Rotating the Master Key re-encrypts only the database's live Data Encryption Key (DEK). Previously taken **offline/online encrypted backups** still have their DEKs wrapped by the *old* Master Key. Deleting the old Master Key from the keystore renders historical backups unrestorable!

2. **What is the difference between `SSL_SVR_KEYDB` and `KEYSTORE_LOCATION` in `DBM CFG`?**  
   *Answer:* `SSL_SVR_KEYDB` defines the keystore holding X.509 certificates for **TLS network encryption (data in transit)**. `KEYSTORE_LOCATION` defines the keystore holding secret Master Keys for **Db2 Native Database & Backup Encryption (data at rest)**.

3. **Can you enable Native Database Encryption on an existing unencrypted database using a single `ALTER DATABASE` command?**  
   *Answer:* No. You cannot convert an unencrypted database to Native Encryption in place. You must either create a new database with `CREATE DATABASE ... ENCRYPT` and move data logically, or take a full backup and execute `RESTORE DATABASE ... ENCRYPT` into an encrypted database target.

---

## 10. Look It Up Later

### TLS & Encryption Quick Reference:
- [ ] Create PKCS#12 keystore: `gsk8capicmd_64 -keydb -create -db <file.p12> -type pkcs12 -stash`.
- [ ] List certs/keys: `gsk8capicmd_64 -cert -list -db <file.p12> -stashed`.
- [ ] TLS `DBM CFG`: `SSL_SVCENAME`, `SSL_SVR_KEYDB`, `SSL_SVR_STASH`, `SSL_SVR_LABEL`, `SSL_VERSIONS=TLSV12,TLSV13`, `db2set DB2COMM=TCPIP,SSL`.
- [ ] Encryption `DBM CFG`: `KEYSTORE_TYPE=PKCS12`, `KEYSTORE_LOCATION=<file.p12>`.
- [ ] Create encrypted DB: `CREATE DATABASE <db> ENCRYPT`.
- [ ] Verify encryption: `SELECT * FROM TABLE(SYSPROC.ADMIN_GET_ENCRYPTION_INFO())`.
- [ ] Rotate master key: `CALL SYSPROC.ADMIN_ROTATE_MASTER_KEY(NULL)`.

### Related Lessons:
- [D-01: Authentication, OS Identity, and Security Plugins](D-01-authentication-os-identity-security-plugins.md)
- [D-06: Layer-by-Layer Security and Connectivity Diagnosis](D-06-layered-security-connectivity-diagnosis.md)
- [F-02: RPO/RTO, Backup Design, Encryption, and Rehearsal](../06-logging-backup-recovery/F-02-rpo-rto-backup-design-retention-rehearsal.md)

### Authoritative References:
- [IBM Documentation: Configuring TLS support in Db2 servers](https://www.ibm.com/docs/en/db2/12.1?topic=server-configuring-tls-support-db2)
- [IBM Documentation: Overview of Db2 native encryption](https://www.ibm.com/docs/en/db2/12.1?topic=encryption-overview-db2-native)
