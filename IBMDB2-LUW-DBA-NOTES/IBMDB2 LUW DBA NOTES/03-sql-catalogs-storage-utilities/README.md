# Domain C: SQL, Catalogs, Objects, Storage, and Utilities

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (single-member instance `db2inst1`, database `LABDB`).  
> **Target Audience:** Database Administrators, Application Developers, and Data Engineers managing physical schema design, transactional integrity, space reclamation, and high-speed data movement utilities.

---

## Overview

Physical object design, transactional isolation levels, catalog introspection, tablespace space management, and data movement utilities form the core day-to-day operational responsibilities of a Db2 DBA. Misunderstanding the semantics of `LOAD` vs `IMPORT` can cause unexpected `Load Pending` states or unrecoverable database tablespaces; neglecting `RUNSTATS` and `REORG` degrades access plan efficiency; and improper storage reclamation (`LOWER HIGH WATER MARK`) leaves allocated extents stranded on disk.

Domain C covers the full lifecycle of Db2 objects, storage management, data movement utilities, and table maintenance.

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [C-01](C-01-sql-transactions-isolation-sqlcode-sqlstate.md) | SQL, transactions, isolation, SQLCODE, and SQLSTATE fundamentals | `UR`/`CS`/`RS`/`RR`, `CUR_COMMIT`, `SAVEPOINT`, `SQLCODE`/`SQLSTATE` anatomy | Reference-checked |
| [C-02](C-02-schemas-tables-types-indexes-constraints.md) | Schemas, tables, data types, indexes, constraints, and dependencies | Row vs column tables, `IDENTITY`, constraints, `INCLUDE` indexes, `TABDEP` | Reference-checked |
| [C-03](C-03-catalogs-admin-views-mon-get-snapshots.md) | Db2 catalogs, administrative views, monitor functions, and snapshots | `SYSCAT.*`, `SYSIBMADM.*`, `MON_GET_*(-2)`, snapshot comparison | Reference-checked |
| [C-04](C-04-tablespaces-stogroups-autoresize-reclaim.md) | Tablespaces, storage groups, containers, AUTORESIZE, and space reclamation | Storage groups, Automatic Storage, `LOWER HIGH WATER MARK`, `REDUCE MAX` | Reference-checked |
| [C-05](C-05-export-import-load-ingest-db2move-db2look.md) | EXPORT, IMPORT, LOAD, INGEST, db2move, and db2look | Distinct utility semantics, `COPY YES` vs `NONRECOVERABLE`, `db2move`, `db2look` | Reference-checked |
| [C-06](C-06-runstats-reorgchk-table-index-reorg.md) | RUNSTATS, REORGCHK, table REORG, index REORG, types, phases, and monitoring | Classic vs Inplace REORG, phases, pause/resume/stop, Index REORG, `RUNSTATS` | Reference-checked |
| [C-07](C-07-integrity-pending-states-exceptions-packages.md) | Integrity, pending states, exception tables, dependencies, and package maintenance | `SET INTEGRITY`, exception tables, `SYSCAT.INVALIDOBJECTS`, `db2rbind` | Reference-checked |

---

## Suggested Progression

1. Master transaction boundaries, isolation levels (`CS` with `CUR_COMMIT`), and `SQLCODE` error handling in **C-01**.
2. Design efficient row and column-organized tables, primary/foreign key constraints, and covering `INCLUDE` indexes in **C-02**.
3. Query `SYSCAT.*` metadata, `SYSIBMADM.*` administrative views, and real-time `MON_GET_*` metrics in **C-03**.
4. Manage Automatic Storage groups (`STOGROUP`) and execute extent space reclamation (`LOWER HIGH WATER MARK` + `REDUCE MAX`) in **C-04**.
5. Select and execute data movement utilities (`LOAD`, `IMPORT`, `INGEST`, `db2move`) while managing copy options and pending states in **C-05**.
6. Evaluate table fragmentation (`REORGCHK`), execute online vs offline reorganizations (`REORG TABLE INPLACE`), and collect optimizer statistics (`RUNSTATS`) in **C-06**.
7. Resolve `Check Pending` states (`SET INTEGRITY`) with exception tables and rebind invalid packages in **C-07**.
