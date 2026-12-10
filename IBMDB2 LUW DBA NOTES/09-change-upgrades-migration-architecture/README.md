# Domain I: Change, Upgrades, Migration, and Architecture

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (single-member, HADR, DPF, and pureScale upgrade/migration topologies).  
> **Target Audience:** Senior DBAs, Release Engineers, and Solution Architects executing production change windows, fix pack patching, major Db2 upgrades, cross-platform endianness migrations, DRDA federation, and capacity planning.

---

## Overview

Most severe database outages occur not from hardware failure, but from poorly scoped production changes or irreversible upgrades missing a fallback gate. Domain I teaches production change engineering: defining blast radius, stop criteria, and rollback windows; executing zero-downtime out-of-place fix pack rollouts (`installFixPack` + `db2iupdt` + HADR rolling sequence); gating major Db2 version upgrades (`db2ckupgrade` + `UPGRADE DATABASE` one-way fallback limits); migrating across endianness (`AIX` -> `Linux x86-64`); configuring Federation (`DRDA` + `SHIP` pushdown); and sizing capacity with explicit `2x` REORG and `N+1` failover headroom.

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [I-01](I-01-production-change-design-blast-radius-rollback.md) | Production change design, blast radius, stop criteria, rollback, and acceptance | RFC design, pre-change baseline, timed stop gates, rollback, smoke tests | Reference-checked |
| [I-02](I-02-fix-packs-install-copies-topology-sequencing.md) | Fix packs, software maintenance, install copies, and topology sequencing | Dual-copy out-of-place `installFixPack`, `db2iupdt`, HADR/pureScale rolling sequence, `db2updv121` | Reference-checked |
| [I-03](I-03-db2-upgrade-planning-prechecks-fallback.md) | Db2 upgrade planning, prechecks, execution, application tests, and fallback limits | `db2ckupgrade`, `db2iupgrade`, `UPGRADE DATABASE`, one-way fallback boundary | Reference-checked |
| [I-04](I-04-cross-platform-migration-endianness-reconciliation.md) | Cross-platform migration, compatibility, logical movement, and reconciliation | Endianness rules, `db2look`/`db2move`/`LOAD`, sequence sync, count/hash reconciliation | Reference-checked |
| [I-05](I-05-federation-wrappers-servers-nicknames-pushdown.md) | Federation, wrappers, servers, user mappings, nicknames, and pushdown diagnosis | `FEDERATED YES`, `DRDA` wrapper, `SERVER`, `USER MAPPING`, `NICKNAME`, `SHIP` verification | Reference-checked |
| [I-06](I-06-capacity-planning-reference-architectures.md) | Capacity planning and reference architectures with recovery/failover headroom | N+1 failover headroom, 2x largest table REORG reserve, log/backup/network sizing | Reference-checked |

---

## Suggested Progression

1. Build rigorous change checklists, stop criteria, and rollback gates in **I-01**.
2. Execute out-of-place fix pack updates and rolling HADR/pureScale sequences in **I-02**.
3. Plan and run major version upgrades (`db2ckupgrade` -> `UPGRADE DATABASE`) while respecting one-way fallback rules in **I-03**.
4. Migrate cleanly across incompatible OS/endianness platforms using logical movement and reconciliation in **I-04**.
5. Connect remote databases transparently via Db2 Federation and verify `SHIP` pushdown in **I-05**.
6. Size CPU, RAM, storage, and network for production SLAs and failover headroom in **I-06**.
