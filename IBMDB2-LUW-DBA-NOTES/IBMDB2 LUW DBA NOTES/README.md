# IBM Db2 LUW 12.1 DBA Course & Operational Reference

> **Technical Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (single-member disposable lab database `LABDB`), with explicit platform/topology notes for Windows, AIX, DPF, and pureScale.  
> **Lab Execution Notice:** All commands, SQL, and procedures in this repository are **reference-checked** against official IBM Db2 LUW 12.1 documentation and marked **not yet executed** where no live Db2 instance was available during authoring. Reading these notes builds strong operational readiness, but **reading notes alone does not replace hands-on production experience**.  
> **Rendering Note:** GitHub Markdown renders using GitHub's own standard fonts. For a **handwritten-style prose + crisp monospace command** reading experience, open the companion rendered site at [html/index.html](html/index.html).

---

## How to Use This Course

Every lesson is written to serve two purposes:
1. **Progressive Course Chapter:** Takes a learner from zero Db2 experience to senior DBA capability using a consistent 10-section structure (`Quick Answer` → `Learn the Concept` → `Choose an Approach` → `Understand the Lifecycle` → `Do the Work` → `Worked Example` → `Diagnose Problems` → `Practice` → `Check Understanding` → `Look It Up Later`).
2. **Standalone Operational Runbook:** Experienced DBAs can jump directly to `Do the Work`, `Diagnose Problems`, or `Look It Up Later` during live incidents.

---

## Navigation & Reference Indexes

| Resource | Purpose |
|---|---|
| [Curriculum Map](curriculum-map.md) | Complete 68-lesson roadmap, microtopics, and prerequisites |
| [Command Index](command-index.md) | Searchable index of Db2 CLP, system utilities, SQL, and Linux commands |
| [Troubleshooting Index](troubleshooting-index.md) | Index of `SQLCODE`, `SQLSTATE`, OS errors, and diagnostic signatures |
| [Lab Index](lab-index.md) | All 68 hands-on labs, safe failure drills, and cleanup steps |
| [Glossary](glossary.md) | Db2 LUW, Linux, HA/DR, and storage terminology |
| [Handwritten-Style HTML Reader](html/index.html) | Offline-capable HTML viewer with handwritten prose & monospace code |
| [QA & Release Evidence](qa/static-release-checks.md) | Separate QA folder (coverage ledger, 10-role review, static checks) |

---

## Course Domains (68 Lessons)

| Domain | Folder | Lessons | Focus |
|---|---|---|---|
| **A** | [01-host-linux-readiness](01-host-linux-readiness/README.md) | A-01 to A-05 (5) | Hardware, virtualization, Linux identity/limits, CPU/memory/EDUs, storage/I/O, networking/DNS/time |
| **B** | [02-db2-foundations-architecture](02-db2-foundations-architecture/README.md) | B-01 to B-06 (6) | Instances, request path, install copies, licensing, DB creation, CFG scope, CLP, EDUs, DPF/pureScale |
| **C** | [03-sql-catalogs-storage-utilities](03-sql-catalogs-storage-utilities/README.md) | C-01 to C-07 (7) | SQL/isolation, schemas/indexes, catalogs/`MON_GET_*`, tablespaces/reclaim, `LOAD`/`INGEST`, `RUNSTATS`/`REORG`, integrity |
| **D** | [04-security-connectivity](04-security-connectivity/README.md) | D-01 to D-06 (6) | Auth/plugins, authorities/roles, client catalogs/`db2dsdriver.cfg`/ACR, TLS/encryption, audit/RCAC/LBAC, triage |
| **E** | [05-monitoring-diagnostics](05-monitoring-diagnostics/README.md) | E-01 to E-06 (6) | Incident timeline/evidence, `db2diag.log`/FODC, `db2pd`/`MON_GET_*`, active UOWs, event monitors, SLIs/alerts |
| **F** | [06-logging-backup-recovery](06-logging-backup-recovery/README.md) | F-01 to F-09 (9) | Circular/archive logs, RPO/RTO, backup types, `db2ckbkp`, full/redirected restore, incremental/delta, rollforward/PIT, tablespace recovery, drills |
| **G** | [07-hadr-replication-topologies](07-hadr-replication-topologies/README.md) | G-01 to G-06 (6) | HA vs DR vs Backup, HADR states/sync modes, takeover/failback, HADR delay, Q/SQL Replication & CDC, DPF/pureScale ops |
| **H** | [08-performance-concurrency-maintenance](08-performance-concurrency-maintenance/README.md) | H-01 to H-07 (7) | Time-spent baselines, `EXPLAIN`/`db2exfmt`, stats/skew/`REOPT`, index/query design, locks/deadlocks, bufferpools/sort, WLM |
| **I** | [09-change-upgrades-migration-architecture](09-change-upgrades-migration-architecture/README.md) | I-01 to I-06 (6) | Production change design, fix packs, Db2 upgrades, cross-platform migration, federation, capacity & reference architectures |
| **J** | [10-automation-operational-engineering](10-automation-operational-engineering/README.md) | J-01 to J-06 (6) | Bash/ksh for Db2, bounded collectors, Python `ibm_db`, idempotency & timeouts, scheduling/alerts, fleet canaries |
| **K** | [11-senior-dba-capstone](11-senior-dba-capstone/README.md) | K-01 to K-04 (4) | Incident practicum, recovery practicum, availability/change practicum, enterprise capstone |
