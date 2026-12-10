# D-05: Auditing, RCAC, Masks, LBAC, and Sensitive-Data Controls

```
Lesson ID: D-05
Domain: 04-security-connectivity
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Identical db2audit CLI, CREATE AUDIT POLICY, RCAC (CREATE PERMISSION / CREATE MASK), and LBAC DDL.
  - DPF / pureScale: db2audit generates per-node/member logs that must be extracted/archived across members; RCAC/LBAC policies replicate across all members.
Required Authority: SYSADM (instance-level db2audit configuration); SECADM (CREATE AUDIT POLICY, RCAC PERMISSION/MASK, LBAC policies).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Implement accountability and fine-grained sensitive-data protection in Db2 12.1 using **instance/database auditing** (`db2audit` and `CREATE AUDIT POLICY`), **Row and Column Access Control (RCAC)** (`CREATE PERMISSION` and `CREATE MASK`), and **Label-Based Access Control (LBAC)**, ensuring even `DBADM` or `DATAACCESS` users only see authorized rows and masked PII unless cleared.

**When to use:** Meeting compliance mandates (PCI-DSS, HIPAA, GDPR, SOX), masking PII/SSN/credit-card columns for developers or support staff, restricting multi-tenant rows by department/region, or logging privileged DDL/security changes.

**Safest first step:** Always assign `SECADM` cleanly before enabling RCAC or LBAC, verify the current audit state via `db2audit describe`, and test RCAC masks/permissions on a non-production copy of the table before activating them on production tables.

---

## 2. Learn the Concept

### Defense-in-Depth: Auditing, RCAC, and LBAC

Traditional `GRANT SELECT ON TABLE` is all-or-nothing: if a user can read `app.employees`, they can read every row and every column (including salaries and SSNs). Db2 adds two fine-grained layers plus tamper-evident auditing:

```mermaid
flowchart TD
    Query["SQL Query: SELECT emp_id, dept, ssn FROM app.employees"]
    
    subgraph AccessEval["Engine Evaluation Order (Automatic & Unbypassable)"]
        Priv["1. Table Privilege Check (SELECT / DATAACCESS)"]
        RCAC_Row["2. RCAC Row Permission (Injects WHERE predicate, e.g. dept = SESSION_USER_DEPT)"]
        LBAC_Check["3. LBAC Security Label Check (Compares User Label vs Row Label)"]
        RCAC_Col["4. RCAC Column Mask (Rewrites column output: XXX-XX-6789 vs full SSN)"]
    end

    Audit["5. Audit Engine (CREATE AUDIT POLICY / db2audit)\nLogs EXECUTE, SECMAINT, CHECKING, OBJMAINT"]

    Query --> Priv --> RCAC_Row --> LBAC_Check --> RCAC_Col
    Query -.-> Audit
```

### Key Architectural Concepts:
1. **Auditing (`db2audit` vs `CREATE AUDIT POLICY`):**
   - **`db2audit` (Instance Level):** Captures instance-wide events (`db2start`, `SYSADM` actions, authentication failures) into binary logs in `~/sqllib/security/auditdata`. Extract readable CSV/DEL files via `db2audit archive` -> `db2audit extract delasc`.
   - **`CREATE AUDIT POLICY` (Database Level):** Managed by `SECADM` via SQL! Attaches granular policies (`CATEGORIES SECMAINT, CHECKING, EXECUTE`) to the entire database, specific tables, or specific users/roles (`AUDIT ... USING POLICY`).
2. **RCAC (Row and Column Access Control):**
   - **Row Permission (`CREATE PERMISSION`):** Filters which rows a user can read or modify. Note: When RCAC is activated on a table (`ACTIVATE ROW ACCESS CONTROL`), **default access is DENY ALL** unless a `PERMISSION` explicitly allows it!
   - **Column Mask (`CREATE MASK`):** Dynamically masks column values (`CASE WHEN VERIFY_ROLE_FOR_USER(SESSION_USER, 'HR_SEC') = 1 THEN ssn ELSE 'XXX-XX-' || RIGHT(ssn, 4) END`). Notice that **not even `DBADM` or `DATAACCESS` bypasses RCAC**, and indexes/expressions on masked columns never leak unmasked data!
3. **LBAC (Label-Based Access Control):**
   - Mandatory Access Control using `SECURITY LABEL COMPONENT` (hierarchical levels like `TopSecret > Confidential > Public`), `SECURITY POLICY`, and a `DB2SECURITYLABEL` column. Best for strict government/defense clearance models; RCAC is generally more flexible for commercial apps.

---

## 3. Choose an Approach

| Security Control | Managed By | Granularity | Best Suited For | Avoid When |
|---|---|---|---|---|
| **Database Audit Policy (`AUDIT`)** | `SECADM` | Database, Role, User, Table | Targeted compliance tracking (`SECMAINT`, failed logins, PII table reads) | Capturing `EXECUTE WITH DATA` on 100k TPS OLTP (huge disk I/O!) |
| **RCAC (`PERMISSION` / `MASK`)** | `SECADM` | SQL predicates & expressions per row/column | Multi-tenant SaaS row isolation; PII/SSN/CC masking for support/BI | Simple table-level isolation (use views or separate schemas) |
| **LBAC (`SECURITY POLICY`)** | `SECADM` | Mandatory clearance labels per row/col | Military/classified clearance hierarchies (`TopSecret` / `NeedToKnow`) | Commercial apps with complex role/attribute logic (use RCAC) |
| **Views (`CREATE VIEW`)** | Schema Owner / `DBADM` | Query projection | Non-compliance logical projections | Security boundaries (`DATAACCESS` or `DBADM` can still read base table!) |

---

## 4. Understand the Lifecycle

### RCAC Deployment Lifecycle
```
[ Phase 1: Design & Precheck ]
   - Verify SECADM authority; create target roles (e.g. HR_SEC).
   - Remember: Activating ROW ACCESS CONTROL creates an implicit DENY ALL default!
         │
         ▼
[ Phase 2: Define & Enable Rules ]
   - CREATE PERMISSION ... FOR ROWS WHERE ... ENFORCED FOR ALL ACCESS ENABLE.
   - CREATE MASK ... FOR COLUMN ssn RETURN CASE ... END ENABLE.
         │
         ▼
[ Phase 3: Activate on Table ]
   - ALTER TABLE app.employees ACTIVATE ROW ACCESS CONTROL ACTIVATE COLUMN ACCESS CONTROL.
   - Packages referencing the table are invalidated and auto-rebound with RCAC rules.
         │
         ▼
[ Phase 4: Verify & Maintain ]
   - Test SELECT as unprivileged user (masked/filtered) vs HR_SEC role (unmasked).
   - Emergency rollback: ALTER TABLE ... DEACTIVATE ROW/COLUMN ACCESS CONTROL.
```

---

## 5. Do the Work

### Branch 1: Configure Database Audit Policy & Extract `db2audit` Logs
*Target:* Db2 CLP & Linux Shell  
*Identity:* `SECADM` (SQL policy) / `db2inst1` (`db2audit` archive/extract)  
*Required Authority:* `SECADM` + `SYSADM` (for `db2audit`)

#### Step 1: Precheck Audit Buffer & Current Configuration
```bash
# Inspect current db2audit configuration and buffer size
db2audit describe
db2 "GET DBM CFG" | grep -i AUDIT_BUF_SZ
```

#### Step 2: Scoped Execution — Create Policy, Attach to Table & Extract Logs
```bash
# 1. Create database audit policy for security changes, auth checks, and table access
db2 "CREATE AUDIT POLICY pol_pii_audit \
     CATEGORIES SECMAINT STATUS BOTH, \
                CHECKING STATUS FAILURE, \
                OBJMAINT STATUS BOTH, \
                CONTEXT STATUS BOTH \
     ERROR TYPE AUDIT"

# 2. Apply policy to database and sensitive table
db2 "AUDIT DATABASE USING POLICY pol_pii_audit"
db2 "AUDIT TABLE app.employees USING POLICY pol_pii_audit"

# 3. Flush audit buffer and extract archive to readable DEL files
mkdir -p /tmp/audit_out
db2 "CALL SYSPROC.AUDIT_ARCHIVE(NULL, NULL)"
db2audit extract delasc delimiter \| to /tmp/audit_out from files /home/db2inst1/sqllib/security/auditdata/db2audit.db.LABDB.log.*
```

#### Step 3: Postcheck Verification
```bash
# Verify active audit policies in catalog and inspect extracted security events
db2 "SELECT AUDITPOLICYNAME, SECMAINTSTATUS, CHECKINGSTATUS FROM SYSCAT.AUDITPOLICIES"
ls -lh /tmp/audit_out/
```

#### Step 4: Rollback / Escalation Boundary
If auditing generates excessive I/O or disk growth in `auditdata`:
```bash
db2 "AUDIT TABLE app.employees REMOVE POLICY"
db2 "AUDIT DATABASE REMOVE POLICY"
```
*(Escalate to Security/Compliance officers before removing `SECMAINT` or `CHECKING` audit policies in regulated environments.)*

---

### Branch 2: Implement RCAC Row Permission and Column Mask
*Target:* Db2 CLP on `LABDB`  
*Identity:* `SECADM`  
*Required Authority:* `SECADM`

#### Step 1: Precheck Existing Controls
```bash
db2 "SELECT CONTROLNAME, CONTROLTYPE, ENABLED, VALID FROM SYSCAT.CONTROLS WHERE TABSCHEMA='APP'"
```

#### Step 2: Scoped Execution — Create Permission, Column Mask & Activate
```bash
# 1. Create role allowed to view unmasked SSNs
db2 "CREATE ROLE hr_sec"
db2 "GRANT ROLE hr_sec TO USER sec_hr_lead"

# 2. Create Row Permission (employees see own row; HR_SEC sees all rows)
db2 "CREATE PERMISSION app.perm_emp_row ON app.employees \
     FOR ROWS WHERE (VERIFY_ROLE_FOR_USER(SESSION_USER, 'HR_SEC') = 1 OR emp_user = SESSION_USER) \
     ENFORCED FOR ALL ACCESS ENABLE"

# 3. Create Column Mask (mask SSN for everyone except HR_SEC)
db2 "CREATE MASK app.mask_emp_ssn ON app.employees \
     FOR COLUMN ssn RETURN \
     CASE WHEN VERIFY_ROLE_FOR_USER(SESSION_USER, 'HR_SEC') = 1 \
          THEN ssn \
          ELSE 'XXX-XX-' || RIGHT(ssn, 4) \
     END ENABLE"

# 4. Activate RCAC on table
db2 "ALTER TABLE app.employees ACTIVATE ROW ACCESS CONTROL ACTIVATE COLUMN ACCESS CONTROL"
```

### Branch 3: LBAC Security Policy & Trusted Context (`SECADM`)
```bash
# 1. LBAC: Define hierarchical levels, policy, label, and protect sensitive rows/columns
db2 "CREATE SECURITY LABEL COMPONENT sec_lvl ARRAY ['TopSecret', 'Confidential', 'Public']"
db2 "CREATE SECURITY POLICY sec_pol_doc COMPONENTS sec_lvl WITH DB2LBACRULES"
db2 "CREATE SECURITY LABEL sec_pol_doc.lbl_conf COMPONENT sec_lvl 'Confidential'"
# Grant label to user: GRANT SECURITY LABEL sec_pol_doc.lbl_conf TO USER sec_hr_lead FOR ALL ACCESS

# 2. Trusted Context: Allow verified middleware server IP + authID to switch end-user IDs without passwords
db2 "CREATE TRUSTED CONTEXT ctx_app_pool BASED UPON CONNECTION USING SYSTEM AUTHID svc_was \
     ATTRIBUTES (ADDRESS '192.0.2.55', ENCRYPTION 'HIGH') \
     DEFAULT ROLE app_ro ENABLE WITH USE FOR PUBLIC WITHOUT AUTHENTICATION"
```

#### Step 3: Postcheck Verification
```bash
db2 "SELECT TABNAME, ROWCOMPMODE, CONTROL FROM SYSCAT.TABLES WHERE TABSCHEMA='APP' AND TABNAME='EMPLOYEES'"
db2 "SELECT CONTROLNAME, CONTROLTYPE, ENABLED, VALID FROM SYSCAT.CONTROLS WHERE TABNAME='EMPLOYEES'"
```

#### Step 4: Rollback / Deactivation Boundary
If RCAC blocks critical batch jobs unexpectedly:
```bash
db2 "ALTER TABLE app.employees DEACTIVATE ROW ACCESS CONTROL DEACTIVATE COLUMN ACCESS CONTROL"
```

---

## 6. Worked Example

### Realistic Scenario: Testing RCAC Masking Even Against `DATAACCESS`
We verify that an analyst (even with `SELECT` privilege) sees masked SSNs, while `sec_hr_lead` (holding `HR_SEC`) sees full values.

```bash
# 1. Connect as standard analyst user (has SELECT on app.employees, NOT in HR_SEC):
[analyst@db2node01 ~]$ db2 "CONNECT TO LABDB USER analyst"
[analyst@db2node01 ~]$ db2 "SELECT emp_id, emp_user, ssn FROM app.employees"

EMP_ID      EMP_USER     SSN
----------- ------------ -----------
        101 ANALYST      XXX-XX-4321  <-- Only sees own row (Row Permission) AND masked SSN (Mask)!

  1 record(s) selected.

# 2. Connect as sec_hr_lead (holds HR_SEC role):
[sec_hr_lead@db2node01 ~]$ db2 "CONNECT TO LABDB USER sec_hr_lead"
[sec_hr_lead@db2node01 ~]$ db2 "SELECT emp_id, emp_user, ssn FROM app.employees"

EMP_ID      EMP_USER     SSN
----------- ------------ -----------
        101 ANALYST      123-45-4321
        102 JDOE         987-65-8765

  2 record(s) selected.
```

**Interpretation:**
- Both `perm_emp_row` and `mask_emp_ssn` fired transparently inside the SQL compiler without changing application `SELECT` syntax.
- `ANALYST` saw only their own row (`emp_user = SESSION_USER`) and a masked SSN, while `sec_hr_lead` saw both rows unmasked.

---

## 7. Diagnose Problems

### Issue 1: Table Returns Zero Rows (`+100`) After Activating Row Access Control
- **Symptom:** Immediately after running `ALTER TABLE ... ACTIVATE ROW ACCESS CONTROL`, application batch jobs return 0 rows without error!
- **Evidence Collection:**
  ```bash
  db2 "SELECT CONTROLNAME, CONTROLTYPE, ENABLED, VALID FROM SYSCAT.CONTROLS WHERE TABNAME='EMPLOYEES'"
  ```
- **Diagnostic Signature:** `ACTIVATE ROW ACCESS CONTROL` was run without an enabled `CREATE PERMISSION` covering the batch service account, OR the permission is `DISABLE`d.
- **Root Cause:** Activating row access control enforces an **implicit `DENY ALL` default** unless at least one enabled `CREATE PERMISSION` evaluates to `TRUE` for the current session.
- **Safe Correction:**
  1. Ensure an explicit `CREATE PERMISSION` includes the application service account/role before activating RCAC.
  2. Temporarily deactivate if production is impacted:
     ```bash
     db2 "ALTER TABLE app.employees DEACTIVATE ROW ACCESS CONTROL"
     ```
- **Recheck:** Test `SELECT COUNT(*)` as the batch service account after creating/enabling the permission.
- **Unsafe Fix to Avoid:** Never delete `CREATE PERMISSION` definitions silently without checking `SYSCAT.CONTROLS` first; dropping all permissions while RCAC remains active still leaves the implicit `DENY ALL` active!

### Issue 2: `SQL20471N` / `SQL20472N` RCAC Definition or Column Mask Error
- **Symptom:** Creating a column mask fails with `SQL20471N` or `SQL20472N` (e.g., referencing an invalid datatype or non-deterministic function inside `RETURN`).
- **Evidence Collection:**
  ```bash
  db2 "? SQL20471N"
  db2 "? SQL20472N"
  ```
- **Diagnostic Signature:** Return expression type in `CREATE MASK` does not match the target column's exact data type/length/nullability, or references a volatile function.
- **Root Cause:** RCAC column masks must return the exact compatible data type of the masked column and cannot use disallowed constructs (e.g., `OLAP` functions or subqueries modifying data).
- **Safe Correction:**
  1. Cast the masked output expression explicitly to match the column definition (e.g., `CAST('XXX-XX-' || RIGHT(ssn, 4) AS CHAR(11))`).
- **Recheck:** Re-run `CREATE MASK` and validate `SYSCAT.CONTROLS.VALID = 'Y'`.
- **Unsafe Fix to Avoid:** Do not attempt to return NULL from a mask on a `NOT NULL` column without verifying downstream application null-handling.

---

## 8. Practice

### Guided Lab: Deploy RCAC Column Mask and Database Audit Policy

#### Lab Objectives:
1. Create a sensitive test table `app.emp_lab`.
2. Define a `CREATE MASK` rule and activate column access control.
3. Create and attach a database audit policy, then verify catalog entries.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB as SECADM/DBADM
db2 "CONNECT TO LABDB"
db2 "CREATE TABLE app.emp_lab (id INT NOT NULL PRIMARY KEY, uname VARCHAR(20), ssn CHAR(11) NOT NULL)"
db2 "INSERT INTO app.emp_lab VALUES (1, 'ALICE', '111-22-3333')"

# 2. Create role and column mask
db2 "CREATE ROLE lab_pii_view"
db2 "CREATE MASK app.m_lab_ssn ON app.emp_lab FOR COLUMN ssn RETURN \
     CASE WHEN VERIFY_ROLE_FOR_USER(SESSION_USER, 'LAB_PII_VIEW') = 1 \
          THEN ssn ELSE CAST('XXX-XX-' || RIGHT(ssn, 4) AS CHAR(11)) END ENABLE"
db2 "ALTER TABLE app.emp_lab ACTIVATE COLUMN ACCESS CONTROL"

# 3. Query as current user (not in LAB_PII_VIEW -> masked!)
db2 "SELECT * FROM app.emp_lab"

# 4. Create audit policy and verify
db2 "CREATE AUDIT POLICY lab_pol CATEGORIES SECMAINT STATUS BOTH ERROR TYPE AUDIT"
db2 "SELECT AUDITPOLICYNAME FROM SYSCAT.AUDITPOLICIES WHERE AUDITPOLICYNAME='LAB_POL'"

# 5. Safe Failure Drill: Activate ROW ACCESS CONTROL with no PERMISSION (implicit DENY ALL)
db2 "ALTER TABLE app.emp_lab ACTIVATE ROW ACCESS CONTROL"
db2 "SELECT COUNT(*) AS VISIBLE_ROWS FROM app.emp_lab"
# Expect VISIBLE_ROWS = 0 (default DENY ALL when no enabled CREATE PERMISSION exists)!

# 6. Cleanup / Reset
db2 "ALTER TABLE app.emp_lab DEACTIVATE ROW ACCESS CONTROL DEACTIVATE COLUMN ACCESS CONTROL"
db2 "DROP MASK app.m_lab_ssn"
db2 "DROP TABLE app.emp_lab"
db2 "DROP ROLE lab_pii_view"
db2 "DROP AUDIT POLICY lab_pol"
db2 "CONNECT RESET"
db2 "TERMINATE"
```

**Expected Result:** Query displays `XXX-XX-3333` when role is absent, activating row access control without a `PERMISSION` returns `0` rows, audit policy registers in `SYSCAT.AUDITPOLICIES`, and cleanup removes all test objects.

**Explanation:** Column masks rewrite sensitive values directly inside the SQL engine regardless of user authority, while activating row access control without an explicit `CREATE PERMISSION` enforces an unbypassable default `DENY ALL` (`WHERE 1=0`) predicate.

---

## 9. Check Understanding

1. **Why is RCAC (`CREATE MASK` / `CREATE PERMISSION`) considered far stronger than creating restricted SQL Views?**  
   *Answer:* Views only restrict users who query the view; any user with `DATAACCESS`, `DBADM`, or base table `SELECT` can bypass the view and query the base table directly. RCAC is attached directly to the base table inside the Db2 engine and is enforced unconditionally for **all** SQL access—even `DBADM` and `DATAACCESS` holders!

2. **What happens to queries against a table the moment `ACTIVATE ROW ACCESS CONTROL` is executed if no enabled `CREATE PERMISSION` exists for the querying user?**  
   *Answer:* Activating row access control enforces an implicit **default deny-all** policy (`WHERE 1=0`). Unless an enabled `PERMISSION` evaluates to `TRUE` for the session, queries return zero rows and updates fail.

3. **Why should `AUDIT_BUF_SZ` be configured when enabling high-volume database audit categories (`EXECUTE`), and how are raw `db2audit` logs read?**  
   *Answer:* Raw binary `db2audit` records are written to disk synchronously if `AUDIT_BUF_SZ=0`, which can throttle OLTP throughput; setting a non-zero `AUDIT_BUF_SZ` buffers audit writes asynchronously. Binary logs must be archived (`SYSPROC.AUDIT_ARCHIVE`) and converted into delimited text files using `db2audit extract delasc` before inspection.

---

## 10. Look It Up Later

### Auditing & RCAC Quick Reference:
- [ ] Describe instance audit: `db2audit describe`.
- [ ] Archive & extract DB audit: `CALL SYSPROC.AUDIT_ARCHIVE(NULL, NULL)` -> `db2audit extract delasc to <dir> from files <path>`.
- [ ] Create DB audit policy: `CREATE AUDIT POLICY <name> CATEGORIES SECMAINT STATUS BOTH ERROR TYPE AUDIT`.
- [ ] Create row permission: `CREATE PERMISSION <name> ON <table> FOR ROWS WHERE <pred> ENFORCED FOR ALL ACCESS ENABLE`.
- [ ] Create column mask: `CREATE MASK <name> ON <table> FOR COLUMN <col> RETURN <expr> ENABLE`.
- [ ] Activate/Deactivate RCAC: `ALTER TABLE <table> ACTIVATE|DEACTIVATE ROW ACCESS CONTROL`.
- [ ] Inspect RCAC controls: `SELECT * FROM SYSCAT.CONTROLS`.

### Related Lessons:
- [D-02: Authorities, Privileges, Roles, and Effective Access](D-02-authorities-privileges-roles-effective-access.md)
- [D-04: TLS, Certificates, Keystores, and Encryption](D-04-tls-certificates-keystores-native-backup-encryption.md)
- [D-06: Layer-by-Layer Security and Connectivity Diagnosis](D-06-layered-security-connectivity-diagnosis.md)

### Authoritative References:
- [IBM Documentation: Row and column access control (RCAC)](https://www.ibm.com/docs/en/db2/12.1?topic=security-row-column-access-control-rcac)
- [IBM Documentation: db2audit — Audit facility administrator tool](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2audit-audit-facility-administrator-tool)
- [IBM Documentation: LBAC security policies](https://www.ibm.com/docs/en/db2/12.1?topic=control-lbac-security-policies)
