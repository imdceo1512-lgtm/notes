# Db2 LUW DBA Glossary

| Term | Definition |
|---|---|
| **ACR (Automatic Client Reroute)** | Db2 client capability that transparently reconnects an application to an alternate server (such as an HADR standby after takeover) when the primary connection fails. |
| **Agent (`db2agent`)** | An Engine Dispatchable Unit (EDU) thread inside `db2sysc` that processes SQL requests on behalf of a connected client application. |
| **Archive Logging** | Logging mode (`LOGARCHMETH1` set to `DISK:`, `VENDOR:`, or `TSM`) where full transaction log files are archived rather than overwritten, enabling online backups and point-in-time recovery. |
| **Automatic Storage** | Storage management model where Db2 automatically creates and extends tablespace containers across paths defined in a Storage Group (`STOGROUP`). |
| **Bufferpool** | Shared database memory area caching 4K/8K/16K/32K data and index pages to minimize physical disk I/O. |
| **CF (Cluster Caching Facility)** | In Db2 pureScale, the shared-memory component providing the Group Buffer Pool (GBP), Global Lock Manager (GLM), and Shared Communication Area (SCA). |
| **Circular Logging** | Default logging mode (`LOGARCHMETH1=OFF`) that reuses a fixed ring of primary log files once transactions commit and dirty pages flush; supports only offline backups and crash recovery. |
| **CLP (Command Line Processor)** | The `db2` command-line interface used interactively or in scripts to run Db2 commands and SQL statements. |
| **CUR_COMMIT** | Currently Committed semantics under Cursor Stability (`CS`) isolation, allowing readers to read the pre-update committed row version without blocking behind uncommitted writers. |
| **Database Partitioning Feature (DPF)** | Shared-nothing horizontal scaling architecture where data is hash-distributed across multiple database partitions (`db2nodes.cfg`). |
| **db2diag.log** | Primary diagnostic log file for Db2 instance and database events, errors, and state transitions, located in `DIAGPATH`. |
| **db2pd** | Latch-free problem determination tool that reads Db2 shared memory directly without acquiring SQL engine locks or connections. |
| **Delta Backup** | Incremental backup containing only pages modified since the most recent *any* successful backup (full, incremental, or delta). |
| **EDU (Engine Dispatchable Unit)** | A lightweight OS thread inside the `db2sysc` process (e.g., `db2agent`, `db2loggw`, `db2pclnr`, `db2pfchr`). |
| **Event Monitor** | Asynchronous Db2 monitoring object that captures historical events (locking, UOW, activities, package cache) to tables, unformatted event (UE) tables, files, or pipes. |
| **Fenced Mode Process (`db2fmp`)** | Isolated OS process running outside `db2sysc` memory to execute untrusted or external stored procedures/UDFs safely. |
| **FODC (First Occurrence Data Collection)** | Automated or manual diagnostic capture (`db2fodc`) triggered on critical errors, hangs, or performance issues. |
| **HADR (High Availability Disaster Recovery)** | Log-shipping replication feature between a Primary and up to three Standby databases supporting `SYNC`, `NEARSYNC`, `ASYNC`, and `SUPERASYNC` modes. |
| **High Water Mark (HWM)** | Highest page number ever allocated in a tablespace; must be lowered (`LOWER HIGH WATER MARK`) before `REDUCE MAX` can return disk space to the OS. |
| **Incremental Backup** | Cumulative backup containing all pages modified since the most recent successful *full* backup. |
| **Instance** | Logical Db2 server environment (`DB2INSTANCE`) owning a `db2sysc` process, `DBM CFG`, and one or more databases. |
| **LBAC (Label-Based Access Control)** | Row- and column-level security enforcing mandatory access control using security labels and policies. |
| **Log Chain** | Sequence of archive log files sharing a common recovery lineage; a new log chain starts after point-in-time rollforward or `RESTORE ... REPLACE EXISTING` recovery branching. |
| **Minimum Recovery Time (MRT)** | Earliest timestamp to which a tablespace can be rolled forward, determined by the latest catalog/structural change affecting that tablespace. |
| **MON_GET_\*** | Family of lightweight SQL table functions returning real-time, per-member or aggregated (`-2`) operational metrics. |
| **OOM Killer** | Linux kernel mechanism that terminates processes when system RAM and swap are exhausted; Db2 prevents this via proper `INSTANCE_MEMORY` sizing and disabling swap/overcommit risks. |
| **pureScale** | Shared-disk active-active clustering architecture using GPFS/IBM Storage Scale and Cluster Caching Facilities (CF). |
| **Q Replication** | High-throughput, low-latency asynchronous replication using IBM MQ queues (`asncap` / `asnapply`). |
| **RCAC (Row and Column Access Control)** | Fine-grained SQL access control using `CREATE PERMISSION` (row filtering) and `CREATE MASK` (column value masking). |
| **Redirected Restore** | Restore workflow (`REDIRECT GENERATE SCRIPT`) that modifies storage group paths or tablespace containers when restoring to a different host or disk layout. |
| **REORG (Classic vs Inplace)** | Table reorganization to reclaim fragmented space and cluster rows: **Classic** builds a shadow copy (fast, offline/read-only, needs ~2x table space); **Inplace** reorganizes online with `ALLOW WRITE ACCESS` and supports `PAUSE`/`RESUME`/`STOP`. |
| **RPO / RTO** | **Recovery Point Objective** (maximum acceptable data loss in time) and **Recovery Time Objective** (maximum acceptable downtime). |
| **SECADM / SYSADM** | Separation-of-duty authorities: `SYSADM` administers the instance; `SECADM` manages database security policies, roles, RCAC, LBAC, and auditing without needing `DATAACCESS`. |
| **SQLCODE / SQLSTATE** | Numeric Db2 return code (`0` success, `+100` not found, `<0` error) and 5-character ANSI/ISO SQL status code. |
| **STMM (Self-Tuning Memory Manager)** | Automated Db2 memory tuner (`SELF_TUNING_MEM=ON`) that dynamically balances bufferpools, `SORTHEAP`, `PCKCACHESZ`, and `LOCKLIST`. |
| **UOW (Unit of Work)** | A recoverable sequence of SQL operations bounded by `CONNECT`/first SQL and `COMMIT` or `ROLLBACK`. |
