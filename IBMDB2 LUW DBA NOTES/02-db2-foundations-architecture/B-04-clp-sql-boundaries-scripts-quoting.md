# B-04: CLP, SQL Boundaries, Command Files, Terminators, Quoting, and Safe Workflows

```
Lesson ID: B-04
Domain: 02-db2-foundations-architecture
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: Bash / Ksh shell quoting; escaping $ and * in db2 "SELECT ..."; CLP flags (-tvf, -td@, -s, +c).
  - AIX: Ksh88 / Ksh93 quoting behavior; db2 -tvf script batching.
  - Windows: db2cmd CLP window; double quote escaping (\") in PowerShell / CMD scripts.
  - DPF / pureScale: db2_all / rah wrappers execute CLP scripts concurrently across multiple partitions or members.
Required Authority: OS db2inst1 user or database user with CONNECT and appropriate SQL privileges.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Master the Db2 Command Line Processor (CLP), statement termination rules (`-td@`), batch execution flags (`-tvf`, `-s`, `+c`), Bash shell quoting, and transaction demarcation to build safe, deterministic administrative runbooks that halt on error and prevent accidental uncommitted transactions.

**When to use:** Deploying SQL DDL/DML scripts, creating stored procedures or triggers with embedded semicolons, executing batch administrative maintenance, or writing automated shell deployment wrappers.

**Safest first step:** Always test CLP batch scripts using explicit error-stopping and transaction options (`db2 +c -td@ -vsf script.sql`) and include an explicit `TERMINATE` or `COMMIT` at the end of every command stream.

---

## 2. Learn the Concept

### CLP Modes, Options & Statement Boundaries

The Db2 CLP acts as an interactive terminal, a command-line interpreter, and a batch script executor. Understanding how CLP processes command switches, statement terminators, and shell escaping is essential to prevent syntax errors and partial script execution.

```mermaid
flowchart TD
    subgraph ShellEnv["Linux Shell (Bash / Ksh)"]
        CmdLine["db2 +c -td@ -vsf deploy.sql"]
        QuoteTrap["Shell Expansion: Single Quotes '...' vs Double Quotes \"...\""]
    end

    subgraph CLPParser["Db2 CLP Processing Engine"]
        Flags["CLP Flags: -t (Terminator), -v (Verbose), -s (Stop on Error), +c (AutoCommit OFF)"]
        Terminator["Statement Splitter: Matches Custom Terminator '@'"]
    end

    subgraph Db2Engine["Db2 Engine (db2agent)"]
        Stmt1["Statement 1: CREATE TABLE app.orders (...)"]
        Stmt2["Statement 2: CREATE PROCEDURE app.calc_tax ... END @"]
        TX["Transaction Boundary: Explicit COMMIT / ROLLBACK"]
    end

    CmdLine --> QuoteTrap
    QuoteTrap --> Flags
    Flags --> Terminator
    Terminator --> Stmt1
    Terminator --> Stmt2
    Stmt1 --> TX
    Stmt2 --> TX
```

### Critical Architectural Nuances:
1. **Interactive vs. Shell Command Line vs. Batch Script:**
   - **Interactive (`db2`):** Maintains persistent connection state; default terminator is semicolon `;`.
   - **Shell Command Line (`db2 "..."`):** Must wrap SQL in single quotes (`'...'`) in Bash to prevent the shell from expanding `*` into filenames or `$VAR` into shell variables.
   - **Batch File (`db2 -tvf file.sql`):** Reads file line-by-line; parses statements separated by terminator.
2. **Custom Statement Terminators (`-td`):** PL/SQL blocks, stored procedures, and triggers contain internal semicolons `;` separating statements inside the `BEGIN ... END` block. Passing `-td@` or `--#SET TERMINATOR @` instructs the CLP to ignore internal semicolons and split statements only when encountering `@`.
3. **Auto-Commit Control (`-c` vs `+c`):** By default, CLP operates with Auto-Commit `ON` (`-c`). Every DML/DDL statement is committed immediately. Passing `+c` disables auto-commit, grouping all script statements into a single atomic transaction requiring an explicit `COMMIT` or `ROLLBACK`.

---

## 3. Choose an Approach

| CLP Option / Switch | Flag | Recommended Operational Use | Avoid When |
|---|---|---|---|
| **Verbose Output** | `-v` | Echoes executed SQL text to stdout for auditing and deployment logs | High-volume batch loops generating gigabytes of log output |
| **Stop on Error** | `-s` | Immediately halts script execution upon encountering any SQL error (`SQLCODE < 0`) | Idempotent cleanup scripts expecting "object does not exist" errors |
| **Disable Auto-Commit** | `+c` | Groups multi-statement DDL/DML into atomic, rollbackable units of work | Long-running bulk data loads holding locks and filling transaction logs |
| **Custom Terminator** | `-td@` | Required when creating triggers, procedures, functions, or compound SQL | Standard single-statement query scripts |
| **Strip Header/Footers** | `-x` | Formats clean, raw column output for Bash variable assignment | Interactive human reporting |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Script Preparation & Syntax Validation ]
   - Place --#SET TERMINATOR @ or pass -td@ flag.
   - Group DDL/DML into logical UOW blocks; add explicit COMMIT at end.
         │
         ▼
[ Phase 2: CLP Execution with Strict Options ]
   - Execute: db2 +c -td@ -vsf deploy.sql > deploy.log 2>&1.
   - Flags enforce: No Auto-Commit (+c), Custom Delimiter (@), Verbose (-v), Stop on Error (-s).
         │
         ▼
[ Phase 3: Error Handling & Transaction Decision ]
   - If SQLCODE == 0: Output logged, transaction committed, process proceeds.
   - If SQLCODE < 0: Script halts immediately at failing statement; CLP issues ROLLBACK.
         │
         ▼
[ Phase 4: Session Termination ]
   - Execute db2 TERMINATE to free CLP frontend process and disconnect agent.
```

---

## 5. Do the Work

### Branch 1: Safe Multi-Statement Batch Script Execution with Stored Procedure
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` or `DBADM`

#### Step 1: Precheck Environment & Create Sample Script
Create a production-grade deployment script `deploy_app.sql`:

```sql
--#SET TERMINATOR @

-- Create application table
CREATE TABLE app.orders (
    order_id BIGINT NOT NULL PRIMARY KEY,
    cust_id INT NOT NULL,
    total_amount DECIMAL(10,2) NOT NULL
) @

-- Create stored procedure with internal semicolons
CREATE PROCEDURE app.add_order (
    IN p_order_id BIGINT,
    IN p_cust_id INT,
    IN p_amount DECIMAL(10,2)
)
LANGUAGE SQL
BEGIN
    INSERT INTO app.orders (order_id, cust_id, total_amount)
    VALUES (p_order_id, p_cust_id, p_amount);
END @

-- Insert seed data
INSERT INTO app.orders VALUES (1, 1001, 250.00) @

-- Explicitly commit transaction
COMMIT @

-- Terminate CLP backend process
TERMINATE @
```

#### Step 2: Scoped Execution — Execute Batch Script Safely
```bash
# Execute with disable auto-commit (+c), terminator parsing (-t), verbose (-v), stop on error (-s), file input (-f)
db2 +c -tvsf deploy_app.sql
```

#### Step 3: Expected Result
- CLP echoes each statement followed by `DB20000I The SQL command completed successfully.`
- Procedure compiles without terminator conflicts.
- Final `COMMIT` and `TERMINATE` complete cleanly.

#### Step 4: Postcheck Verification
```bash
# Verify table and procedure creation using -x for clean variable capture
ROW_COUNT=$(db2 -x "SELECT COUNT(*) FROM app.orders")
echo "App Orders Row Count: ${ROW_COUNT}"
```

#### Step 5: Rollback / Escalation Boundary
If a statement fails mid-script, because `+c` was passed, issue a manual rollback:
```bash
db2 "ROLLBACK"
db2 "TERMINATE"
```

---

## 6. Worked Example

### Realistic Scenario: Shell Escaping Traps and CLP Variable Capture
A DBA attempts to run a query from Bash to capture total orders above \$100 into a shell variable.

```bash
# BROKEN APPROACH (Double Quotes without escaping wildcard/variables):
[db2inst1@db2node01 ~]$ db2 "SELECT * FROM app.orders WHERE total_amount > 100"
# Bash attempts to expand "*" into local directory files, producing SQL0104N syntax error!

# CORRECT APPROACH 1 (Single Quotes preserve exact SQL string):
[db2inst1@db2node01 ~]$ db2 'SELECT * FROM app.orders WHERE total_amount > 100'

ORDER_ID             CUST_ID     TOTAL_AMOUNT
-------------------- ----------- ------------
                   1        1001       250.00

  1 record(s) selected.

# CORRECT APPROACH 2 (Clean Variable Extraction with -x flag):
[db2inst1@db2node01 ~]$ HIGH_VAL_CNT=$(db2 -x 'SELECT COUNT(*) FROM app.orders WHERE total_amount > 100')
[db2inst1@db2node01 ~]$ echo "High Value Orders: ${HIGH_VAL_CNT}"
High Value Orders: 1
```

**Interpretation:**
- Wrapping SQL in single quotes (`'...'`) prevents Bash from interpreting `*`, `$`, or backticks before passing the command to the CLP.
- The `-x` flag strips headers, footers, and row count banners, returning pure scalar values for script parsing.

---

## 7. Diagnose Problems

### Issue 1: `SQL0104N` Syntax Error During Stored Procedure Creation
- **Symptom:** Deploying a SQL stored procedure or trigger fails with:
  `SQL0104N An unexpected token "END-OF-STATEMENT" was found following "VALUES (p_id)". Expected tokens may include: "<SQL statement>". SQLSTATE=42601`
- **Evidence Collection:**
  Inspect script deployment log for statement splitting.
- **Diagnostic Signature:** The CLP parsed the first internal semicolon `;` inside the procedure body as the end of the `CREATE PROCEDURE` statement.
- **Root Cause:** The script was executed without a custom statement terminator flag (`-td@`), causing default semicolon splitting.
- **Safe Correction:**
  1. Add `--#SET TERMINATOR @` as the first line of the SQL script.
  2. Ensure the procedure `END` block is followed by `@`.
  3. Execute with `db2 -td@ -vsf script.sql`.
- **Recheck:** Re-run script and confirm clean creation.
- **Unsafe Fix to Avoid:** Do not remove semicolons from SQL procedure bodies; semicolons are syntactically required inside `BEGIN ... END` blocks.

### Issue 2: Partial Deployment Caused by Default Auto-Commit (`-c`)
- **Symptom:** A 10-statement schema deployment script fails at statement 5. Statements 1 through 4 remain committed in the database, leaving the schema in an inconsistent state.
- **Evidence Collection:**
  Query `SYSCAT.TABLES` to observe partially created objects.
- **Diagnostic Signature:** Objects 1 to 4 exist; objects 5 to 10 are missing.
- **Root Cause:** The script was executed with default CLP settings (Auto-Commit `ON`). Each statement was committed individually.
- **Safe Correction:**
  1. Drop the partially created objects.
  2. Re-run the script with explicit auto-commit disable flag (`+c`) and stop-on-error flag (`-s`):
     ```bash
     db2 +c -vsf deployment.sql
     ```
  3. If an error occurs, the CLP stops immediately and the entire transaction rolls back cleanly.
- **Recheck:** Verify zero partial objects exist after a failed execution.
- **Unsafe Fix to Avoid:** Do not manually edit production databases to "patch up" partial deployment failures without rolling back first.

---

## 8. Practice

### Guided Lab: Build a Safe, Atomic Schema Deployment Wrapper

#### Lab Objectives:
1. Construct a multi-statement CLP script containing tables and compound SQL procedures.
2. Execute the script using strict transaction safety flags (`+c -vsf -td@`).
3. Demonstrate automatic rollback on injected syntax error.

#### Step-by-Step Procedure:
```bash
# 1. Connect to LABDB and create test deployment script with injected error
db2 "CONNECT TO LABDB"
cat << 'EOF' > test_roll.sql
--#SET TERMINATOR @
CREATE TABLE app.test1 (id INT) @
INSERT INTO app.test1 VALUES (100) @
-- Injected intentional syntax error below:
CREATE TABLEEE app.test2 (id INT) @
COMMIT @
EOF

# 2. Safe Failure Drill: Execute script with +c (AutoCommit OFF), -t (terminator), -v, -s (Stop on Error)
db2 +c -tvsf test_roll.sql

# 3. Check if table test1 exists (It should NOT exist due to rollback)
db2 "ROLLBACK"
db2 "SELECT * FROM app.test1" || echo "Expected SQL0204N: app.test1 was rolled back"

# 4. Cleanup / Reset: Remove test script and disconnect CLP backend
rm -f test_roll.sql
db2 "TERMINATE"
```

**Expected Result:** The script halts at `CREATE TABLEEE`, rolls back the uncommitted Unit of Work, and `app.test1` is not present in the catalog (`SQL0204N`).

**Explanation:** Combining `+c` (auto-commit disabled) with `-s` (stop on error) and `-t` (honoring `--#SET TERMINATOR @`) turns a multi-statement deployment file into an atomic transaction so syntax or runtime errors never leave partial schema changes committed.

---

## 9. Check Understanding

1. **Why is passing `+c` (Disable Auto-Commit) and `-s` (Stop on Error) critical when executing schema deployment scripts?**  
   *Answer:* `+c` ensures that all statements in the script belong to a single atomic Unit of Work (UOW). If statement 8 of 10 fails, `-s` halts script execution immediately, and because Auto-Commit is OFF, the entire transaction can be rolled back cleanly, preventing orphan tables or partially deployed schemas.

2. **What is the function of the `--#SET TERMINATOR @` directive inside a Db2 SQL script file?**  
   *Answer:* It dynamically instructs the CLP parser to change its statement delimiter from the default semicolon `;` to `@`. This allows compound SQL blocks (like `CREATE PROCEDURE` or `CREATE TRIGGER`) that contain internal semicolons inside `BEGIN ... END` logic to be parsed as a single complete statement.

3. **Why does executing `db2 "SELECT * FROM app.orders"` in a Bash shell sometimes result in a syntax error even if the SQL is valid?**  
   *Answer:* Double quotes (`"..."`) allow the Linux Bash shell to interpret special characters before passing the string to the CLP. Bash attempts to expand the wildcard `*` into a list of local files in the current working directory, corrupting the SQL string into `SELECT file1.txt file2.txt FROM...`. Wrapping SQL in single quotes (`'...'`) prevents shell expansion.

---

## 10. Look It Up Later

### CLP Command Flags Quick Reference:
- [ ] `-t`: Use default semicolon `;` terminator.
- [ ] `-td<char>`: Use custom terminator character (e.g. `-td@`).
- [ ] `-v`: Verbose mode (echoes command text to stdout).
- [ ] `-f <file>`: Read input from batch script file.
- [ ] `-s`: Stop execution on SQL error (`SQLCODE < 0`).
- [ ] `+c`: Disable Auto-Commit (requires explicit `COMMIT`/`ROLLBACK`).
- [ ] `-x`: Suppress CLP headers, footers, and column headers.
- [ ] `TERMINATE`: Disconnects backend CLP process and frees agent memory.

### Related Lessons:
- [B-01: Instances, Databases, Members, and Request Path](B-01-instances-databases-members-request-path.md)
- [B-03: Database Creation and Configuration Scope](B-03-database-creation-activation-cfg-scope.md)
- [J-01: Bash/Ksh Scripting for Db2 Operations](../10-automation-operational-engineering/J-01-bash-ksh-db2-quoting-exit-codes-secrets.md)

### Authoritative References:
- [IBM Documentation: CREATE DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-create-database)
- [IBM Documentation: db2set — Db2 profile registry command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2set-db2-profile-registry)
- [IBM Documentation: Configuration parameters summary](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-configuration-summary)
