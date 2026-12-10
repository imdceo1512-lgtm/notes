# J-06: Fleet Automation, Canaries, Concurrency Limits, Per-Target Results, and Rollback

```
Lesson ID: J-06
Domain: 10-automation-operational-engineering
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Fleet orchestration via Python `ThreadPoolExecutor` / Ansible)
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Fleet rollout patterns (`canary -> wave 1 -> wave N`), bounded concurrency (`max_workers` / `serial`), circuit breakers, and per-target JSON receipts.
  - DPF / pureScale / HADR: Never patch or change Primary and Standby in the same parallel batch! Group targets by failure domain / HADR role (Standbys in Wave 1 -> Primaries in Wave 2)!
Required Authority: Orchestration controller credentials + scoped per-target `SYSADM`/`DBADM` automation role.
Verification Status: Reference-checked against SRE canary & Ansible/Python fleet patterns; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Roll out configuration updates, schema DDL, or maintenance across dozens of Db2 instances/databases safely using **Canary-First gating**, **Concurrency Caps (`max_workers` / `serial`)**, **Failure-Domain / HADR-Aware Waves**, **Circuit Breakers (`max_failure_pct`)**, **Structured Per-Target Results (`ok`/`failed`/`skipped`)**, and **Automated Rollback Hooks**.

**When to use:** Pushing `DB`/`DBM CFG` baselines, deploying WLM policies, auditing compliance, or rolling out patches across a fleet of 5 to 500+ Db2 servers.

**Safest first step:** Never run `ansible ... -f 50` or an unbounded loop across all production hosts at once—always target a **non-prod or single-canary instance first**, verify health metrics (`db2diag`, `MON_GET_*`), and gate each production wave with a hard failure circuit breaker!

---

## 2. Learn the Concept

### Canary-Wave-Circuit-Breaker Fleet Rollout Architecture

A single typo in a global script pushed concurrently across 40 production hosts causes a simultaneous company-wide outage. Fleet engineering enforces progressive blast-radius control:

```mermaid
flowchart TD
    Inv["Fleet Inventory\n(Tagged: env=dev/prod, role=standby/primary)"] --> Canary["Stage 1: Canary Target (1 Host)\nApply Change + Smoke Check"]
    Canary -->|"Canary Fails!"| Abort["HALT & Trigger Rollback on Canary\n(Wave 1..N Never Touched!)"]
    Canary -->|"Canary Healthy"| W1["Stage 2: Wave 1 (Small Batch, e.g. Standbys)\nConcurrency Cap: max_workers=3"]
    W1 --> CB{"Circuit Breaker Check:\nFailed % > Threshold (e.g. 10%)?"}
    CB -->|"Breached!"| Halt["STOP Rollout Immediately!\nEmit Per-Target JSON + Optional Rollback"]
    CB -->|"Healthy"| W2["Stage 3: Wave 2 (Remaining Targets)\nConcurrency Cap: max_workers=5"]
    W2 --> Report["Final Per-Target JSON Receipt\n(ok / changed / failed / skipped)"]
```

### Critical Fleet Engineering Rules:
1. **Canary Gate:** Run on 1 designated canary database first, wait for post-change verification (smoke SQL + `db2diag` zero new errors), and require either explicit approval or automated health pass before proceeding to Wave 1.
2. **HADR / Cluster-Aware Wave Grouping:** Never put an HADR Primary and its Standby in the **same parallel wave** (especially for restarts or deferred changes!). Always roll through **Standbys in Wave 1**, verify health, then **Primaries in Wave 2**.
3. **Concurrency Cap (`max_workers` / Ansible `serial`):** Bound parallel execution (e.g., `max_workers=4`) so you don't saturate shared NAS/backup storage, jumpbox memory, or LDAP/KDC servers!
4. **Circuit Breaker (`stop_on_failures`):** If 1 out of 3 targets in Wave 1 fails unexpectedly, **stop the rollout immediately** instead of breaking Wave 2 and Wave 3! Mark remaining targets `skipped` in the per-target JSON audit report.
5. **Rollback Hook:** Every fleet job stores each target's pre-change value (`prev_value`) so the rollback hook only touches targets that actually `changed=True`!

---

## 3. Choose an Approach

| Fleet Mechanism | Recommended Design | Dangerous Antipattern |
|---|---|---|
| **Rollout Order** | **Canary (1) -> Wave 1 (Standbys) -> Wave 2 (Primaries)** | `for host in all_prod_hosts` (all at once) |
| **Concurrency** | Bounded pool (`max_workers=4` / Ansible `serial: "20%"`) | Unbounded `xargs -P 0` or `forks=100` |
| **Error Handling** | Circuit breaker halts remaining waves + marks `skipped` | Ignoring per-host errors and pushing all waves |
| **Audit Trail** | Structured JSON per-target (`host`, `status`, `prev`, `new`, `duration_ms`) | Scrolling unstructured terminal stdout |

---

## 4. Understand the Lifecycle

```
[ 1. Load Tagged Inventory & Filter Scope (--env prod --limit canary) ]
[ 2. Execute Canary -> Run Health Gate -> Pass/Fail ]
[ 3. Execute Bounded Waves (max_workers=N) -> Capture Pre-State per Target ]
[ 4. Evaluate Circuit Breaker Between Waves ]
[ 5. On Breach: Halt Remaining Waves -> Trigger Rollback on Changed Targets ]
[ 6. Emit Complete Per-Target JSON Summary ]
```

---

## 5. Do the Work

### Branch 1: Python Canary + Bounded Wave Fleet Runner with Circuit Breaker
*Target:* Orchestration Controller (Python 3)  
*Identity:* Automation runner user  
*Required Authority:* Scoped target SSH / Db2 admin role

#### Step 1: Precheck Controller, Wave Grouping, and Dry-Run Scope
```bash
python3 --version
# Confirm inventory separates wave 0 (canary), wave 1 (standbys), and wave 2 (primaries)
# Always execute with dry_run=True first before setting dry_run=False
```

#### Step 2: Author Fleet Rollout Engine (`/tmp/fleet_rollout.py`)
```python
#!/usr/bin/env python3
"""Canary-gated, concurrency-bounded Db2 fleet rollout simulator with circuit breaker."""
from concurrent.futures import ThreadPoolExecutor, as_completed
import json
import sys
import time


def apply_target(target: dict, desired_val: int, dry_run: bool) -> dict:
    """Apply idempotent change to a single target (replace stub with ibm_db/SSH call)."""
    t0 = time.monotonic()
    name = target["name"]
    # Simulate an injected failure on target 'prod-db-03' to test circuit breaker!
    if target.get("simulate_fail"):
        return {
            "target": name, "wave": target["wave"], "status": "failed",
            "changed": False, "error": "SQL1032N Database manager not started",
            "duration_ms": int((time.monotonic() - t0) * 1000),
        }
    prev_val = target["current_val"]
    changed = (prev_val != desired_val)
    if changed and not dry_run:
        target["current_val"] = desired_val
    return {
        "target": name, "wave": target["wave"], "status": "ok",
        "changed": changed, "prev": prev_val, "new": desired_val if not dry_run else prev_val,
        "duration_ms": int((time.monotonic() - t0) * 1000),
    }


def rollback_changed(results: list[dict], inventory_map: dict) -> list[dict]:
    rb_log = []
    for r in results:
        if r["status"] == "ok" and r["changed"]:
            t = inventory_map[r["target"]]
            t["current_val"] = r["prev"]
            rb_log.append({"target": r["target"], "reverted_to": r["prev"]})
    return rb_log


def run_fleet(inventory: list[dict], desired_val: int, max_workers: int = 2,
              max_failures: int = 1, dry_run: bool = True) -> dict:
    inv_map = {t["name"]: t for t in inventory}
    waves = sorted({t["wave"] for t in inventory})  # e.g. [0=canary, 1=standbys, 2=primaries]
    all_results, aborted = [], False

    for wave in waves:
        wave_targets = [t for t in inventory if t["wave"] == wave]
        if aborted:
            for t in wave_targets:
                all_results.append({"target": t["name"], "wave": wave, "status": "skipped", "changed": False})
            continue

        with ThreadPoolExecutor(max_workers=max_workers) as pool:
            futs = {pool.submit(apply_target, t, desired_val, dry_run): t for t in wave_targets}
            for fut in as_completed(futs):
                all_results.append(fut.result())

        failures = sum(1 for r in all_results if r["status"] == "failed")
        if failures >= max_failures:
            aborted = True

    rb = rollback_changed(all_results, inv_map) if (aborted and not dry_run) else []
    return {"dry_run": dry_run, "aborted": aborted, "results": all_results, "rollbacks": rb}


if __name__ == "__main__":
    inv = [
        {"name": "canary-01", "wave": 0, "current_val": 15},
        {"name": "stby-01",   "wave": 1, "current_val": 15},
        {"name": "stby-02",   "wave": 1, "current_val": 30},
        {"name": "prod-db-03","wave": 1, "current_val": 15, "simulate_fail": True},
        {"name": "prim-01",   "wave": 2, "current_val": 15},
        {"name": "prim-02",   "wave": 2, "current_val": 15},
    ]
    report = run_fleet(inv, desired_val=30, max_workers=2, max_failures=1, dry_run=False)
    print(json.dumps(report, indent=2))
    sys.exit(1 if report["aborted"] else 0)
```

#### Step 3: Execute & Observe Circuit Breaker + Automatic Rollback
```bash
python3 /tmp/fleet_rollout.py || echo "Fleet halted cleanly by circuit breaker (rc=$?)"
```

#### Step 4: Expected Result
- Wave `0` (`canary-01`) succeeds (`changed=True`).
- Wave `1` hits `simulate_fail` on `prod-db-03` -> Circuit Breaker trips (`aborted=True`).
- Wave `2` (`prim-01`, `prim-02`) is **completely `skipped`** (protected!).
- `rollback_changed` automatically reverts `canary-01` and `stby-01` back to `15` (leaving `stby-02`, which was already `30`, untouched!).

#### Step 5: Rollback / Escalation Boundary
```bash
rm -f /tmp/fleet_rollout.py
```
- **Escalation boundary:** When `aborted=True`, do **not** manually force Wave 2 targets; preserve the JSON receipt (`results` + `rollbacks`), verify `rollback_changed` reverted only `changed=True` targets, and escalate to the change owner with the failed target's `db2diag` logs.

---

### Branch 2: Bulk Multi-Server Health-Check Collector (Read-Only SSH Fleet Audit)
*Use when:* Checking **CPU/swap, disk space %, active DBs, log utilization, HADR state, and recent `db2diag` errors** across 10–200 Db2 servers safely with bounded concurrency and per-host timeout isolation.
```python
#!/usr/bin/env python3
"""Read-only bounded SSH bulk health collector across a fleet of Db2 servers."""
from concurrent.futures import ThreadPoolExecutor, as_completed
import json
import subprocess

REMOTE_CMD = r"""
set -u
. ~/sqllib/db2profile >/dev/null 2>&1 || true
HOST=$(hostname -s)
CPU_IDLE=$(vmstat 1 2 | awk 'NR==4{print $15}')
SWAP_OUT=$(vmstat 1 2 | awk 'NR==4{print $8}')
MAX_FS=$(df -hP /db2data /db2log /db2arch 2>/dev/null | awk 'NR>1{gsub(/%/,"",$5); if($5+0>m) m=$5+0} END{print m+0}')
DB2_UP=$(pgrep -c db2sysc || true)
DIAG_ERR=$(db2diag -H 1h -level "Severe,Error" -count 2>/dev/null || echo 0)
echo "${HOST}|cpu_idle=${CPU_IDLE}|so=${SWAP_OUT}|max_fs_pct=${MAX_FS}|db2sysc=${DB2_UP}|diag_err_1h=${DIAG_ERR}"
"""

def check_host(host: str) -> dict:
    cmd = ["ssh", "-o", "BatchMode=yes", "-o", "ConnectTimeout=5", f"db2inst1@{host}", "bash", "-s"]
    try:
        p = subprocess.run(cmd, input=REMOTE_CMD, text=True, capture_output=True, timeout=20)
        return {"host": host, "status": "ok" if p.returncode == 0 else "error",
                "output": p.stdout.strip(), "stderr": p.stderr.strip()}
    except subprocess.TimeoutExpired:
        return {"host": host, "status": "timeout", "output": "", "stderr": "SSH/remote check exceeded 20s"}

# Example invocation with bounded pool (max_workers=5 prevents jumpbox/LDAP storm):
# hosts = [h.strip() for h in open("servers.txt") if h.strip() and not h.startswith("#")]
# with ThreadPoolExecutor(max_workers=5) as pool:
#     report = [f.result() for f in as_completed([pool.submit(check_host, h) for h in hosts])]
# print(json.dumps(report, indent=2))
```
- **Safety boundary:** Strictly read-only (`BatchMode=yes` prevents hanging on password prompts, `max_workers=5` protects jumpboxes/LDAP, and `timeout=20` isolates unreachable hosts without stalling the rest of the fleet).

---

## 6. Worked Example

### Realistic Scenario: Circuit Breaker Saves Production Primaries During Wave 1
Output from the fleet rollout run above:

```json
{
  "dry_run": false,
  "aborted": true,
  "results": [
    {"target": "canary-01", "wave": 0, "status": "ok", "changed": true, "prev": 15, "new": 30},
    {"target": "stby-01",   "wave": 1, "status": "ok", "changed": true, "prev": 15, "new": 30},
    {"target": "stby-02",   "wave": 1, "status": "ok", "changed": false, "prev": 30, "new": 30},
    {"target": "prod-db-03","wave": 1, "status": "failed", "changed": false, "error": "SQL1032N"},
    {"target": "prim-01",   "wave": 2, "status": "skipped", "changed": false},
    {"target": "prim-02",   "wave": 2, "status": "skipped", "changed": false}
  ],
  "rollbacks": [
    {"target": "canary-01", "reverted_to": 15},
    {"target": "stby-01",   "reverted_to": 15}
  ]
}
```

**Interpretation:**
- Every target's exact state (`ok`, `failed`, `skipped`), `changed` boolean, and rollback action is recorded cleanly in JSON.
- Because Primaries were isolated in `wave: 2`, zero production Primary databases were impacted!

---

## 7. Diagnose Problems

### Issue 1: Unbounded Ansible / Parallel SSH Storm Crashes Jumpbox or LDAP
- **Symptom:** Running a fleet collector across 200 Db2 hosts with `forks=200` causes SSSD/LDAP timeouts and `Too many open files` on the controller!
- **Evidence Collection:** Check controller `ulimit -n` and `ansible.cfg` `forks` / `serial`.
- **Diagnostic Signature:** 200 concurrent SSH + PAM auth bursts overwhelm authentication servers.
- **Root Cause:** Missing concurrency cap (`max_workers` / `forks`).
- **Safe Correction:** Cap concurrency (`max_workers=5..10` or Ansible `forks=10` + `serial: [1, 5, 20]`).
- **Recheck:** Re-run fleet collector and confirm stable controller load and 0 SSH timeouts.
- **Unsafe Fix to Avoid:** Never run unbounded `&` background loops in Bash (`for h in $HOSTS; do ssh $h ... & done; wait`).

### Issue 2: Rollback Script Blindly Overwrites Unchanged Databases
- **Symptom:** After a circuit breaker halts a rollout, a naive rollback script forces every host back to `15`, accidentally reverting `stby-02` which was *supposed* to stay at `30`!
- **Evidence Collection:** Compare pre-change `prev` state vs `changed` flag in JSON receipt.
- **Diagnostic Signature:** Rollback ignored `changed == false`.
- **Root Cause:** Rollback applied a hardcoded static value rather than reverting only `changed == True` targets to their recorded `prev` values.
- **Safe Correction:** Always capture `prev` per target before mutating, and rollback **only** items where `changed == True`.
- **Recheck:** Verify `stby-02` (`changed=False`) was omitted from `rollbacks`.
- **Unsafe Fix to Avoid:** Never execute a fleet-wide hardcoded rollback value without checking each target's pre-change receipt!

---

## 8. Practice

### Guided Lab: Run and Modify the Canary + Circuit-Breaker Fleet Simulator

#### Lab Objectives:
1. Run the fleet simulator in `--dry-run` mode first (zero changes).
2. Trigger a circuit-breaker abort in Wave 1 and verify Wave 2 (`prim-*`) stays `skipped`.
3. Inspect the per-target JSON receipt and rollback output.

#### Step-by-Step Procedure:
```bash
# Run the quick inline Python verification
python3 - << 'EOF'
import json
from concurrent.futures import ThreadPoolExecutor

def run_wave(targets, dry_run=True):
    return [{"name": t, "status": "dry_run" if dry_run else "ok"} for t in targets]

print(json.dumps({"canary": run_wave(["canary-01"], True), "wave1": run_wave(["stby-01", "stby-02"], True)}, indent=2))
EOF
```

**Expected Result:** Clean JSON receipt separating canary from wave execution under dry-run mode.

#### Safe Failure Drill:
Simulate a circuit-breaker trip in Wave 1 (`stby-fail` returns `failed`) and confirm Wave 2 (`prim-01`) stays `skipped` while rollback only reverts `changed=True` targets (`canary-01`):
```bash
python3 - << 'EOF'
import json
inv = [
    {"name": "canary-01", "wave": 0, "val": 15},
    {"name": "stby-ok",   "wave": 1, "val": 30},
    {"name": "stby-fail", "wave": 1, "val": 15, "fail": True},
    {"name": "prim-01",   "wave": 2, "val": 15},
]
desired = 30
results, aborted = [], False
for w in sorted({t["wave"] for t in inv}):
    for t in [x for x in inv if x["wave"] == w]:
        if aborted:
            results.append({"target": t["name"], "wave": w, "status": "skipped", "changed": False})
        elif t.get("fail"):
            results.append({"target": t["name"], "wave": w, "status": "failed", "changed": False})
            aborted = True
        else:
            chg = (t["val"] != desired)
            results.append({"target": t["name"], "wave": w, "status": "ok", "changed": chg, "prev": t["val"]})
rollbacks = [{"target": r["target"], "revert_to": r["prev"]} for r in results if r["status"] == "ok" and r["changed"]]
print(json.dumps({"aborted": aborted, "results": results, "rollbacks": rollbacks}, indent=2))
EOF
```

#### Cleanup / Reset:
```bash
rm -f /tmp/fleet_rollout.py
```
*(In-memory Python simulation; no live Db2 databases or inventory files were altered.)*

#### Explanation:
Separating targets into `canary -> standbys -> primaries` waves with a strict failure circuit breaker guarantees that a Wave 1 failure halts the rollout before touching any Wave 2 primary, and tracking `changed` + `prev` prevents rollback from overwriting targets like `stby-ok` that were already at `30`.

---

## 9. Check Understanding

1. **Why should HADR Primary and Standby hosts never be placed into the same parallel fleet rollout wave?**  
   *Answer:* If a change requires a restart, hits a bug, or triggers an outage, patching both Primary and Standby concurrently takes down the entire HA pair at once! Rolling through Standbys in Wave 1 (with health verification) and Primaries in Wave 2 guarantees continuous availability.

2. **What is the role of a Circuit Breaker (`max_failures` / `stop_on_failure_pct`) in fleet automation?**  
   *Answer:* A circuit breaker monitors wave failure rates and immediately halts subsequent waves (marking them `skipped`) when failures exceed a tight threshold—preventing a systemic bug from cascading across the rest of the production fleet.

3. **Why must fleet rollback logic only revert targets where `changed == True` using their recorded `prev` value?**  
   *Answer:* Targets that were already compliant (`changed == False`) or had custom pre-existing values would be silently corrupted if a naive rollback overwrote the entire fleet with one hardcoded value.

---

## 10. Look It Up Later

### Fleet Automation Quick Reference:
- [ ] **Order:** Canary (1) -> Wave 1 (Standbys) -> Wave 2 (Primaries).
- [ ] **Concurrency:** Cap `max_workers` / Ansible `serial` & `forks`.
- [ ] **Circuit Breaker:** Halt remaining waves when failures breach threshold; mark remaining `skipped`.
- [ ] **Receipts:** Emit per-target JSON (`target`, `status`, `changed`, `prev`, `new`, `duration_ms`).
- [ ] **Rollback:** Revert *only* `changed=True` targets to recorded `prev`.

### Related Lessons:
- [I-01: Production Change Design, Blast Radius, and Rollback](../09-change-upgrades-migration-architecture/I-01-production-change-design-blast-radius-rollback.md)
- [J-03: Python Automation (`ibm_db`, Timeouts, Secrets)](J-03-python-automation-ibm-db-timeouts-secrets.md)
- [J-04: Idempotent Automation and Ambiguous Timeout Handling](J-04-idempotent-automation-ambiguous-timeouts.md)

### Authoritative References:
- [Ansible Documentation: Rolling updates (`serial`) and error handling (`max_fail_percentage`)](https://docs.ansible.com/)
- [Google SRE Book: Canarying and Safe Rollouts](https://sre.google/books/)
- [IBM Documentation: db2diag - Logs analysis tool](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2diag-logs-analysis-tool)
- [IBM Documentation: MON_GET_DATABASE table function - Get database metrics](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
