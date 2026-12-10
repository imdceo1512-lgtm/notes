# J-01: Bash/ksh for Db2: Quoting, Environment, Exit Codes, Signals, and Secret Handling

```
Lesson ID: J-01
Domain: 10-automation-operational-engineering
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Bash 5.x / KornShell)
Platform/Topology Notes:
  - Linux x86-64: Bash strict mode (`set -euo pipefail`); explicit sourcing of `~/sqllib/db2profile`; Db2 CLP return codes (`0`, `1`, `2`, `4`, `8`); `trap` cleanup.
  - AIX: KornShell (`ksh93`) is default (`set -eu`, `ERR` / `EXIT` traps); identical `db2profile` and CLP return codes.
  - Windows: PowerShell (`$LASTEXITCODE`, `db2cmd /c /w /i`) instead of POSIX Bash.
Required Authority: `db2inst1` or application service user executing Db2 scripts.
Verification Status: Reference-checked against official IBM Db2 12.1 CLP documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Write crash-resistant Bash/Ksh scripts for Db2 by handling **CLP exit codes accurately (`0` = OK, `1` = 0 rows / `SQL0100W`, `2` = Warning, `4` = SQL/CLP Error, `8` = System Error)** under `set -euo pipefail`, sourcing `db2profile` safely, preventing Bash wildcard/variable expansion, cleaning up temp files/connections on `trap`, and **never leaking passwords on CLI arguments (`ps -ef`)**.

**When to use:** Any Bash or Ksh administrative wrapper, health-check script, backup wrapper, or deployment script invoking `db2`.

**Safest first step:** Never rely on bare `set -e` alone with `db2`—capture `rc=0; db2 ... || rc=$?` explicitly so `rc=1` (`0` rows returned!) isn't treated as a fatal outage, and `rc=4` always triggers your error handler!

---

## 2. Learn the Concept

### Db2 CLP Return Codes & Strict Shell Execution Flow

Unlike standard Unix tools (`0` = OK, non-zero = Error), the `db2` CLP uses a **4-bit status code (`0, 1, 2, 4, 8`)**. Under `set -e`, a completely healthy `SELECT` returning 0 rows exits with **`1`**, causing naive scripts to crash!

```mermaid
flowchart TD
    Start["Bash Strict Mode:\nset -euo pipefail + trap cleanup EXIT INT TERM"] --> Env["Source db2profile Safely\n(Save/restore nounset if needed)"]
    Env --> Run["Execute Single-Quoted CLP:\nrc=0; db2 -x 'SELECT ...' || rc=$?"]
    Run --> Check{"Evaluate CLP Exit Code (rc)"}
    Check -->|"rc == 0"| OK["Success (Rows returned / DDL OK)"]
    Check -->|"rc == 1"| Empty["Benign: 0 Rows (+100 / SQL0100W)\nTreat as OK for queries!"]
    Check -->|"rc == 2"| Warn["SQL/DB2 Warning\nLog & Inspect message"]
    Check -->|"rc == 4 or 8"| Fatal["SQL Error (4) or System Error (8)\nAbort & Alert!"]
```

### Critical Shell Engineering Rules:
1. **Db2 CLP Exit Codes (`0, 1, 2, 4, 8`):**
   - `0`: Command/SQL succeeded (`DB20000I` / rows returned).
   - `1`: `SELECT` / `FETCH` / `DELETE` returned **0 rows (`SQL0100W` / `+100`)**—not an error!
   - `2`: Warning issued (e.g., `SQL3602W` exception rows moved, or warning message).
   - `4`: Fatal SQL or CLP command error (`SQLCODE < 0`).
   - `8`: System error (out of memory, IPC failure, CLP internal crash).
   - *(Note: Multiple conditions can OR together, e.g., `3 = 1 + 2`! Check `[[ $rc -ge 4 ]]` for true failure).*
2. **Sourcing `db2profile` Under `set -u` (`nounset`):** IBM's `db2profile` sometimes references unset environment variables (`$LIBPATH`, `$LD_LIBRARY_PATH`). Temporarily run `set +u; source ~/sqllib/db2profile; set -u` so strict mode doesn't abort inside `db2profile`!
3. **Secret Hygiene:** **NEVER** pass `db2 "CONNECT TO LABDB USER app USING Secret123"`! Anyone on the Linux host running `ps -ef` or `cat /proc/<pid>/cmdline` sees `Secret123` in plaintext! Use OS trusted auth (`db2inst1` local IPC), Kerberos keytabs, `.netrc`/protected secret files (`chmod 600`), or `CONNECT ... USER ...` via stdin/pipe/Python (`J-03`).

---

## 3. Choose an Approach

| Shell Pattern | Safe Practice | Broken Antipattern | Why Antipattern Fails |
|---|---|---|---|
| **Running `db2` under `set -e`** | `rc=0; db2 -x '...' \|\| rc=$?; [[ $rc -lt 4 ]]` | Bare `set -e; db2 -x 'SELECT ...'` | Crashes script whenever query returns `0` rows (`rc=1`)! |
| **SQL quoting** | Single quotes `'SELECT * FROM t'` | Double quotes `"SELECT * FROM t"` | Bash expands `*` into local filenames and `$VAR` into empty strings! |
| **Authentication** | Local OS identity, Kerberos, or secure `chmod 600` credential file read via stdin/Python | `db2 "CONNECT ... USING mypass"` | Exposes database password in `ps -ef`, shell history, and logs! |
| **Temp files & CLP backend** | `trap 'rm -f "$tmp"; db2 terminate >/dev/null 2>&1 \|\| true' EXIT` | Leaving `/tmp/out` and orphan `db2bp` processes | Leaks disk space and leaves stale connections on `Ctrl-C` / `SIGTERM` |

---

## 4. Understand the Lifecycle

```
[ 1. Header & Traps ]     set -euo pipefail -> mktemp -> trap cleanup EXIT INT TERM
[ 2. Safe Environment ]   set +u; . /home/db2inst1/sqllib/db2profile; set -u
[ 3. Guarded Execution ]  rc=0; out=$(db2 -x '...') || rc=$?
[ 4. Status Branching ]   if (( rc >= 4 )); then log_err "$out"; exit 1; fi
[ 5. Clean Exit ]         trap triggers db2 terminate & removes temp files
```

---

## 5. Do the Work

### Branch 1: Production-Grade Bash Wrapper Template for Db2 Operations
*Target:* Linux Shell (`bash`)  
*Identity:* `db2inst1`  
*Required Authority:* Local OS user + target DB privileges

#### Step 1: Precheck Shell, Profile, and Target Database
```bash
bash --version | head -n 1
ls -l "${HOME}/sqllib/db2profile"
set +u; source "${HOME}/sqllib/db2profile"; set -u
db2 get instance
db2 list db directory | grep -A 5 -i "LABDB"
```

#### Step 2: Author Safe Wrapper Script (`/tmp/db2_safe_check.sh`)
```bash
#!/usr/bin/env bash
set -euo pipefail

DB_NAME="${1:?Usage: $0 <DB_NAME>}"
TMP_OUT="$(mktemp /tmp/db2_chk.XXXXXX)"

cleanup() {
    local exit_code=$?
    rm -f "${TMP_OUT}"
    db2 terminate >/dev/null 2>&1 || true
    exit "${exit_code}"
}
trap cleanup EXIT INT TERM

# Safely source db2profile even under set -u
if [[ -f "${HOME}/sqllib/db2profile" ]]; then
    set +u
    # shellcheck source=/dev/null
    source "${HOME}/sqllib/db2profile"
    set -u
else
    echo "ERROR: db2profile not found under ${HOME}/sqllib" >&2
    exit 1
fi

run_db2_query() {
    local sql="$1"
    local rc=0
    db2 -x "${sql}" > "${TMP_OUT}" 2>&1 || rc=$?
    if (( rc >= 4 )); then
        echo "ERROR (CLP rc=${rc}): $(cat "${TMP_OUT}")" >&2
        return 1
    fi
    cat "${TMP_OUT}"
}

# Connect and run parameterized/safe check
run_db2_query "CONNECT TO ${DB_NAME}" >/dev/null
PENDING=$(run_db2_query "SELECT COUNT(*) FROM SYSCAT.TABLES WHERE STATUS != 'N'")
echo "Pending tables in ${DB_NAME}: ${PENDING//[[:space:]]/}"
```

#### Step 3: Scoped Execution & Verification
```bash
chmod 700 /tmp/db2_safe_check.sh
/tmp/db2_safe_check.sh LABDB
```

#### Step 4: Expected Result
- Script outputs `Pending tables in LABDB: 0` cleanly.
- If a query matches 0 rows (`rc=1`), script succeeds instead of aborting!
- On `Ctrl-C` or error, `trap` automatically cleans up `${TMP_OUT}` and runs `db2 terminate`.

#### Step 5: Rollback / Escalation Boundary
```bash
rm -f /tmp/db2_safe_check.sh
db2 terminate >/dev/null 2>&1 || true
```
- **Escalation boundary:** This wrapper is read-only; if `db2profile` is missing or any query returns CLP `rc=8` (system/IPC failure), stop execution and escalate to the instance owner / Linux SA with `db2diag -H 15m` output.

---

## 6. Worked Example

### Realistic Scenario: Why a Monitoring Script Kept Failing Every Night on Healthy Databases
A script checked `SELECT TABNAME FROM SYSCAT.TABLES WHERE STATUS != 'N'` under `set -e`:

```bash
# Broken script:
#!/bin/bash
set -e
RESULT=$(db2 -x "SELECT TABNAME FROM SYSCAT.TABLES WHERE STATUS != 'N'")
# When 0 tables are pending (GOOD!), db2 exits with rc=1 (+100 No rows found)!
# set -e sees rc=1 -> ABORTS SCRIPT IMMEDIATELY and pages on-call!

# Fixed check handling rc=0 and rc=1:
rc=0
RESULT=$(db2 -x "SELECT TABNAME FROM SYSCAT.TABLES WHERE STATUS != 'N'") || rc=$?
if (( rc == 0 )); then
    echo "ALERT: Pending tables found: ${RESULT}"
elif (( rc == 1 )); then
    echo "OK: Zero pending tables."
else
    echo "ERROR: Query failed with CLP rc=${rc}: ${RESULT}" >&2
    exit 1
fi
```

**Interpretation:**
- Understanding Db2 CLP exit code `1` (`SQL0100W` / empty result) turned a chronic false-page failure into an accurate `OK` vs `ALERT` vs `ERROR` branch!

---

## 7. Diagnose Problems

### Issue 1: `db2profile` Fails with `unbound variable` Under `set -u`
- **Symptom:** Running a strict Bash script (`set -euo pipefail`) fails on line 5 with `/home/db2inst1/sqllib/db2profile: line 84: LIBPATH: unbound variable`.
- **Evidence Collection:** Run `bash -x script.sh`.
- **Diagnostic Signature:** Failure happens inside IBM's `db2profile` before any `db2` command runs.
- **Root Cause:** `db2profile` checks/appends variables assuming `nounset` (`-u`) is off.
- **Safe Correction:** Wrap sourcing with `set +u; source ~/sqllib/db2profile; set -u`.
- **Recheck:** Execute script and confirm zero `unbound variable` errors.
- **Unsafe Fix to Avoid:** Never remove `set -u` from your entire script just to accommodate `db2profile`—disable `-u` only for those 3 lines!

### Issue 2: Password Exposed in `ps -ef` and `/var/log/audit`
- **Symptom:** Security audit flags `db2 CONNECT TO LABDB USER svc_mon USING MySecretPass!` visible in process listings.
- **Evidence Collection:** `ps -ef | grep db2` while script runs.
- **Diagnostic Signature:** Password passed as a command-line argument.
- **Root Cause:** Any Linux process CLI argument is world-readable via `/proc/<pid>/cmdline`.
- **Safe Correction:** Run local checks as `db2inst1` (trusted local IPC, zero password needed), use Kerberos tickets (`kinit -k -t`), or connect via Python reading credentials from `0600` env/secret files (`J-03`/`J-05`).
- **Recheck:** Run `ps -ef | grep db2` during execution and verify zero credentials appear.
- **Unsafe Fix to Avoid:** Never "hide" passwords inside Bash variables and pass them to CLI flags (`USING "$PASS"`)—the kernel still expands `"$PASS"` into `/proc/<pid>/cmdline`!

---

## 8. Practice

### Guided Lab: Test CLP Return Codes (`0`, `1`, `4`) Safely Under `set -euo pipefail`

#### Lab Objectives:
1. Build a strict Bash function distinguishing `rc=0`, `rc=1`, and `rc>=4`.
2. Verify single-quote wildcard protection (`SELECT *`).
3. Confirm `trap` cleanup removes temporary files and terminates `db2bp`.

#### Step-by-Step Procedure:
```bash
cat << 'EOF' > /tmp/lab_j01.sh
#!/usr/bin/env bash
set -euo pipefail
TMPF="$(mktemp)"
trap 'rm -f "$TMPF"; db2 terminate >/dev/null 2>&1 || true' EXIT

set +u; . "${HOME}/sqllib/db2profile"; set -u

test_sql() {
    local sql="$1" rc=0
    db2 -x "${sql}" > "${TMPF}" 2>&1 || rc=$?
    echo "SQL=[${sql}] -> CLP_RC=${rc}"
}

db2 "CONNECT TO LABDB" >/dev/null
test_sql "SELECT * FROM SYSIBM.SYSDUMMY1"
test_sql "SELECT * FROM SYSIBM.SYSDUMMY1 WHERE 1=0"
test_sql "SELECT * FROM NON_EXISTENT_TAB_XYZ"
EOF

chmod 700 /tmp/lab_j01.sh
/tmp/lab_j01.sh
```

**Expected Result:** Outputs `CLP_RC=0` (row found), `CLP_RC=1` (0 rows found), and `CLP_RC=4` (`SQL0204N` error), then cleans up cleanly!

#### Safe Failure Drill:
Test `set -u` (`nounset`) and `trap` behavior safely without modifying database state:
```bash
# 1. Confirm sourcing db2profile without 'set +u' fails safely before touching Db2
bash -euo pipefail -c 'source "${HOME}/sqllib/db2profile"' || echo "Caught expected set -u failure (rc=$?)"

# 2. Confirm trap cleans up temp file even when a CLP rc=4 error aborts a subshell
bash -euo pipefail -c '
  TMPF=$(mktemp /tmp/j01_drill.XXXXXX)
  trap "rm -f \"$TMPF\"" EXIT
  echo "temp_state" > "$TMPF"
  false
' || ls -l /tmp/j01_drill.* 2>&1 || true
```

#### Cleanup / Reset:
```bash
rm -f /tmp/lab_j01.sh /tmp/j01_drill.*
db2 terminate >/dev/null 2>&1 || true
```
*(Read-only lab; no tables or config were modified.)*

#### Explanation:
Capturing `|| rc=$?` prevents `set -e` from aborting on benign `rc=1` (`SQL0100W`, zero rows) while still allowing explicit failure handling on `rc >= 4`. Wrapping `db2profile` with `set +u` / `set -u` avoids unbound-variable aborts inside IBM's profile script, and the `EXIT INT TERM` `trap` guarantees temp files and `db2bp` backends are cleaned up on both normal and error exits.

---

## 9. Check Understanding

1. **In a Bash script running `set -euo pipefail`, why does `db2 -x "SELECT tabname FROM syscat.tables WHERE status != 'N'"` abort the script when the database is completely healthy?**  
   *Answer:* When a `SELECT` returns zero rows (`SQL0100W` / `+100`), the Db2 CLP exits with status **`1`**. Under `set -e`, Bash treats any non-zero exit code (`1`) as a fatal error unless captured via `|| rc=$?` and handled explicitly (`rc -lt 4`).

2. **Why does passing a password via a Bash variable (`db2 "CONNECT TO DB USER u USING $PASS"`) still violate security compliance?**  
   *Answer:* Bash expands `$PASS` before `execve()`, placing the plaintext password directly into the process argument list readable by any local user running `ps -ef` or reading `/proc/<pid>/cmdline`.

3. **Why should `SELECT *` in Bash always be wrapped in single quotes (`'...'`) instead of double quotes (`"..."`)?**  
   *Answer:* Single quotes prevent Bash globbing (`*` expanding to filenames in `$PWD`), `$VAR` expansion, and backtick execution.

---

## 10. Look It Up Later

### Bash/Ksh for Db2 Quick Reference:
- [ ] Strict header: `set -euo pipefail` + `trap cleanup EXIT INT TERM`.
- [ ] Source profile safely: `set +u; source ~/sqllib/db2profile; set -u`.
- [ ] CLP Return Codes: `0`=OK, `1`=0 rows (`+100`), `2`=Warning, `4`=SQL/CLP Error, `8`=System Error.
- [ ] Capture rc safely: `rc=0; db2 -x '...' || rc=$?; if (( rc >= 4 )); then ...`.
- [ ] Never pass passwords on CLI (`USING ...`).

### Related Lessons:
- [B-04: CLP, SQL Boundaries, Command Files, and Quoting](../02-db2-foundations-architecture/B-04-clp-sql-boundaries-scripts-quoting.md)
- [J-02: Safe Shell Runbooks and Bounded Collectors](J-02-safe-shell-runbooks-collectors-bounded-scope.md)
- [J-03: Python Automation (`ibm_db`, Timeouts, Secrets)](J-03-python-automation-ibm-db-timeouts-secrets.md)

### Authoritative References:
- [IBM Documentation: db2pd - Monitor and troubleshoot database command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2pd-monitor-troubleshoot-database)
- [IBM Documentation: MON_GET_DATABASE table function - Get database metrics](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
