# Domain G: HA/DR, Replication, and Topology Operations

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (Primary + Standby HADR topology, Q/SQL Replication, plus distinct DPF and pureScale operational tracks).  
> **Target Audience:** Senior DBAs, Availability Engineers, and Enterprise Architects designing and operating high availability, disaster recovery, data replication, and multi-node Db2 clusters.

---

## Overview

High Availability (HA), Disaster Recovery (DR), and Backup solve **three different failure domains**. Confusing them—such as thinking HADR protects against an accidental `DROP TABLE`—leads directly to unrecoverable data loss. Domain G establishes clear failure-domain engineering, teaches HADR synchronization modes (`SYNC`, `NEARSYNC`, `ASYNC`, `SUPERASYNC`), planned vs. forced takeover gates with split-brain fencing, HADR transport vs. replay delay triage, Q/SQL Replication (kept cleanly separate from IBM InfoSphere CDC), and dedicated operational playbooks for DPF and pureScale.

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [G-01](G-01-ha-dr-backup-failure-domains-sla.md) | HA versus DR versus backup, failure domains, and service restoration objectives | Failure domains, why HADR is not a backup, SLA/RPO/RTO alignment | Reference-checked |
| [G-02](G-02-hadr-roles-states-sync-modes-queues.md) | HADR roles, states, synchronization modes, queues, and guarantees | `SYNC`/`NEARSYNC`/`ASYNC`/`SUPERASYNC`, `PEER`/`REMOTE_CATCHUP`, `READS ON STANDBY` | Reference-checked |
| [G-03](G-03-hadr-setup-takeover-reintegration-failback.md) | HADR setup, planned takeover, forced takeover gates, reintegration, and failback | Setup, planned takeover, `BY FORCE` fencing, reintegration vs reinit, failback | Reference-checked |
| [G-04](G-04-hadr-delay-transport-replay-diagnosis.md) | HADR delay, log transport/replay diagnosis, and safe remediation | Transport vs replay gap, spooling, `READS ON STANDBY` replay lock blocking | Reference-checked |
| [G-05](G-05-q-replication-sql-replication-cdc.md) | Q Replication and SQL Replication operations; keep CDC as a distinct product track | `asncap`/`asnapply`, MQ queues, `asnclp`, InfoSphere CDC product distinction | Reference-checked |
| [G-06](G-06-dpf-purescale-operations-failures-labs.md) | Separate DPF and pureScale architecture, command scope, failures, and labs | DPF (`db2_all`, `REDISTRIBUTE`, skew) vs pureScale (`db2instance`, `db2cluster`, CF, GBP) | Reference-checked |

---

## Suggested Progression

1. Map outage failure domains to HA, DR, and Immutable Backup layers in **G-01**.
2. Master HADR synchronization modes, states, and buffer/spool mechanics in **G-02**.
3. Execute HADR setup, zero-data-loss planned takeover, split-brain-safe forced takeover, and failback in **G-03**.
4. Isolate transport bottlenecks from standby replay stalls in **G-04**.
5. Operate Q/SQL Replication pipelines and distinguish IBM InfoSphere CDC in **G-05**.
6. Manage DPF multi-partition and pureScale active-active cluster operations separately in **G-06**.
