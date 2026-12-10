# J-05: Scheduling, Alerting, Dashboards, Credentials, Retries, and Operational Reports

```
Lesson ID: J-05
Domain: 10-automation-operational-engineering
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (`systemd` timers, `journalctl`, secret files / vaults)
Platform/Topology Notes:
  - Linux x86-64: `systemd` service + `.timer` units (recommended over legacy `cron`!) with `EnvironmentFile=`, `TimeoutStartSec=`, and `journald` logging.
  - AIX: `cron` (explicitly source `db2profile` inside every script since `cron` has minimal `PATH=/usr/bin:/bin`!).
  - Windows: Windows Task Scheduler running under dedicated gMSA / service account with explicit `db2cmd` env initialization.
Required Authority: OS `root` (to install `/etc/systemd/system/*.service` and `*.timer`, or user `systemd --user` / `crontab -e` for `db2inst1`).
Verification Status: Reference-checked against `systemd.timer` & IBM Db2 12.1 environment docs; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Schedule Db2 maintenance and observability collectors reliably using **`systemd` timers** (eliminating classic `cron` missing-`db2profile` failures), inject credentials safely via **`0600` `EnvironmentFile` or secret managers** (never plaintext in cron/Git), prevent alert storms via **deduplication & hysteresis**, and publish daily operational health reports.

**When to use:** Scheduling nightly backups, `RUNSTATS`, retention checks, SLI collectors (`E-06`), and morning DBA health digests.

**Safest first step:** Remember that **neither `cron` nor `systemd` loads `~/.bashrc` or `db2profile` automatically**—always verify scheduled jobs in a clean `env -i` shell and use `systemd` `TimeoutStartSec=` + `journalctl` for built-in timeout protection and structured logging!

---

## 2. Learn the Concept

### `systemd` Timers vs. Legacy `cron` & Credential Isolation

```mermaid
flowchart LR
    Timer["systemd .timer\n(OnCalendar=*-*-* 02:00:00\nRandomizedDelaySec=60)"] --> Service["systemd .service\nUser=db2inst1\nEnvironmentFile=/etc/db2/secrets.env (0600)\nTimeoutStartSec=1800"]
    Service --> Script["Collector / Backup Script\n(Sources db2profile explicitly)"]
    Script --> Journal["journalctl -u db2-health.service\n(Centralized Log + Exit Status)"]
    Script --> AlertMgr["Alert State Tracker\n(Deduplicate + 2-Breach Hysteresis)"]
    AlertMgr --> Ops["Pager / Slack / Daily HTML Digest"]
```

### Key Operational Concepts:
1. **Why `systemd` Timers Beat `cron` on RHEL/SLES Linux:**
   - **Resource Limits:** `cron` uses PAM defaults; `systemd` units explicitly enforce `LimitNOFILE=65536` (`A-02`) and cgroup memory/CPU caps.
   - **Built-in Timeouts & Single-Instance Guarantee:** A `systemd` `oneshot` service won't overlap itself if still running, and `TimeoutStartSec=300` automatically kills hung collectors!
   - **Observability:** `systemctl list-timers --all` shows exact `NEXT` and `LAST` run timestamps, and `journalctl -u <unit>` captures stdout/stderr with timestamps automatically!
2. **Credential Storage & Rotation:**
   - Local `db2inst1` jobs (backups, `db2pd`, `MON_GET_*` on local host) need **zero passwords**!
   - Remote Python/JDBC collectors read passwords from a `root`/`collector`-owned `chmod 600` `EnvironmentFile` (or HashiCorp Vault / AWS Secrets Manager / Kubernetes Secret) rotated cleanly without modifying `.py` or `.sh` code in Git.
3. **Alert Deduplication & Hysteresis (`State File`):**
   - If `/db2arch` crosses 85% at `02:00`, don't fire 60 identical Slack alerts between `02:00` and `03:00`! Store active alert state (`OK` vs `FIRING`) in a small local JSON/state file (or Alertmanager), page once on state transition `OK -> FIRING` (after 2–3 consecutive samples), and send one `RESOLVED` notice when fixed.

---

## 3. Choose an Approach

| Scheduling / Alerting Dimension | Recommended Approach | Legacy / Risky Approach |
|---|---|---|
| **Scheduler (RHEL 8/9, SLES 15)** | **`systemd` `.service` + `.timer`** | Bare `crontab -e` without lock/timeout |
| **Environment Initialization** | Explicit `. ~/sqllib/db2profile` + `EnvironmentFile=` | Assuming `~/.bashrc` is loaded |
| **Credential Storage** | `chmod 600` external `EnvironmentFile` or Secret Vault | Hardcoded passwords inside cron line or Git script |
| **Alert Firing Logic** | State-tracked (`OK -> FIRING -> RESOLVED`) + 2-sample hysteresis | Stateless `if pct > 80: send_email()` every minute |

---

## 4. Understand the Lifecycle

```
[ 1. Author Script (Self-contained, sources db2profile, emits JSON/exit code) ]
[ 2. Store Credentials Externally (chmod 600 EnvironmentFile, never in Git) ]
[ 3. Create systemd .service (User, TimeoutStartSec, EnvironmentFile) & .timer ]
[ 4. systemctl daemon-reload -> systemctl enable --now <job>.timer ]
[ 5. Verify with systemctl start <job>.service & journalctl -u <job>.service ]
```

---

## 5. Do the Work

### Branch 1: Deploy a `systemd` Timer & EnvironmentFile for Automated Db2 Health Reporting
*Target:* RHEL/Linux Host (`root` for `/etc/systemd/system`)  
*Identity:* `root` (install unit) executing as `User=db2inst1`  
*Required Authority:* OS `root` (or `systemctl --user` for non-root `db2inst1`)

#### Step 1: Precheck Target Script & Secure `EnvironmentFile`
```bash
# 1. Create protected directory for runtime env/secrets (owned by db2inst1, 0700/0600)
mkdir -p /etc/db2_ops
cat << 'EOF' > /etc/db2_ops/health.env
DB2INSTANCE=db2inst1
DB2_TARGET_DBS=LABDB
EOF
chown -R db2inst1:db2iadm1 /etc/db2_ops
chmod 700 /etc/db2_ops
chmod 600 /etc/db2_ops/health.env
```

#### Step 2: Scoped Execution — Create `systemd` Service & Timer Units
Create `/etc/systemd/system/db2-health-report.service`:
```ini
[Unit]
Description=IBM Db2 12.1 Daily Health & SLI Collector
After=network-online.target

[Service]
Type=oneshot
User=db2inst1
Group=db2iadm1
EnvironmentFile=/etc/db2_ops/health.env
LimitNOFILE=65536
TimeoutStartSec=300
ExecStart=/usr/local/bin/db2_health_report.sh --execute
StandardOutput=journal
StandardError=journal
```

Create `/etc/systemd/system/db2-health-report.timer`:
```ini
[Unit]
Description=Run Db2 Health Report Every 15 Minutes

[Timer]
OnCalendar=*:0/15
Persistent=true
RandomizedDelaySec=15

[Install]
WantedBy=timers.target
```

Enable and test:
```bash
systemctl daemon-reload
systemctl enable --now db2-health-report.timer
systemctl start db2-health-report.service
```

#### Step 3: Postcheck Verification
```bash
systemctl list-timers --all | grep db2-health-report
journalctl -u db2-health-report.service -n 30 --no-pager
```

#### Step 4: Rollback / Disable Boundary
```bash
systemctl disable --now db2-health-report.timer
```

---

### Branch 2: Hardened `crontab` Entry (Legacy Linux / AIX Systems)
When `systemd` timers are unavailable (e.g., AIX or legacy RHEL), harden `crontab -e` for `db2inst1` with explicit `PATH`, non-blocking `flock -n` (`J-02`), `timeout`, log rotation, and zero hardcoded secrets:
```cron
# Run every 15 minutes with lock + timeout + explicit db2profile inside script
SHELL=/bin/bash
PATH=/usr/local/bin:/usr/bin:/bin
*/15 * * * * /usr/bin/flock -n /tmp/db2_health.lock /usr/bin/timeout -k 5 120 /home/db2inst1/scripts/db2_health_report.sh --execute >> /home/db2inst1/logs/health_cron.log 2>&1
```
- **Verify & Rollback:** List active cron entries with `crontab -l`; comment out the line (`crontab -e`) if the job must be paused during maintenance.

---

## 6. Worked Example

### Realistic Scenario: Troubleshooting a Cron Job That "Works Manually, Fails in Cron"
A DBA schedules `/home/db2inst1/scripts/check_log.sh` in `crontab -e`, yet every night it fails silently.

```bash
# Inspect cron log / mail:
/home/db2inst1/scripts/check_log.sh: line 4: db2: command not found

# Test script the exact way cron executes it (empty env!):
[db2inst1@db2node01 ~]$ env -i HOME=/home/db2inst1 PATH=/usr/bin:/bin /home/db2inst1/scripts/check_log.sh
/home/db2inst1/scripts/check_log.sh: line 4: db2: command not found

# Fix: Explicitly source db2profile inside check_log.sh AND migrate to systemd timer:
#   set +u; source /home/db2inst1/sqllib/db2profile; set -u
# Retest under clean env -i:
[db2inst1@db2node01 ~]$ env -i HOME=/home/db2inst1 PATH=/usr/bin:/bin /home/db2inst1/scripts/check_log.sh
OK: LABDB log utilization = 12.40%
```

**Interpretation:**
- `env -i PATH=/usr/bin:/bin` reproduced the exact non-interactive `cron`/`systemd` environment instantly!
- Sourcing `~/sqllib/db2profile` explicitly inside the script fixed `PATH`, `DB2INSTANCE`, and `LD_LIBRARY_PATH`.

---

## 7. Diagnose Problems

### Issue 1: Alert Storm Pages On-Call 60 Times for One Single Incident
- **Symptom:** Every 1-minute collector check sends a brand-new PagerDuty alert while `/db2arch` sits at 86% for an hour.
- **Evidence Collection:** Review collector alert script logic for state tracking.
- **Diagnostic Signature:** Alert sender executes unconditionally on every breach (`if util > 85: send_page()`).
- **Root Cause:** Stateless alerting lacks **deduplication** and **cooldown/state transitions**.
- **Safe Correction:** Track alert state (`OK` vs `FIRING` + last notified timestamp) in a local state file or Alertmanager: fire on `OK -> FIRING` (after 2 consecutive breaches), suppress duplicates for `cooldown` (e.g. 60 min), and emit one `RESOLVED` message on `FIRING -> OK`.
- **Recheck:** Simulate 5 consecutive breaches in test; verify exactly **1** `FIRING` alert is emitted.
- **Unsafe Fix to Avoid:** Never fix alert storms by raising the `/db2arch` threshold from `85%` to `99%`—you will receive zero warning before `SQL0964C`!

### Issue 2: Credential Rotation Breaks 12 Hardcoded Scripts Across Hosts
- **Symptom:** Security rotates `svc_mon` password, and 12 different monitoring scripts crash with `SQL30082N rc=24`.
- **Evidence Collection:** `grep -rn "svc_mon" /home/db2inst1/scripts/`.
- **Diagnostic Signature:** Passwords duplicated inside script source files.
- **Root Cause:** Credentials were embedded in code instead of centralized in a single `0600` `EnvironmentFile`, keystore, or vault!
- **Safe Correction:** Centralize remote credentials into one `chmod 600` secret file (or Vault agent template) and use local OS trusted IPC (`db2inst1`) wherever the collector runs locally on the DB server.
- **Recheck:** Rotate test credential in one `EnvironmentFile`, restart/trigger timer, and verify clean auth.
- **Unsafe Fix to Avoid:** Never set passwords to "Never Expire" across unmonitored hardcoded scripts as an excuse to avoid centralized secret management.

---

## 8. Practice

### Guided Lab: Verify Clean `env -i` Execution and Build a State-Tracked Alert Check

#### Lab Objectives:
1. Test a Db2 health command inside a stripped `env -i` shell simulating `cron`/`systemd`.
2. Build a tiny stateful alert check demonstrating `OK -> FIRING -> RESOLVED` deduplication.

#### Step-by-Step Procedure:
```bash
# 1. Create a self-contained health script
cat << 'EOF' > /tmp/lab_j05_health.sh
#!/usr/bin/env bash
set -euo pipefail
set +u; . "${HOME}/sqllib/db2profile"; set -u
db2 get instance
EOF
chmod 700 /tmp/lab_j05_health.sh

# 2. Test under stripped cron/systemd-like environment!
env -i HOME="${HOME}" PATH="/usr/bin:/bin" /tmp/lab_j05_health.sh
```

**Expected Result:** Script runs cleanly inside `env -i` with minimal `PATH` because `db2profile` is sourced explicitly.

#### Safe Failure Drill:
1. Reproduce the classic `cron`/`systemd` missing-profile failure (`rc=127`) without touching production timers:
   ```bash
   env -i HOME="${HOME}" PATH="/usr/bin:/bin" bash -c 'db2 get instance' || echo "Reproduced missing env failure (rc=$?)"
   ```
2. Verify stateful alert deduplication logic (fires once after 2 consecutive breaches, suppresses duplicate 3rd breach):
   ```bash
   python3 - << 'EOF'
state = {"breaches": 0, "status": "OK"}
for sample in [88, 90, 91, 70]:
    if sample > 85:
        state["breaches"] += 1
        if state["breaches"] >= 2 and state["status"] == "OK":
            state["status"] = "FIRING"
            print(f"sample={sample}: EMIT FIRING ALERT")
        else:
            print(f"sample={sample}: SUPPRESS (breaches={state['breaches']}, status={state['status']})")
    else:
        if state["status"] == "FIRING":
            print(f"sample={sample}: EMIT RESOLVED ALERT")
        state = {"breaches": 0, "status": "OK"}
EOF
   ```

#### Cleanup / Reset:
```bash
rm -f /tmp/lab_j05_health.sh
db2 terminate >/dev/null 2>&1 || true
```
*(No persistent `systemd` units or `/etc/db2_ops` files were modified in this lab.)*

#### Explanation:
`env -i HOME=... PATH=/usr/bin:/bin` replicates the bare non-interactive environment used by `cron` and `systemd`, proving that explicit `db2profile` sourcing is required. Tracking `breaches` and `status` (`OK -> FIRING -> RESOLVED`) eliminates alert storms while preserving hysteresis.

---

## 9. Check Understanding

1. **Why do Db2 scripts tested interactively in SSH frequently fail with `db2: command not found` when scheduled via `cron` or `systemd`?**  
   *Answer:* Non-interactive schedulers do not load `~/.bashrc` or `~/.bash_profile`, running with a bare `PATH=/usr/bin:/bin` and no `DB2INSTANCE`. Every scheduled script must explicitly source `~<instance>/sqllib/db2profile` (and can be verified using `env -i`).

2. **What operational advantages do `systemd` `.timer` + `.service` units provide over traditional `cron`?**  
   *Answer:* `systemd` units enforce explicit resource limits (`LimitNOFILE=65536`), built-in execution timeouts (`TimeoutStartSec=`), automatic non-overlapping `oneshot` behavior, clean `EnvironmentFile=` secret separation, and unified `journalctl` logging.

3. **How do you eliminate alert storms during a sustained threshold breach without blinding on-call?**  
   *Answer:* Implement **hysteresis** (require 2–3 consecutive breaches before firing) and **stateful deduplication** (notify once on `OK -> FIRING`, suppress repeats during cooldown, and notify once on `FIRING -> OK`).

---

## 10. Look It Up Later

### Scheduling & Reporting Quick Reference:
- [ ] Test non-interactive env: `env -i HOME=$HOME PATH=/usr/bin:/bin /path/to/script.sh`.
- [ ] `systemd` timer check: `systemctl list-timers --all`.
- [ ] View job logs: `journalctl -u <unit>.service -n 50 --no-pager`.
- [ ] Always include `LimitNOFILE=65536`, `TimeoutStartSec=`, and `EnvironmentFile=` (`chmod 600`).

### Related Lessons:
- [A-02: Linux Identity, Permissions, and Limits](../01-host-linux-readiness/A-02-linux-identity-permissions-limits.md)
- [E-06: Db2/OS Observability, Metric Definitions, and Alerts](../05-monitoring-diagnostics/E-06-db2-os-observability-metrics-alerts.md)
- [J-01: Bash/ksh for Db2: Quoting, Exit Codes, and Secrets](J-01-bash-ksh-db2-quoting-exit-codes-secrets.md)

### Authoritative References:
- [IBM Documentation: MON_GET_DATABASE table function](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
- [freedesktop.org: `systemd.exec` manual (`EnvironmentFile`, `LimitNOFILE`, `User`/`Group`)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)
- [freedesktop.org: `systemd.timer` and `systemd.service` manuals](https://www.freedesktop.org/software/systemd/man/)
