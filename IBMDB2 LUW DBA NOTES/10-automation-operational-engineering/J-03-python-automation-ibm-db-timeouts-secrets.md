# J-03: Python Automation: Subprocesses, Drivers/CLI, Timeouts, Parsing, and Secrets

```
Lesson ID: J-03
Domain: 10-automation-operational-engineering
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Python 3.9+ with `ibm_db` / `ibm_db_dbi` or bounded `subprocess`)
Platform/Topology Notes:
  - Linux x86-64: `ibm_db` / `ibm_db_dbi` (DB-API 2.0) backed by IBM Data Server Driver (`clidriver`); `subprocess.run(..., timeout=..., start_new_session=True)`.
  - AIX / Windows: Identical Python `ibm_db_dbi` API; on Windows, use `CREATE_NEW_PROCESS_GROUP` instead of `os.killpg` when wrapping CLI subprocesses.
  - DPF / pureScale: Parameterize `MON_GET_*(-2)` queries cleanly in Python and aggregate/alert per `MEMBER` column in JSON output.
Required Authority: OS user with `ibm_db` / `db2profile` access; least-privilege DB monitoring/admin role.
Verification Status: Reference-checked against Python 3 & IBM `ibm_db` driver documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Replace brittle text-scraping shell scripts with clean, structured **Python 3** automation using **`ibm_db_dbi`** (DB-API 2.0 with **parameterized `?` queries**, **connect/query timeouts**, and **context-managed transactions**) or bounded **`subprocess.run(timeout=...)`** (for Db2 CLI tools like `db2pd` / `db2ckbkp`), loading secrets safely from protected files/env/vaults and emitting structured **JSON**.

**When to use:** Monitoring exporters, automated health reports, configuration auditors, API backends, or multi-database fleet orchestration (`J-06`).

**Safest first step:** Always bind SQL parameters using `?` placeholders (`cur.execute("SELECT ... WHERE TABSCHEMA = ?", ("APP",))`)—**never** build SQL via Python f-strings!—and enforce explicit `CONNECTTIMEOUT` + `QUERYTIMEOUT` on every driver connection.

---

## 2. Learn the Concept

### Python Db2 Automation Architecture: Driver (`ibm_db_dbi`) vs. Subprocess CLI

Python gives Db2 engineers two complementary interfaces: **native SQL driver (`ibm_db_dbi`)** for structured queries/DDL/DML, and **bounded `subprocess.run()`** for OS-level Db2 tools that have no SQL equivalent (`db2pd`, `db2ckbkp`, `db2ckrst`, `db2level`).

```mermaid
flowchart LR
    Py["Python 3 Automation Script\n(Secrets from Vault/Env/0600 File)"]
    
    subgraph SQLPath["1. SQL & MON_GET_* Path (ibm_db_dbi)"]
        Conn["ibm_db_dbi.connect()\nCONNECTTIMEOUT=10; QUERYTIMEOUT=30"]
        Param["Parameterized SQL (?)\nZero SQL Injection!"]
        Conn --> Param
    end

    subgraph CLIPath["2. Host Utility Path (subprocess.run)"]
        Sub["subprocess.run(['db2pd', ...],\ntimeout=20, capture_output=True,\nstart_new_session=True)"]
        KillPG["On TimeoutExpired:\nos.killpg(proc.pid, SIGKILL)"]
        Sub -.-> KillPG
    end

    Out["Structured JSON Output / Metrics"]
    Py --> SQLPath --> Out
    Py --> CLIPath --> Out
```

### Critical Python Engineering Rules:
1. **Why `ibm_db_dbi` Beats `subprocess` + `db2 -x` for SQL:**
   - Parsing fixed-width CLP text with `awk` breaks whenever a column has spaces or wraps! `ibm_db_dbi` returns typed Python tuples/dicts directly (`int`, `float`, `datetime`, `Decimal`).
   - Supports **parameterized `?` binding** (eliminating SQL injection and stopping `PCKCACHESZ` literal bloat!).
   - Sets driver-level **`CONNECTTIMEOUT=10`** and **`SQL_ATTR_QUERY_TIMEOUT`** natively!
2. **Handling `subprocess.TimeoutExpired` Cleanly:** When wrapping host binaries (`db2pd`, `db2diag`, `db2ckbkp`), pass `timeout=20` and `start_new_session=True` (via `Popen` + `communicate(timeout=...)`), so if a timeout hits, `os.killpg(p.pid, signal.SIGKILL)` reaps the entire process group with zero orphan children!
3. **Secret Hygiene:** Read credentials from environment variables injected by systemd/vault (`os.environ["DB2_MON_PWD"]`), a `0600` config file outside Git, or interactive `getpass.getpass()`. Never hardcode passwords or print the full DSN connection string into logs or tracebacks!

---

## 3. Choose an Approach

| Task | Recommended Python Mechanism | Avoid |
|---|---|---|
| **Querying `SYSCAT.*` or `MON_GET_*`** | `ibm_db_dbi.connect(...)` + `?` placeholders | Calling `subprocess.run("db2 ...")` and parsing text columns with regex |
| **Running `db2pd`, `db2ckbkp`, `db2level`** | `subprocess.run(["db2pd", ...], shell=False, timeout=20, check=False)` | `shell=True` with f-strings (command injection risk!) |
| **Passing credentials** | `os.environ` / Vault / `getpass` + redacted error logging | Hardcoding `PWD=secret` in `.py` files or logging raw DSN on exception |
| **Output format** | Structured `json.dumps(...)` (`stdout` for data, `stderr` for diagnostics) | Unstructured `print()` prose that downstream tools cannot parse |

---

## 4. Understand the Lifecycle

```
[ 1. Load Config & Secrets (Fail Fast if Missing) ]
[ 2. Open Connection with CONNECTTIMEOUT (try/finally or contextlib.closing) ]
[ 3. Execute Parameterized SQL (?) with Query Timeout ]
[ 4. Transform Rows -> Typed JSON (Convert Decimal/Datetime cleanly) ]
[ 5. Commit/Rollback & Close Connection Cleanly ]
```

---

## 5. Do the Work

### Branch 1: Query `MON_GET_TABLESPACE` via `ibm_db_dbi` + Parameterized SQL to JSON
*Target:* Python 3 Script on Linux Host  
*Identity:* `db2inst1` or app monitoring user  
*Required Authority:* `SYSMON`

#### Step 1: Precheck Python Driver Availability
```bash
python3 -c "import ibm_db_dbi; print('ibm_db_dbi OK')" 2>/dev/null || echo "Install ibm_db via pip/venv"
```

#### Step 2: Author Safe Python Collector (`/tmp/tbsp_metrics.py`)
```python
#!/usr/bin/env python3
"""Collect Db2 tablespace utilization as JSON with timeouts and parameterized SQL."""
import json
import os
import sys
from datetime import datetime, timezone

import ibm_db
import ibm_db_dbi


def get_dsn() -> str:
    host = os.environ.get("DB2_HOST", "127.0.0.1")
    port = os.environ.get("DB2_PORT", "50000")
    db = os.environ.get("DB2_NAME", "LABDB")
    user = os.environ["DB2_USER"]
    pwd = os.environ["DB2_PWD"]
    return (
        f"DATABASE={db};HOSTNAME={host};PORT={port};PROTOCOL=TCPIP;"
        f"UID={user};PWD={pwd};CONNECTTIMEOUT=10;"
    )


def collect_tablespaces(schema_filter: str = "") -> list[dict]:
    conn = None
    try:
        raw_conn = ibm_db.connect(get_dsn(), "", "")
        # Set query timeout (seconds) at connection level
        ibm_db.set_option(raw_conn, {ibm_db.SQL_ATTR_QUERY_TIMEOUT: 20}, 1)
        conn = ibm_db_dbi.Connection(raw_conn)

        sql = """
            SELECT MEMBER, TBSP_NAME, TBSP_STATE,
                   TBSP_TOTAL_SIZE_KB, TBSP_USED_SIZE_KB,
                   CAST(TBSP_UTILIZATION_PERCENT AS DOUBLE) AS UTIL_PCT
            FROM TABLE(MON_GET_TABLESPACE(?, -2))
            ORDER BY MEMBER, UTIL_PCT DESC
        """
        cur = conn.cursor()
        cur.execute(sql, (schema_filter,))
        cols = [d[0].lower() for d in cur.description]
        return [dict(zip(cols, row)) for row in cur.fetchall()]
    finally:
        if conn is not None:
            conn.close()


if __name__ == "__main__":
    try:
        rows = collect_tablespaces("")
        payload = {
            "collected_at_utc": datetime.now(timezone.utc).isoformat(),
            "status": "ok",
            "tablespaces": rows,
        }
        print(json.dumps(payload, indent=2))
    except KeyError as exc:
        print(json.dumps({"status": "config_error", "missing_env": str(exc)}), file=sys.stderr)
        sys.exit(2)
    except Exception as exc:
        # Never print raw DSN/password in exception output!
        print(json.dumps({"status": "error", "detail": str(exc)}), file=sys.stderr)
        sys.exit(1)
```

---

### Branch 2: Safe Bounded Subprocess Wrapper for Host CLI Tools (`db2pd` / `db2ckbkp`)
```python
import os
import signal
import subprocess


def run_bounded_cli(cmd: list[str], timeout_sec: int = 20) -> tuple[int, str, str]:
    """Run a host CLI command safely with process-group kill on timeout (shell=False)."""
    proc = subprocess.Popen(
        cmd,
        stdout=subprocess.PIPE,
        stderr=subprocess.PIPE,
        text=True,
        start_new_session=True,
    )
    try:
        out, err = proc.communicate(timeout=timeout_sec)
        return proc.returncode, out, err
    except subprocess.TimeoutExpired:
        os.killpg(proc.pid, signal.SIGKILL)
        out, err = proc.communicate()
        return 124, out, f"Timed out after {timeout_sec}s: {err}"
```

#### Step 3: Expected Result
- `collect_tablespaces` outputs clean JSON with typed numbers and zero SQL injection risk.
- Any timeout kills the entire subprocess group cleanly and returns structured error code `124`.

#### Step 4: Rollback / Escalation Boundary
```bash
rm -f /tmp/tbsp_metrics.py
unset DB2_HOST DB2_PORT DB2_NAME DB2_USER DB2_PWD
```
- **Escalation boundary:** Read-only collector; if authentication fails (`SQL30082N`), do **not** loop-retry (to avoid PAM account lockout)—verify secret rotation in the vault/`EnvironmentFile` and escalate to IAM/DBA.

---

## 6. Worked Example

### Realistic Scenario: Safe JSON Output & Redacted Error Handling
Running `/tmp/tbsp_metrics.py` with `DB2_USER` / `DB2_PWD` injected via protected systemd `EnvironmentFile`:

```json
{
  "collected_at_utc": "2026-12-10T18:22:10.441200+00:00",
  "status": "ok",
  "tablespaces": [
    {
      "member": 0,
      "tbsp_name": "USERSPACE1",
      "tbsp_state": "NORMAL",
      "tbsp_total_size_kb": 131072,
      "tbsp_used_size_kb": 49152,
      "util_pct": 37.5
    },
    {
      "member": 0,
      "tbsp_name": "SYSCATSPACE",
      "tbsp_state": "NORMAL",
      "tbsp_total_size_kb": 131072,
      "tbsp_used_size_kb": 90112,
      "util_pct": 68.75
    }
  ]
}
```

**Interpretation:**
- Structured JSON feeds cleanly into dashboards, Slack webhooks, or Prometheus exporters without fragile `awk` column parsing.
- If the database is unreachable, `except Exception` catches the driver error cleanly without dumping `PWD=...` into logs!

---

## 7. Diagnose Problems

### Issue 1: `ImportError: libdb2.so.1: cannot open shared object file` in Python
- **Symptom:** Running `python3 tbsp_metrics.py` from cron or systemd fails immediately importing `ibm_db`, even though it worked in interactive SSH!
- **Evidence Collection:**
  ```bash
  ldd "$(python3 -c 'import ibm_db; print(ibm_db.__file__)')" | grep "not found"
  ```
- **Diagnostic Signature:** `libdb2.so.1 => not found` because `LD_LIBRARY_PATH` lacks `clidriver/lib` or `~/sqllib/lib64`.
- **Root Cause:** Non-interactive cron/systemd didn't source `db2profile` or set `LD_LIBRARY_PATH` (or Python 3.8+ `os.add_dll_directory` on Windows).
- **Safe Correction:**
  1. Ensure `ibm_db` uses its bundled `clidriver`, OR set `LD_LIBRARY_PATH=/home/db2inst1/sqllib/lib64` explicitly in the systemd unit `Environment=` directive!
- **Recheck:** Run `python3 -c "import ibm_db_dbi"` inside a clean `env -i` test shell.
- **Unsafe Fix to Avoid:** Never copy `libdb2.so.1` into `/usr/lib64/` manually—fix `LD_LIBRARY_PATH` or `clidriver` installation cleanly.

### Issue 2: Python `subprocess.run(..., shell=True)` Command Injection & Orphan Children
- **Symptom:** Passing a user-supplied backup path or table name into `subprocess.run(f"db2ckbkp {path}", shell=True)` allows shell metacharacters (`;`, `$()`, backticks) to execute arbitrary commands, and timeouts leave child processes running!
- **Evidence Collection:** Audit Python calls for `shell=True` and missing `start_new_session=True`.
- **Diagnostic Signature:** `shell=True` combined with string interpolation.
- **Root Cause:** Invoking `/bin/sh -c` interprets untrusted characters and creates an extra intermediate shell PID that ignores `proc.kill()` on timeout.
- **Safe Correction:** Always pass an explicit argument list `["db2ckbkp", "-h", path]` with **`shell=False`** (the default!) and `start_new_session=True` + `os.killpg()` on timeout!
- **Recheck:** Test with a filename containing spaces or `$` and verify literal handling without shell execution.
- **Unsafe Fix to Avoid:** Never sanitize shell strings manually with regexes when `shell=False` + list args completely eliminates shell parsing!

---

## 8. Practice

### Guided Lab: Verify Safe `subprocess` Timeout Group Kill & Mock JSON Output

#### Lab Objectives:
1. Test `run_bounded_cli` with `shell=False` and `start_new_session=True` against a slow child (`sleep 10`).
2. Verify `os.killpg` reaps the child cleanly upon `TimeoutExpired`.
3. Verify JSON serialization and clean exit codes.

#### Step-by-Step Procedure:
```bash
python3 - << 'EOF'
import json, os, signal, subprocess

def run_bounded(cmd, timeout_sec=2):
    proc = subprocess.Popen(
        cmd, stdout=subprocess.PIPE, stderr=subprocess.PIPE,
        text=True, start_new_session=True
    )
    try:
        out, err = proc.communicate(timeout=timeout_sec)
        return {"rc": proc.returncode, "out": out.strip(), "err": err.strip()}
    except subprocess.TimeoutExpired:
        os.killpg(proc.pid, signal.SIGKILL)
        proc.communicate()
        return {"rc": 124, "out": "", "err": f"Timeout after {timeout_sec}s"}

print("Fast check:", json.dumps(run_bounded(["echo", "db2_ok"], 5)))
print("Timeout check:", json.dumps(run_bounded(["sleep", "10"], 1)))
EOF
```

**Expected Result:** Prints `rc: 0` for `echo` and `rc: 124` within 1 second for `sleep 10`, with zero lingering child processes.

#### Safe Failure Drill:
Verify credential-redacted error handling when a required secret environment variable (`DB2_PWD`) is missing, and confirm zero lingering child processes after `TimeoutExpired`:
```bash
python3 - << 'EOF'
import json, os, sys
try:
    _ = os.environ["DB2_MISSING_SECRET_DRILL"]
except KeyError as exc:
    print(json.dumps({"status": "config_error", "missing_env": str(exc)}))
EOF
ps -ef | grep "[s]leep 10" || echo "Confirmed: zero lingering sleep child processes"
```

#### Cleanup / Reset:
```bash
rm -f /tmp/tbsp_metrics.py
unset DB2_HOST DB2_PORT DB2_NAME DB2_USER DB2_PWD 2>/dev/null || true
```
*(In-memory Python lab; no database objects or files persist.)*

#### Explanation:
Running subprocesses with `shell=False` and `start_new_session=True` allows `os.killpg(proc.pid, signal.SIGKILL)` to terminate the entire child process group on `TimeoutExpired`, preventing orphan processes. Failing fast on missing environment secrets with redacted JSON avoids leaking DSNs or credentials into logs.

---

## 9. Check Understanding

1. **Why is `ibm_db_dbi` with `?` parameter binding superior to `subprocess.run("db2 -x ...")` for querying Db2 from Python?**  
   *Answer:* `ibm_db_dbi` eliminates SQL injection via `?` bind parameters, avoids package cache thrashing, preserves exact numeric/datetime types without fragile whitespace/column text parsing, and natively enforces `CONNECTTIMEOUT` and `SQL_ATTR_QUERY_TIMEOUT`.

2. **Why should `subprocess.Popen(..., start_new_session=True)` + `os.killpg()` be used instead of `proc.kill()` when timing out shell/CLI wrappers?**  
   *Answer:* If the invoked CLI spawns child worker processes, `proc.kill()` only terminates the parent PID, leaving orphaned children running in the background. `start_new_session=True` places the command into its own process group so `os.killpg(proc.pid, signal.SIGKILL)` terminates the entire process tree cleanly.

3. **How can a Python Db2 script accidentally leak credentials even when secrets aren't hardcoded in source code?**  
   *Answer:* By catching an `ibm_db` connection exception and logging the full DSN string (or local variables in a verbose stack trace) to stdout/stderr/files, or by passing `PWD=...` inside `subprocess` CLI arguments!

---

## 10. Look It Up Later

### Python Automation Quick Reference:
- [ ] Always use `ibm_db_dbi` with `?` placeholders (`cur.execute(sql, (param,))`).
- [ ] Set `CONNECTTIMEOUT=10;` in DSN and `ibm_db.set_option(raw_conn, {ibm_db.SQL_ATTR_QUERY_TIMEOUT: 20}, 1)`.
- [ ] For CLI tools (`db2pd`, `db2ckbkp`): `shell=False` list args + `start_new_session=True` + `os.killpg()` on `TimeoutExpired`.
- [ ] Load credentials from `os.environ` / Vault / `0600` files—never log raw DSN strings!

### Related Lessons:
- [J-01: Bash/ksh for Db2: Quoting, Exit Codes, and Secrets](J-01-bash-ksh-db2-quoting-exit-codes-secrets.md)
- [J-04: Idempotent Automation and Ambiguous Timeout Handling](J-04-idempotent-automation-ambiguous-timeouts.md)
- [J-06: Fleet Automation, Canaries, Concurrency Limits, and Rollback](J-06-fleet-automation-canaries-concurrency-rollback.md)

### Authoritative References:
- [GitHub / IBM: python-ibmdb (`ibm_db` and `ibm_db_dbi`) documentation](https://github.com/ibmdb/python-ibmdb)
- [PyPI: ibm-db Python driver](https://pypi.org/project/ibm-db/)
- [Python 3 Documentation: `subprocess` management](https://docs.python.org/3/library/subprocess.html)
- [IBM Documentation: db2pd - Monitor and troubleshoot database command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2pd-monitor-troubleshoot-database)
