# D-02: Authorities, Privileges, Roles, Groups, Ownership, and Effective Access

```
Lesson ID: D-02
Domain: 04-security-connectivity
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical SQL authorization model, separation of duties (SYSADM vs SECADM), roles, and SYSCAT.*AUTH views.
  - DPF / pureScale: Database authorities and roles reside in catalogs and propagate uniformly across all partitions/members.
Required Authority: SECADM (to grant/revoke DBADM, DATAACCESS, ACCESSCTRL, WLMADM, SQLADM, EXPLAIN, and manage ROLES); SYSADM (for instance-level groups).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Design and enforce least-privilege access in Db2 12.1 using instance authorities (`SYSADM`, `SYSCTRL`, `SYSMAINT`, `SYSMON`), separated database authorities (`SECADM`, `DBADM`, `DATAACCESS`, `ACCESSCTRL`, `SQLADM`, `WLMADM`, `EXPLAIN`), roles (`CREATE ROLE`), object privileges, and effective-access inspection functions (`AUTH_LIST_AUTHORITIES_FOR_AUTHID`).

**When to use:** Onboarding application service accounts, auditing who can read sensitive tables, implementing separation of duties so infrastructure DBAs cannot read business data, or resolving `SQL0551N` / `SQL0552N` permission denials.

**Safest first step:** Inspect effective authorities and object privileges for an authID using `SELECT * FROM TABLE(SYSPROC.AUTH_LIST_AUTHORITIES_FOR_AUTHID('<USER>', 'U'))` before granting broad privileges.

---

## 2. Learn the Concept

### Separation of Duties & The Authority Hierarchy

Since Db2 9.7 and continuing in Db2 12.1, **System Administration (`SYSADM`) is strictly separated from Security Administration (`SECADM`) and Data Access (`DATAACCESS`)**. An instance owner (`db2inst1`) can start/stop the engine and take backups, but **cannot read user tables or grant security authorities** unless explicitly granted `DATAACCESS` / `SECADM`.

```mermaid
flowchart TD
    subgraph InstanceAuth["Instance Authorities (DBM CFG Groups)"]
        SYSADM["SYSADM (db2iadm1)\nStart/Stop, DBM CFG, Create/Drop DB\n(NO implicit DATAACCESS!)"]
        SYSCTRL["SYSCTRL\nBackup/Restore, Create/Drop DB"]
        SYSMAINT["SYSMAINT\nBackup, RUNSTATS, REORG, HADR"]
        SYSMON["SYSMON\nRead-Only Monitoring (MON_GET_*)"]
    end

    subgraph SecurityAuth["Database Security Authority"]
        SECADM["SECADM\nGrants DBADM, DATAACCESS, ACCESSCTRL\nManages ROLES, AUDIT, RCAC, LBAC\n(Cannot read user tables by itself!)"]
    end

    subgraph DBAuth["Database Operational Authorities"]
        DBADM["DBADM (Admin DB Objects, CFG)"]
        DATAACCESS["DATAACCESS (Read/Write All User Tables)"]
        ACCESSCTRL["ACCESSCTRL (Grant/Revoke Object Privs)"]
        SQLADM["SQLADM (EXPLAIN, RUNSTATS, Event Mons)"]
    end

    SYSADM -.->|"Does NOT imply"| SECADM
    SYSADM -.->|"Does NOT imply"| DATAACCESS
    SECADM -->|"Grants/Revokes"| DBADM
    SECADM -->|"Grants/Revokes"| DATAACCESS
    SECADM -->|"Grants/Revokes"| ACCESSCTRL
    SECADM -->|"Grants/Revokes"| SQLADM
```

### Key Architectural Concepts:
1. **Creator Privilege (`SECADM` at `CREATE DATABASE`):** Whoever executes `CREATE DATABASE` initially receives `SECADM`, `DBADM`, `DATAACCESS`, and `ACCESSCTRL`. In secure enterprises, `SECADM` is transferred to a dedicated security officer role/group, and `DATAACCESS` is revoked from `db2inst1`!
2. **Roles (`CREATE ROLE`):** A Role is a database-internal grouping of privileges and authorities. Unlike OS groups (which require OS admin tickets), DBAs/Security Officers manage Roles directly via SQL (`CREATE ROLE`, `GRANT ROLE ... TO USER`), and Roles do not require disconnecting/reconnecting to evaluate hierarchical role memberships cleanly.
3. **`PUBLIC` Risk:** By default, `CREATE DATABASE` grants `CONNECT`, `IMPLICIT_SCHEMA`, `CREATETAB`, and `BINDADD` to `PUBLIC`. Production hardening requires revoking unnecessary `PUBLIC` grants (`REVOKE CREATETAB, BINDADD, IMPLICIT_SCHEMA ON DATABASE FROM PUBLIC`).

---

## 3. Choose an Approach

| Privilege Container | Managed By | Best Suited For | Avoid When |
|---|---|---|---|
| **Database Roles (`CREATE ROLE`)** | `SECADM` inside Db2 | Application read-only/read-write tiers, DBA duty roles | Instance-level `DBM CFG` tasks (use OS groups for `SYSADM`) |
| **OS Groups (`GRANT ... TO GROUP`)** | Linux/LDAP Admin | Enterprise AD group mapping (`DB2IADM1`, `APP_USERS`) | Fine-grained object-level changes needing rapid SQL agility |
| **Direct User Grants (`GRANT ... TO USER`)** | `ACCESSCTRL` / Owner | Single dedicated service account (`svc_app`) | Human user lists (creates unmaintainable privilege sprawl) |
| **`DATAACCESS` Authority** | `SECADM` | Emergency break-glass or ETL superuser | Standard users, monitoring IDs (use `SYSMON` + `SQLADM`) |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Hardening Database Defaults ]
   - Revoke broad PUBLIC rights (CREATETAB, BINDADD, IMPLICIT_SCHEMA).
   - Separate SECADM from operational DBAs if compliance requires.
         │
         ▼
[ Phase 2: Role Creation & Privilege Assignment ]
   - SECADM creates roles: CREATE ROLE role_app_ro, role_app_rw.
   - ACCESSCTRL / Owner grants schema/table privs to role_app_ro.
         │
         ▼
[ Phase 3: Role Membership & Verification ]
   - SECADM grants role to user or OS group: GRANT ROLE role_app_ro TO USER svc_report.
   - Verify via SYSPROC.AUTH_LIST_AUTHORITIES_FOR_AUTHID and SYSCAT.TABAUTH.
         │
         ▼
[ Phase 4: Audit & Revocation ]
   - Review SYSCAT.ROLEAUTH and SYSCAT.DBAUTH quarterly.
   - Revoke immediately on offboarding: REVOKE ROLE role_app_ro FROM USER svc_report.
```

---

## 5. Do the Work

### Branch 1: Create Roles, Enforce Least Privilege, and Verify Effective Access
*Target:* Db2 CLP on `LABDB`  
*Identity:* User holding `SECADM` and `ACCESSCTRL` (e.g., `db2inst1` in initial lab setup)  
*Required Authority:* `SECADM` (roles/DB authorities); `ACCESSCTRL` or table `CONTROL` (object privileges)

#### Step 1: Precheck Current Authorities and `PUBLIC` Grants
```bash
# Inspect current database-level authorities
db2 "SELECT GRANTEE, GRANTEETYPE, DBADMAUTH, SECURITYADMAUTH, DATAACCESSAUTH, ACCESSCTRLAUTH \
     FROM SYSCAT.DBAUTH"

# Check privileges granted to PUBLIC
db2 "SELECT GRANTEETYPE, CONNECTAUTH, CREATETABAUTH, BINDADDAUTH, IMPLSCHEMAAUTH \
     FROM SYSCAT.DBAUTH WHERE GRANTEE = 'PUBLIC'"
```

#### Step 2: Scoped Execution — Harden `PUBLIC` and Provision Role-Based Access
```bash
# 1. Harden PUBLIC defaults (allow only CONNECT if needed, or revoke all and grant to explicit roles)
db2 "REVOKE CREATETAB, BINDADD, IMPLICIT_SCHEMA ON DATABASE FROM PUBLIC"

# 2. Create read-only and read-write application roles
db2 "CREATE ROLE app_ro"
db2 "CREATE ROLE app_rw"

# 3. Grant granular object privileges to roles
db2 "GRANT CONNECT ON DATABASE TO ROLE app_ro"
db2 "GRANT USAGE ON WORKLOAD SYSDEFAULTUSERWORKLOAD TO ROLE app_ro"
db2 "GRANT SELECT ON TABLE app.orders TO ROLE app_ro"

db2 "GRANT ROLE app_ro TO ROLE app_rw"
db2 "GRANT INSERT, UPDATE, DELETE ON TABLE app.orders TO ROLE app_rw"

# 4. Assign role to service account
db2 "GRANT ROLE app_ro TO USER svc_report"
```

#### Step 3: Expected Result
- `REVOKE`, `CREATE ROLE`, and `GRANT` statements return `DB20000I`.
- `app_rw` inherits `SELECT` from `app_ro`, plus write privileges.

#### Step 4: Postcheck Verification — Inspect Effective Authorities & Object Privileges
```bash
# Check effective authorities for SVC_REPORT (type 'U' = user)
db2 "SELECT AUTHORITY, D_USER, D_GROUP, D_PUBLIC, ROLE_USER, ROLE_GROUP \
     FROM TABLE(SYSPROC.AUTH_LIST_AUTHORITIES_FOR_AUTHID('SVC_REPORT', 'U')) \
     WHERE D_USER != 'N' OR D_GROUP != 'N' OR D_PUBLIC != 'N' OR ROLE_USER != 'N'"

# Verify role membership and table privileges in catalogs
db2 "SELECT ROLENAME, GRANTEE, GRANTEETYPE FROM SYSCAT.ROLEAUTH WHERE ROLENAME LIKE 'APP_%'"
db2 "SELECT GRANTEE, TABSCHEMA, TABNAME, SELECTAUTH, INSERTAUTH FROM SYSCAT.TABAUTH WHERE TABSCHEMA = 'APP'"
```

#### Step 5: Rollback / Escalation Boundary
If a role grant was issued to the wrong principal:
```bash
db2 "REVOKE ROLE app_ro FROM USER svc_report"
```
*(If `WITH GRANT OPTION` was used on object privileges, revoking cascades down dependent grants where applicable. Escalate to `SECADM` if `SYSADM` needs temporary `SECADM`/`DATAACCESS` authority granted for emergency break-glass remediation.)*

---

## 6. Worked Example

### Realistic Scenario: Testing Separation of Duties (`SYSADM` vs `DATAACCESS`)
We demonstrate that an instance administrator (`db2inst1` with `SYSADM`) cannot query `app.orders` once `DATAACCESS` and `DBADM` are revoked by `SECADM`.

```bash
# 1. Dedicated security officer (sec_off holding SECADM) revokes DATAACCESS from db2inst1
[sec_off@db2node01 ~]$ db2 "CONNECT TO LABDB USER sec_off"
[sec_off@db2node01 ~]$ db2 "REVOKE DATAACCESS, DBADM ON DATABASE FROM USER db2inst1"
DB20000I  The SQL command completed successfully.

# 2. db2inst1 tries to read application table data:
[db2inst1@db2node01 ~]$ db2 "CONNECT TO LABDB"
[db2inst1@db2node01 ~]$ db2 "SELECT COUNT(*) FROM app.orders"
SQL0551N  The statement failed because the authorization ID does not have the required authorization or privilege to perform the operation.  Authorization ID: "DB2INST1".  Operation: "SELECT". Object: "APP.ORDERS".  SQLSTATE=42501

# 3. Verify db2inst1 CAN still take backups (SYSADM/SYSMAINT):
[db2inst1@db2node01 ~]$ db2 "BACKUP DATABASE LABDB ONLINE TO /db2bkp"
Backup successful. The timestamp for this backup image is : 20261210153000
```

**Interpretation:**
- Even as the Linux owner of `db2sysc`, `db2inst1` received `SQL0551N` when attempting `SELECT` on `app.orders` because `SYSADM` does not include `DATAACCESS` in Db2 12.1.
- `db2inst1` retained full operational ability to back up, restore, and tune the database.

---

## 7. Diagnose Problems

### Issue 1: `SQL0551N` / `SQL0552N` After Granting Access to an OS Group
- **Symptom:** User `jdoe` was added to Linux group `app_users` (which has `SELECT` on `app.orders`), yet `jdoe` still fails with `SQL0551N` (`Operation: "SELECT". Object: "APP.ORDERS"`).
- **Evidence Collection:**
  ```bash
  db2 "SELECT * FROM TABLE(SYSPROC.AUTH_LIST_GROUPS_FOR_AUTHID('JDOE'))"
  db2 "SELECT GRANTEE, GRANTEETYPE, SELECTAUTH FROM SYSCAT.TABAUTH WHERE TABNAME='ORDERS'"
  ```
- **Diagnostic Signature:** `AUTH_LIST_GROUPS_FOR_AUTHID` does not list `APP_USERS`, OR `SYSCAT.TABAUTH` shows `GRANTEETYPE = 'R'` (Role) instead of `'G'` (Group).
- **Root Cause:** Either the Linux/LDAP group cache (`sssd` / `nscd`) is stale, or the DBA granted privileges to a **Role** named `APP_USERS` instead of the **OS Group** `APP_USERS` (`GRANT SELECT ... TO GROUP app_users` vs `TO ROLE app_users`).
- **Safe Correction:**
  1. Refresh OS group cache (`sss_cache -E` if using SSSD).
  2. Verify whether the grantee is a Role or OS Group (`SYSCAT.ROLES` vs `GRANTEETYPE='G'`), and align the `GRANT` syntax (`TO GROUP` vs `TO ROLE`).
  3. Remember: Db2 does **not** use OS group privileges when checking static package bind ownership (`BIND`/`CREATE VIEW`) unless explicitly resolved or granted to the user/role!
- **Recheck:** Run `AUTH_LIST_GROUPS_FOR_AUTHID('JDOE')` and retest `SELECT`.
- **Unsafe Fix to Avoid:** Never grant `DBADM` or `DATAACCESS` to an application user just to bypass a missing table `SELECT` grant.

### Issue 2: `SQL0552N` When Creating Views or Running `RUNSTATS` as `DBADM`
- **Symptom:** A user holding `DBADM` fails when attempting to create a view on another schema's table (`SQL0551N`), or fails creating an audit policy (`SQL0552N`).
- **Evidence Collection:**
  ```bash
  db2 "SELECT * FROM TABLE(SYSPROC.AUTH_LIST_AUTHORITIES_FOR_AUTHID('DBA_OPS', 'U')) WHERE D_USER='Y' OR ROLE_USER='Y'"
  ```
- **Diagnostic Signature:** User holds `DBADM`, but lacks `DATAACCESS` (for selecting underlying view tables) or `SECADM` (for audit policies).
- **Root Cause:** In Db2 12.1, `DBADM` does **not** implicitly include `DATAACCESS` or `ACCESSCTRL` unless granted together, and never includes `SECADM`.
- **Safe Correction:**
  1. For audit/RCAC/security tasks, use a `SECADM` account.
  2. For `RUNSTATS`/monitoring without data reads, grant `SQLADM` (`GRANT SQLADM ON DATABASE TO USER dba_ops`).
- **Recheck:** Re-test the scoped operation with the exact required authority.
- **Unsafe Fix to Avoid:** Never share one superuser account holding all of `SYSADM + SECADM + DBADM + DATAACCESS` across multiple administrators.

---

## 8. Practice

### Guided Lab: Configure Roles, Revoke PUBLIC Defaults, and Audit Effective Access

#### Lab Objectives:
1. Create a role hierarchy (`lab_ro` -> `lab_rw`).
2. Revoke unnecessary `PUBLIC` database privileges.
3. Inspect effective authorities with `AUTH_LIST_AUTHORITIES_FOR_AUTHID`.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB
db2 "CONNECT TO LABDB"

# 2. Create test table and roles
db2 "CREATE TABLE app.sec_test (id INT NOT NULL PRIMARY KEY, val VARCHAR(20))"
db2 "INSERT INTO app.sec_test VALUES (1, 'sensitive')"
db2 "CREATE ROLE lab_ro"
db2 "CREATE ROLE lab_rw"

# 3. Grant granular privileges
db2 "GRANT SELECT ON TABLE app.sec_test TO ROLE lab_ro"
db2 "GRANT ROLE lab_ro TO ROLE lab_rw"
db2 "GRANT INSERT, UPDATE ON TABLE app.sec_test TO ROLE lab_rw"
db2 "GRANT ROLE lab_ro TO USER db2fenc1"

# 4. Inspect effective authorities and role grants
db2 "SELECT ROLENAME, GRANTEE, GRANTEETYPE FROM SYSCAT.ROLEAUTH WHERE ROLENAME LIKE 'LAB_%'"
db2 "SELECT * FROM TABLE(SYSPROC.AUTH_LIST_AUTHORITIES_FOR_AUTHID('DB2FENC1', 'U')) WHERE ROLE_USER = 'Y'"

# 5. Safe Failure Drill: Revoke SELECT from lab_ro and verify privilege removal
db2 "REVOKE SELECT ON TABLE app.sec_test FROM ROLE lab_ro"
db2 "SELECT GRANTEE, GRANTEETYPE, SELECTAUTH FROM SYSCAT.TABAUTH WHERE TABSCHEMA='APP' AND TABNAME='SEC_TEST'"
# Expect 0 rows for LAB_RO; any user relying solely on LAB_RO will now receive SQL0551N on SELECT!

# 6. Cleanup / Reset
db2 "REVOKE ROLE lab_ro FROM USER db2fenc1"
db2 "DROP ROLE lab_rw"
db2 "DROP ROLE lab_ro"
db2 "DROP TABLE app.sec_test"
db2 "CONNECT RESET"
db2 "TERMINATE"
```

**Expected Result:** Roles inherit cleanly, `SYSCAT.ROLEAUTH` displays membership, revoking `SELECT` removes the grant immediately, and cleanup leaves zero test objects.

**Explanation:** Db2 evaluates role inheritance (`lab_ro` -> `lab_rw`) and revocations dynamically in the catalog tables (`SYSCAT.ROLEAUTH`, `SYSCAT.TABAUTH`), allowing `SECADM` and `ACCESSCTRL` to enforce least-privilege access without OS group tickets.

---

## 9. Check Understanding

1. **In Db2 12.1, if `db2inst1` holds `SYSADM` authority, why can it still receive `SQL0551N` when querying a user table?**  
   *Answer:* Db2 enforces strict separation of duties between system administration (`SYSADM`), security administration (`SECADM`), and data access (`DATAACCESS`). By design, `SYSADM` allows managing the instance, backups, and memory, but grants **zero** implicit access to read or modify user table data unless `DATAACCESS` or explicit `SELECT` is granted by `SECADM`/`ACCESSCTRL`.

2. **What is the operational advantage of granting object privileges to a Database `ROLE` instead of directly to an OS `GROUP`?**  
   *Answer:* Database roles (`CREATE ROLE`) are managed entirely inside Db2 catalogs via SQL by `SECADM`, without waiting on OS/LDAP group tickets. Furthermore, privileges obtained through a `ROLE` are recognized when compiling static SQL packages, creating views, and creating MQTs—whereas OS group memberships are ignored during static DDL/bind validation.

3. **Which authority is exclusively required to create audit policies, RCAC permissions/masks, LBAC security policies, and grant `DBADM`?**  
   *Answer:* `SECADM` (Security Administrator). Even `SYSADM` and `DBADM` cannot perform these security operations.

---

## 10. Look It Up Later

### Authorization & Roles Quick Reference:
- [ ] Check effective authorities: `SELECT * FROM TABLE(SYSPROC.AUTH_LIST_AUTHORITIES_FOR_AUTHID('<ID>', 'U'))`.
- [ ] Check DB authorities: `SELECT * FROM SYSCAT.DBAUTH`.
- [ ] Check table privileges: `SELECT * FROM SYSCAT.TABAUTH WHERE TABSCHEMA='<SCHEMA>'`.
- [ ] Create role: `CREATE ROLE <role_name>`.
- [ ] Grant role: `GRANT ROLE <role_name> TO USER <user>` (or `TO GROUP <grp>`).
- [ ] Harden PUBLIC: `REVOKE CREATETAB, BINDADD, IMPLICIT_SCHEMA ON DATABASE FROM PUBLIC`.

### Related Lessons:
- [D-01: Authentication, OS Identity, and Security Plugins](D-01-authentication-os-identity-security-plugins.md)
- [D-05: Auditing, RCAC, Masks, and LBAC Controls](D-05-auditing-rcac-masks-lbac-controls.md)
- [D-06: Layer-by-Layer Security and Connectivity Diagnosis](D-06-layered-security-connectivity-diagnosis.md)

### Authoritative References:
- [IBM Documentation: Authorization, privileges, and object ownership](https://www.ibm.com/docs/en/db2/12.1?topic=ownership-authorization-privileges-object)
