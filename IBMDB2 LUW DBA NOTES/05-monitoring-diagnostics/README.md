# Domain E: Monitoring, Diagnostics, and Incident Evidence

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (single-member instance `db2inst1`, database `LABDB`).  
> **Target Audience:** Database Administrators, SREs, and Incident Commanders who must triage live incidents, preserve volatile shared-memory evidence before restarting, parse diagnostic logs, and define actionable SLIs and alerts.

---

## Overview

During a production database incident, the worst mistake an engineer can make is blindly running `db2stop force` or `kill -9` before capturing volatile state. Once `db2sysc` terminates, active lock graphs, latch holders, running SQL text, and EDU stacks disappear. Domain E builds disciplined observability: knowing when to use lock-free `db2pd` vs SQL `MON_GET_*` functions vs asynchronous `EVENT MONITOR` families, how to mine `db2diag.log` and trigger `db2fodc`, and how to measure database and OS metrics accurately without alert fatigue.

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [E-01](E-01-incident-scope-timeline-baseline-evidence.md) | Incident scope, timeline, baseline, and evidence quality | Severity triage, non-destructive evidence capture, UTC timelines, restart avoidance | Reference-checked |
| [E-02](E-02-db2diag-nfy-diagnostic-signatures-fodc.md) | db2diag.log, notification logs, diagnostic signatures, and FODC | `db2diag` CLI filtering, `.nfy`, `DIAGLEVEL`/`DIAGSIZE`, `db2fodc` | Reference-checked |
| [E-03](E-03-db2pd-mon-get-snapshots.md) | db2pd, monitor table functions, and snapshots | Latch-free `db2pd` vs SQL `MON_GET_*` vs deprecated legacy snapshots | Reference-checked |
| [E-04](E-04-connections-applications-uow-long-running.md) | Connections, applications, agents, transactions, and long-running work | `LIST APPLICATIONS`, `MON_GET_UNIT_OF_WORK`, `FORCE APPLICATION`, rollback tracking | Reference-checked |
| [E-05](E-05-event-monitors-targets-lifecycle-ue.md) | Event-monitor families, targets, lifecycle, storage, and interpretation | `LOCKING`/`UOW`/`ACTIVITIES`, `TABLE`/`UE`/`FILE`, `EVMON_FORMAT_UE_TO_TABLES` | Reference-checked |
| [E-06](E-06-db2-os-observability-metrics-alerts.md) | Db2/OS observability, metric definitions, alerts, and operational reporting | Hit ratios, log space %, lock wait, sort overflow, alert hysteresis | Reference-checked |

---

## Suggested Progression

1. Establish the non-destructive incident evidence mindset and UTC timeline discipline in **E-01**.
2. Learn to filter `db2diag.log`, notification logs, and invoke `db2fodc` in **E-02**.
3. Contrast latch-free `db2pd` against SQL `MON_GET_*` and legacy snapshots in **E-03**.
4. Track active connections, identify oldest uncommitted UOWs, and safely intervene with `FORCE APPLICATION` in **E-04**.
5. Capture historical deadlocks and expensive SQL using Event Monitors (`UE` tables and `EVMON_FORMAT_UE_TO_TABLES`) in **E-05**.
6. Build robust, hysteresis-aware Db2 + OS SLIs and alerting reports in **E-06**.
