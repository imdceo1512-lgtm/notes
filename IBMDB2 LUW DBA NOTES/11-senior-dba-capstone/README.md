# Domain K: Senior DBA Scenarios and Capstone

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (Integrating Domains A–J across live incident triage, multi-path recovery, HA/DR & upgrade decision gates, and enterprise architecture).  
> **Target Audience:** Advancing DBAs preparing for senior/principal Db2 LUW operational ownership and live P1 incident command.

---

## Overview

Real production outages and architecture reviews rarely arrive neatly labeled "Topic C-04" or "Topic F-07." A single P1 incident might present as application timeouts caused simultaneously by an archive mount full (`A-04`/`F-01`), an idle uncommitted batch pinning logs (`E-04`), and a cascading lock chain (`H-05`). Similarly, a recovery drill tests whether you can stay calm under RTO pressure without triggering an irreversible `ROLLFORWARD COMPLETE` mistake (`F-09`).

Domain K brings all 10 prior domains together in four realistic senior-level practicums and an enterprise capstone design.

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [K-01](K-01-incident-practicum-log-locks-storage-net.md) | Incident practicum: log full, locks, storage, and connectivity | Multi-domain P1 triage, evidence freeze, safe targeted mitigation | Reference-checked |
| [K-02](K-02-recovery-practicum-full-incr-pit-tbsp.md) | Recovery practicum: full, incremental, point-in-time, and tablespace recovery | End-to-end recovery chains, `db2ckrst`, `REDIRECT`, PIT, online tablespace, RTO | Reference-checked |
| [K-03](K-03-availability-change-practicum-hadr-upgrade.md) | Availability/change practicum: HADR, upgrade, failover, and rollback decisions | Takeover gates, split-brain fencing, rolling FP, upgrade fallback boundaries | Reference-checked |
| [K-04](K-04-enterprise-capstone-architecture-ops.md) | Enterprise capstone: architecture, security, recovery, performance, and operations | End-to-end enterprise Db2 12.1 blueprint, verification suite, and SRE runbooks | Reference-checked |

---

## Suggested Progression

1. Execute the 4-part multi-symptom P1 crisis triage drill in **K-01**.
2. Execute the timed end-to-end disaster recovery practicum in **K-02**.
3. Walk through high-stakes HADR failover and major upgrade go/no-go gates in **K-03**.
4. Synthesize and audit a complete greenfield enterprise Db2 platform in **K-04**.
