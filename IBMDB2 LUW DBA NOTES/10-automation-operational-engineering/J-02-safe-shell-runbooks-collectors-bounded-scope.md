# J-02: Safe Shell Runbooks and Collectors with Bounded Scope and Partial-Failure Handling

```
Lesson ID: J-02
Domain: 10-automation-operational-engineering
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Multi-DB / Single-Instance Host)
Platform/Topology Notes:
  - Linux x86-64: `flock -n` (non-blocking lockfile), `timeout` (SIGTERM -> SIGKILL grace), per-DB isolation loop, `--dry-run` flag.
  - AIX: Use `mkdir` atomic lock directory (if `flock` unavailable) and `perl -e 'alarm ...'` or GNU coreutils `timeout`.
  - DPF / pureScale: Bound `db2_all` / `rah` loops with per-member timeouts so one dead node doesn't hang the entire collector!
Required Authority: `db2inst1` (or read-only monitoring user for collectors).
Verification Status: Reference-checked against Linux `util-linux`/`coreutils` & IBM Db2 12.1 docs; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Build production-safe shell **collectors** (read-only metrics/evidence) and **runbooks** (scoped state changes) that never pile up overlapping cron runs (**`flock -n`**), never hang forever on a wedged database (**`timeout`**), isolate failures per database so 1 down DB doesn't skip the other 9 (**partial-failure accounting**), and support **`--dry-run`** before mutating state.

**When to use:** Automated health collectors, scheduled `RUNSTATS`/log-check scripts, multi-database maintenance loops, or incident data gatherers.

**Safest first step:** Wrap every scheduled Db2 script in **`flock -n /tmp/<job>.lock`** and wrap every `db2` / `db2pd` invocation in **`timeout --kill-after=5s 30s`** so a single hung database never snowballs into 100 stuck processes!

---

## 2. Learn the Concept

### Preventing Collector Pile-Ups & Partial-Failure Blindness

```mermaid
flowchart TD
    Start["Cron / Systemd Trigger"] --> Lock{"1. Acquire Non-Blocking Lock\nflock -n /tmp/job.lockfile"}
    Lock -->|"Lock Held (Previous Run Stuck!)"| Skip["Log Warning & Exit Cleanly\n(Zero Process Pile-Up!)"]
    Lock -->|"Lock Acquired"| Loop["2. Loop Over Explicit Target List\n(e.g. LABDB, BILLDB, RPTDB)"]
    Loop --> DB["3. Bounded Per-DB Action:\ntimeout -k 5 30 db2pd -db $DB ..."]
    DB -->|"Success"| Ok["Record OK + Increment pass_cnt"]
    DB -->|"Timeout (124) / Error"| Fail["Log Structured Error + Increment fail_cnt\nCONTINUE to next DB!"]
    Ok --> Next{"More DBs?"}
    Fail --> Next
    Next -->|"Yes"| DB
    Next -->|"No"| Summary["4. Emit Final Summary\nExit 1 ONLY if fail_cnt > 0!"]
```

### Critical Operational Engineering Rules:
1. **Read-Only Collector vs. Mutating Runbook:** Never mix silent metrics collection with unexpected state-changing mutations (`FORCE APPLICATION`, `ALTER`, `PRUNE`). Mutating runbooks must require explicit `--execute` (defaulting to `--dry-run`!) and print exact target + action before executing.
2. **Non-Blocking Mutex (`flock -n`):** If a 1-minute monitoring collector hits a hung database and has no lock guard, cron spawns a new process every minute—within an hour, 60 hung `db2` processes exhaust `MAX_COORDAGENTS` or OS `nproc`! `flock -n` exits immediately if the previous run is still active.
3. **Bounded `timeout` (`-k 5s 30s`):** `timeout 30s db2 ...` sends `SIGTERM` at 30s, and `--kill-after=5s` sends `SIGKILL` at 35s if the CLI refuses to exit. **Important:** When `timeout` kills a CLP subprocess, remember `db2bp` backend may still linger—pair with `db2 terminate` or prefer `db2pd` / Python `ibm_db` timeouts (`J-03`)!
4. **Partial-Failure Isolation:** If `DB_A` is stopped (`SQL1032N` / `SQL1013N`), a loop that aborts on the first error fails to check or back up `DB_B` through `DB_Z`! Catch per-target failures in an array, continue processing healthy targets, and exit non-zero at the end with a clear summary!

---

## 3. Choose an Approach

| Reliability Guard | Tool / Flag | What It Prevents |
|---|---|---|
| **Prevent overlapping runs** | `flock -n /tmp/<name>.lock` | Process/agent snowballs during slowdowns or hangs |
| **Prevent infinite hangs** | `timeout -k 5 30 <cmd>` | Collector stalling indefinitely on hung TCP/latch |
| **Prevent silent half-runs** | Per-DB `rc` tracking + summary | One offline dev DB skipping backups/checks on 9 prod DBs |
| **Prevent accidental mutations** | `--dry-run` default / `--execute` gate | Operator running a purge/reorg script against wrong DB |

---

## 4. Understand the Lifecycle

```
[ 1. Parse Args (--dry-run / --execute, explicit DB list) ]
[ 2. Acquire flock -n mutex lock ]
[ 3. Precheck Instance Running & Target Discovery ]
[ 4. Bounded Per-Target Loop (timeout + error isolation) ]
[ 5. Structured Log Summary (OK count, Failed list) -> Exit Code ]
```

---

## 5. Do the Work

### Branch 1: Build a Bounded Multi-DB Diagnostic Collector & Dry-Run Runbook
*Target:* Linux Shell (`bash`)  
*Identity:* `db2inst1`  
*Required Authority:* `SYSMON` (collector); `DBADM` (mutating runbook)

#### Step 1: Precheck Binaries, Profile, and Existing Lock State
```bash
command -v flock timeout db2pd
ls -l "${HOME}/sqllib/db2profile"
fuser /tmp/db2_bounded_collect.lock 2>/dev/null || echo "No active lock holder"
```

#### Step 2: Author Bounded Collector (`/tmp/db2_bounded_collect.sh`)
```bash
#!/usr/bin/env bash
set -euo pipefail

DRY_RUN=true
if [[ "${1:-}" == "--execute" ]]; then DRY_RUN=false; fi

LOCK_FILE="/tmp/db2_bounded_collect.lock"
exec 9>"${LOCK_FILE}"
if ! flock -n 9; then
    echo "$(date -u +%FT%TZ) WARN previous run still active; skipping." >&2
    exit 0
fi

set +u; source "${HOME}/sqllib/db2profile"; set -u

# Discover local cataloged databases (or accept explicit list)
mapfile -t DBS < <(db2 list db directory | awk -F= '/Database alias/{gsub(/ /,"",$2); print $2}' | sort -u)

ok_cnt=0
fail_dbs=()

for db in "${DBS[@]}"; do
    ts="$(date -u +%FT%TZ)"
    if [[ "${DRY_RUN}" == "true" ]]; then
        echo "${ts} DRY-RUN would inspect db=${db} via timeout 20s db2pd -db ${db} -logs"
        ((ok_cnt++)) || true
        continue
    fi

    rc=0
    timeout -k 5 20 db2pd -db "${db}" -logs >/dev/null 2>&1 || rc=$?
    if (( rc == 0 )); then
        echo "${ts} INFO db=${db} status=OK"
        ((ok_cnt++)) || true
    else
        echo "${ts} ERROR db=${db} status=FAILED rc=${rc}" >&2
        fail_dbs+=("${db}(rc=${rc})")
    fi
done

echo "$(date -u +%FT%TZ) SUMMARY ok=${ok_cnt} failed=${#fail_dbs[@]} targets=[${fail_dbs[*]:-none}]"
(( ${#fail_dbs[@]} == 0 ))
```

#### Step 3: Test Both Dry-Run and Execute Modes
```bash
chmod 700 /tmp/db2_bounded_collect.sh

# 1. Default safe dry-run
/tmp/db2_bounded_collect.sh

# 2. Live bounded execution
/tmp/db2_bounded_collect.sh --execute
```

#### Step 4: Expected Result
- Default invocation prints exact planned commands without touching Db2.
- `--execute` runs `timeout 20 db2pd` per DB, isolates any inactive/missing DB into `fail_dbs`, finishes all healthy DBs, and returns exit code `0` (all OK) or `1` (partial failure summary).

#### Step 5: Rollback / Escalation Boundary
```bash
rm -f /tmp/db2_bounded_collect.sh
# Remove lockfile ONLY when no collector PID holds it:
fuser /tmp/db2_bounded_collect.lock 2>/dev/null || rm -f /tmp/db2_bounded_collect.lock
```
- **Escalation boundary:** If multiple databases return `rc=124` (timeout) or `db2pd` stalls, stop scheduling new runs, inspect `ps -ef | grep db2pd` and `db2diag -H 15m`, and escalate to the on-call DBA before running any mutating runbook with `--execute`.

---

## 6. Worked Example

### Realistic Scenario: Isolating 1 Deactivated Database Without Skipping Production DBs
An instance hosts 3 databases: `BILLDB` (Active), `DEV_OLD` (Deactivated), and `ORDDB` (Active).

```text
[db2inst1@db2node01 ~]$ /tmp/db2_bounded_collect.sh --execute
2026-12-10T18:10:01Z INFO db=BILLDB status=OK
2026-12-10T18:10:02Z ERROR db=DEV_OLD status=FAILED rc=255
2026-12-10T18:10:02Z INFO db=ORDDB status=OK
2026-12-10T18:10:02Z SUMMARY ok=2 failed=1 targets=[DEV_OLD(rc=255)]
```

**Interpretation:**
- `DEV_OLD` failed (`rc=255` because database wasn't activated in shared memory for `db2pd`), yet the collector **did not abort** before checking `ORDDB`!
- The structured `SUMMARY` line gives monitoring tools both exact counts (`ok=2 failed=1`) and the failing target (`DEV_OLD`), exiting `1` to flag the partial failure.

---

## 7. Diagnose Problems

### Issue 1: Hung Cron Job Exhausts `MAX_COORDAGENTS` Overnight
- **Symptom:** A 1-minute health check script had no `flock` or `timeout`; at 01:00 AM one database hung for 30 minutes, and cron spawned 30 parallel copies, hitting `SQL1224N`!
- **Evidence Collection:**
  ```bash
  ps -ef | grep -E "db2_check|db2bp"
  ```
- **Diagnostic Signature:** Dozens of identical script PIDs stacked in `ps -ef`.
- **Root Cause:** Missing mutex lock (`flock -n`) and missing execution bound (`timeout`).
- **Safe Correction:** Kill stuck script tree cleanly (`pkill -f db2_check.sh` + `db2 terminate`), then wrap the script in `exec 9>lockfile; flock -n 9` and `timeout -k 5 30`.
- **Recheck:** Launch two copies back-to-back in test; confirm the second exits cleanly with `WARN previous run still active`.
- **Unsafe Fix to Avoid:** Never raise `MAX_COORDAGENTS` to 5,000 just to absorb stacked runaway cron jobs!

### Issue 2: `timeout` Leaves Orphan `db2bp` Backend Process Behind
- **Symptom:** Wrapping `db2 "SELECT ..."` in `timeout 10` kills the frontend `db2` binary, yet `db2 list applications` shows the session still running inside Db2!
- **Evidence Collection:**
  ```bash
  ps -ef | grep db2bp
  db2 list applications show detail
  ```
- **Diagnostic Signature:** `db2` frontend received `SIGTERM`, while detached `db2bp` backend stayed connected!
- **Root Cause:** The Db2 CLP forks a background `db2bp` process that isn't always killed by a simple signal to the frontend `db2` process.
- **Safe Correction:**
  1. For read-only monitoring on the host, prefer **`db2pd`** (no `db2bp`, no SQL agent!).
  2. When using SQL with strict query timeouts, prefer **Python `ibm_db` with `SQL_ATTR_QUERY_TIMEOUT` (`J-03`)** or run `timeout` in its own process group (`setsid` / kill process group, or set `WLM` `ACTIVITYTOTALTIME` threshold!).
- **Recheck:** Confirm zero lingering `AppHandle` in `LIST APPLICATIONS` after timeout fires.
- **Unsafe Fix to Avoid:** Never `kill -9 db2sysc` to clear lingering `db2bp` agents—use `FORCE APPLICATION (<handle>)`!

---

## 8. Practice

### Guided Lab: Verify `flock -n` Mutex Contention and `timeout` Guarding

#### Lab Objectives:
1. Test `flock -n` mutual exclusion by holding a lock in Terminal 1 and running the collector in Terminal 2.
2. Test `timeout -k 2 3` on a simulated slow command (`sleep 10`).
3. Verify partial-failure loop continuity.

#### Step-by-Step Procedure:
```bash
# 1. Simulate a busy lock in background for 5 seconds
( flock -x 9; sleep 5 ) 9>/tmp/lab_j02.lock &

# 2. Attempt non-blocking lock immediately (should skip cleanly!)
flock -n /tmp/lab_j02.lock echo "Acquired!" || echo "Skipped cleanly: lock busy"

# 3. Wait for background lock to finish
wait

# 4. Test timeout exit code (expect rc=124)
rc=0; timeout -k 2 2 sleep 10 || rc=$?
echo "Timeout exited with rc=${rc} (124 = timed out)"
```

**Expected Result:** `flock -n` skips immediately while locked, and `timeout` terminates the slow task cleanly with `rc=124`.

#### Safe Failure Drill:
Verify partial-failure isolation across two targets where one database alias is intentionally invalid (`NO_SUCH_DB`) and one is valid (`LABDB`):
```bash
fail_cnt=0
for db in NO_SUCH_DB LABDB; do
    rc=0; timeout -k 2 5 db2pd -db "${db}" -logs >/dev/null 2>&1 || rc=$?
    if (( rc == 0 )); then
        echo "INFO db=${db} status=OK"
    else
        echo "WARN db=${db} status=FAILED rc=${rc} (isolated; continuing)"
        ((fail_cnt++)) || true
    fi
done
echo "Total isolated failures: ${fail_cnt}"
```

#### Cleanup / Reset:
```bash
rm -f /tmp/lab_j02.lock
```
*(Read-only lab; confirm no background `sleep` or `db2pd` test process remains.)*

#### Explanation:
`flock -n` prevents overlapping cron/scheduler runs from piling up when a previous collector stalls, while `timeout -k 2 2` bounds each per-target call so a single unresponsive database returns `rc=124` and is recorded in `fail_dbs` without blocking checks on healthy databases.

---

## 9. Check Understanding

1. **Why must scheduled Db2 collectors use `flock -n` (non-blocking) rather than plain `flock` (blocking)?**  
   *Answer:* Plain `flock` waits in queue indefinitely until the previous run finishes. If a cron fires every minute while a job hangs, dozens of queued bash shells still accumulate in memory and burst simultaneously once the lock clears. **`flock -n`** skips immediately if the prior run is still holding the lock.

2. **Why is `db2pd` safer inside `timeout` collectors than `db2 "SELECT ..."`?**  
   *Answer:* `db2pd` is a self-contained binary reading shared memory directly—killing it leaves zero database sessions behind. Killing the `db2` CLP frontend leaves its detached `db2bp` backend and SQL `db2agent` running unless explicitly terminated or timed out via `SQL_ATTR_QUERY_TIMEOUT` / WLM.

3. **What is the purpose of a `--dry-run` default on state-changing DBA runbooks?**  
   *Answer:* Defaulting to `--dry-run` prints the exact target databases, objects, and commands that *would* execute without changing any state, catching typos, wrong host inventories, or unexpected matches before requiring an explicit `--execute` flag.

---

## 10. Look It Up Later

### Bounded Shell Runbook Quick Reference:
- [ ] Non-blocking mutex: `exec 9>/tmp/<job>.lock; flock -n 9 || exit 0`.
- [ ] Bounded command: `timeout -k 5 30 <cmd>` (`rc=124` on timeout).
- [ ] Partial failure: Catch per-DB `rc`, log `ERROR db=...`, continue loop, emit `SUMMARY`, exit non-zero if `fail_cnt > 0`.
- [ ] Mutating runbooks: Require explicit `--execute` (default `--dry-run`).

### Related Lessons:
- [E-01: Incident Scope, Timeline, Baseline, and Evidence Quality](../05-monitoring-diagnostics/E-01-incident-scope-timeline-baseline-evidence.md)
- [J-01: Bash/ksh for Db2: Quoting, Exit Codes, and Secrets](J-01-bash-ksh-db2-quoting-exit-codes-secrets.md)
- [J-03: Python Automation (`ibm_db`, Timeouts, Secrets)](J-03-python-automation-ibm-db-timeouts-secrets.md)

### Authoritative References:
- [Linux man-pages: flock(1) and timeout(1)](https://man7.org/linux/man-pages/)
- [IBM Documentation: db2pd - Monitor and troubleshoot database command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2pd-monitor-troubleshoot-database)
