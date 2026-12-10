# Domain J: Automation and Operational Engineering

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (Bash 5.x / Ksh, Python 3.x + `ibm_db`, `systemd` timers, Ansible/fleet runners).  
> **Target Audience:** Database Reliability Engineers (DBREs), Automation Engineers, and Senior DBAs building production-safe scripts, collectors, scheduled jobs, and multi-host fleet tooling.

---

## Overview

Fragile ad-hoc DBA scripts cause outages when `set -e` aborts on benign CLP `SQL0100W` (`rc=1`), when an unguarded cron job hangs and stacks 50 overlapping `db2pd` processes, when passwords leak in `ps -ef` process arguments, or when a fleet automation script blasts a broken `DB CFG` update across 40 production instances simultaneously. Domain J transforms DBA scripting into resilient operational engineering: strict exit-code handling, `flock`/`timeout` bounding, parameterized Python `ibm_db`, idempotency under ambiguous timeouts, `systemd` timer scheduling, and canary-gated fleet rollouts.

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [J-01](J-01-bash-ksh-db2-quoting-exit-codes-secrets.md) | Bash/ksh for Db2: quoting, environment, exit codes, signals, and secret handling | `set -euo pipefail`, `db2profile`, CLP `rc=0/1/2/4/8`, `trap`, secret hygiene | Reference-checked |
| [J-02](J-02-safe-shell-runbooks-collectors-bounded-scope.md) | Safe shell runbooks and collectors with bounded scope and partial-failure handling | `flock`, `timeout`, isolated DB loops, `--dry-run`, structured logging | Reference-checked |
| [J-03](J-03-python-automation-ibm-db-timeouts-secrets.md) | Python automation: subprocesses, drivers/CLI, timeouts, parsing, and secrets | `ibm_db_dbi`, `subprocess.run(timeout=...)`, parameterized `?` SQL, JSON output | Reference-checked |
| [J-04](J-04-idempotent-automation-ambiguous-timeouts.md) | Testable, idempotent administrative automation and ambiguous timeout handling | Check-then-act idempotency, SQLSTATE retries, post-timeout state checks | Reference-checked |
| [J-05](J-05-scheduling-alerting-dashboards-credentials.md) | Scheduling, alerting, dashboards, credentials, retries, and operational reports | `systemd` timers vs `cron`, secret stores, deduplicated alerts, reports | Reference-checked |
| [J-06](J-06-fleet-automation-canaries-concurrency-rollback.md) | Fleet automation, canaries, concurrency limits, per-target results, and rollback | Canary -> waves, `max_workers`, circuit breakers, per-target JSON, rollback | Reference-checked |

---

## Suggested Progression

1. Master Db2 CLP exit codes (`0/1/2/4/8`), shell quoting, `db2profile`, and secret safety in **J-01**.
2. Guard shell runbooks and collectors with `flock`, `timeout`, `--dry-run`, and partial-failure handling in **J-02**.
3. Write structured Python automation using `ibm_db_dbi` and bounded subprocesses in **J-03**.
4. Engineer idempotent DDL/config workflows and ambiguous-timeout reconciliation in **J-04**.
5. Replace brittle crons with `systemd` timers, secret stores, and deduplicated operational alerts in **J-05**.
6. Deploy changes safely across Db2 fleets using canaries, concurrency caps, and circuit breakers in **J-06**.
