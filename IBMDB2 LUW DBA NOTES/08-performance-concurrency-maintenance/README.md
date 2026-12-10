# Domain H: SQL Performance, Concurrency, and Maintenance

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (single-member instance `db2inst1`, database `LABDB`).  
> **Target Audience:** Performance DBAs, Application Developers, and Database Architects tuning query plans, resolving locking/deadlock contention, optimizing bufferpools and sort memory, and governing workloads with WLM.

---

## Overview

SQL performance tuning fails when engineers guess ("add an index!" or "double the bufferpool!") without measuring where time is actually spent. Domain H teaches an evidence-first methodology: first isolate the dominant wait component using Db2's **Time-Spent Model** (`MON_GET_SERVICE_SUBCLASS`), then inspect the exact optimizer access plan (`EXPLAIN` + `db2exfmt`), fix cardinality skew (`WITH DISTRIBUTION` / `REOPT`), design sargable queries and covering `INCLUDE` indexes, eliminate lock contention (`CUR_COMMIT` / `MON_GET_LOCKWAITS`), size memory pools (`SORTHEAP` / `PCKCACHESZ`), and protect OLTP SLAs with Workload Management (`WLM`) and utility throttling.

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [H-01](H-01-baselines-workload-time-spent-isolation.md) | Baselines, workload measurement, service objectives, and bottleneck isolation | Db2 time-spent model (`MON_GET_SERVICE_SUBCLASS`), top-N SQL isolation | Reference-checked |
| [H-02](H-02-compilation-access-plans-explain-db2exfmt.md) | Compilation, access plans, EXPLAIN tables, db2exfmt, and plan interpretation | `SYSINSTALLOBJECTS`, `db2exfmt`, `EXPLAIN_FROM_SECTION`, join/scan operators | Reference-checked |
| [H-03](H-03-statistics-cardinality-skew-reopt-rebind.md) | Statistics, cardinality, skew, parameter markers, optimizer choices, and rebind | Distribution/column-group stats, `REOPT NONE/ONCE/ALWAYS`, `REBIND` | Reference-checked |
| [H-04](H-04-index-query-design-read-write-costs.md) | Index and query design, read/write costs, and measured plan changes | Composite/covering (`INCLUDE`) indexes, sargable SQL, write amplification | Reference-checked |
| [H-05](H-05-locks-deadlocks-isolation-concurrency.md) | Locks, deadlocks, isolation, transaction design, and safe intervention | `MON_GET_LOCKWAITS`, `LOCKTIMEOUT`, `LOCK_ESCALS`, `CUR_COMMIT`, deadlocks | Reference-checked |
| [H-06](H-06-bufferpools-sort-pckcache-memory-pressure.md) | Bufferpools, sort, package cache, memory pressure, and competing consumers | Bufferpools, `SORTHEAP`/`SHEAPTHRES_SHR`, `PCKCACHESZ`, STMM contention | Reference-checked |
| [H-07](H-07-wlm-io-utility-contention-maintenance.md) | Workload management, I/O, utility contention, and maintenance tuning | WLM `SERVICE CLASS`/`THRESHOLD`, `UTIL_IMPACT_LIMIT`, I/O servers/cleaners | Reference-checked |

---

## Suggested Progression

1. Quantify CPU vs Lock vs I/O vs Log waits using the Db2 Time-Spent Model in **H-01**.
2. Capture and read access plan trees (`TBSCAN`, `IXSCAN`, `HSJOIN`, `NLJOIN`) via `db2exfmt` in **H-02**.
3. Fix optimizer cardinality misestimates on skewed data and parameter markers in **H-03**.
4. Refactor non-sargable SQL and design `INCLUDE` covering indexes while balancing write costs in **H-04**.
5. Resolve lock waits, escalations, and deadlocks safely in **H-05**.
6. Eliminate sort overflows, package cache thrashing, and bufferpool competition in **H-06**.
7. Enforce WLM thresholds and utility throttling to protect OLTP latency in **H-07**.
