# Domain B: Db2 LUW Foundations and Architecture

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (single-member instance `db2inst1`, database `LABDB`).  
> **Target Audience:** Database Administrators, System Architects, and Technical Leads building foundational knowledge of the Db2 engine, memory hierarchy, service lifecycle, and distributed topologies.

---

## Overview

IBM Db2 LUW is built on an Engine Dispatchable Unit (EDU) process model, multi-layered memory caching, and a clear separation between instance-level and database-level configuration scopes. Misunderstanding the boundary between `DBM CFG` and `DB CFG`, between immediate and deferred parameter changes, or between the coordinator agent and background system EDUs leads directly to unexpected instance outages, configuration regressions, and unoptimized memory usage.

Domain B establishes the foundational architecture of Db2 12.1, walking step-by-step through instance creation, service lifecycles, database activation, Command Line Processor (CLP) scripting, memory pools, and the architectural differences between standalone, DPF, and pureScale deployments.

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [B-01](B-01-instances-databases-members-request-path.md) | Instances, databases, members, agents, and Db2 request path | `db2sysc`, `db2agent`, `db2fmp`, request path, local IPC vs remote TCP/DRDA | Reference-checked |
| [B-02](B-02-install-copies-licensing-instance-lifecycle.md) | Installation copies, licensing, instance creation, profiles, and service lifecycle | `db2ls`, `db2licm`, `db2icrt`/`db2iupdt`, `db2profile`, `db2start`/`db2stop force` | Reference-checked |
| [B-03](B-03-database-creation-activation-cfg-scope.md) | Database creation, activation, connections, and configuration scope | `CREATE DATABASE`, `ACTIVATE DB`, `DBM` vs `DB` CFG, `db2set`, immediate vs deferred | Reference-checked |
| [B-04](B-04-clp-sql-boundaries-scripts-quoting.md) | CLP, SQL boundaries, command files, terminators, quoting, and safe workflows | CLP flags (`-tvf`, `-td@`, `-s`, `+c`), Bash shell quoting, `TERMINATE` | Reference-checked |
| [B-05](B-05-agents-edus-uow-memory-areas.md) | Agents, EDUs, units of work, and Db2 memory areas | System EDUs, `INSTANCE_MEMORY`, bufferpools, sortheap, pckcache, STMM | Reference-checked |
| [B-06](B-06-standalone-dpf-purescale-architectures.md) | Standalone, DPF, and pureScale architectures and operational boundaries | Standalone vs shared-nothing DPF vs shared-disk pureScale CF/GPFS | Reference-checked |

---

## Suggested Progression

1. Study **B-01** to master the Db2 request processing path from client connection to engine EDU.
2. Follow **B-02** to manage Db2 install copies (`db2ls`), license compliance (`db2licm`), and instance creation (`db2icrt`).
3. Execute **B-03** to create databases (`CREATE DATABASE`), manage explicit activation, and navigate `SHOW DETAIL` configuration scopes.
4. Apply **B-04** to build automated, error-tolerant CLP scripts with robust termination (`-td@`) and transaction control.
5. Dive into **B-05** to understand internal memory allocation, STMM self-tuning, and system EDUs (`db2loggw`, `db2pclnr`).
6. Conclude with **B-06** to evaluate architectural operational boundaries across Standalone, DPF, and pureScale.
