# Curriculum Map — IBM Db2 LUW 12.1 DBA Course (68 Lessons)

This map lists all 68 lessons across Domains A–K, their primary microtopics, and direct links to each lesson. For the full engineering specification (branches, lifecycle states, commands, errors, diagrams, labs, and IBM references per row), see [qa/topic-depth-matrix.md](qa/topic-depth-matrix.md).

## Domain A — Host, Linux, and Operational Readiness
- [A-01: Host, server, virtualization, capacity, and failure domains](01-host-linux-readiness/A-01-host-virtualization-failure-domains.md) — Bare-metal vs VM, NUMA, CPU steal, local vs SAN failure domains
- [A-02: Linux identity, filesystems, permissions, limits, and services](01-host-linux-readiness/A-02-linux-identity-permissions-limits.md) — `db2inst1`/`db2fenc1`, `limits.d` vs `systemd`, XFS/ext4, `db2fmcd`
- [A-03: CPU, memory, process, paging, and Db2 EDU diagnosis](01-host-linux-readiness/A-03-cpu-memory-paging-edu-diagnosis.md) — `vmstat`, `mpstat`, THP vs HugePages, `db2sysc` EDUs, OOM prevention
- [A-04: Storage, filesystems, multipath, capacity, and I/O diagnosis](01-host-linux-readiness/A-04-storage-filesystems-multipath-io.md) — `dm-multipath`, `iostat -xz`, Direct I/O vs buffered, LVM/XFS
- [A-05: Networking, DNS, ports, firewalls, time, and client/server evidence](01-host-linux-readiness/A-05-networking-dns-ports-firewalls-time.md) — `ss`, `getent`, `firewalld`, `chronyc`, `tcpdump`, `SQL30081N`

## Domain B — Db2 LUW Foundations and Architecture
- [B-01: Instances, databases, members, agents, and Db2 request path](02-db2-foundations-architecture/B-01-instances-databases-members-request-path.md) — `db2sysc`, `db2agent`, `db2fmp`, IPC vs TCP/DRDA request path
- [B-02: Installation copies, licensing, instance creation, profiles, and service lifecycle](02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md) — `db2ls`, `db2licm`, `db2icrt`/`db2iupdt`, `db2profile`, `db2start`/`db2stop`
- [B-03: Database creation, activation, connections, and configuration scope](02-db2-foundations-architecture/B-03-database-creation-activation-cfg-scope.md) — `CREATE DATABASE`, `ACTIVATE DB`, `DBM`/`DB` CFG, `db2set`, immediate vs deferred
- [B-04: CLP, SQL boundaries, command files, terminators, quoting, and safe workflows](02-db2-foundations-architecture/B-04-clp-sql-boundaries-scripts-quoting.md) — `-tvf`, `-td@`, `-s`, `+c`, Bash quoting, `TERMINATE`
- [B-05: Agents, EDUs, units of work, and Db2 memory areas](02-db2-foundations-architecture/B-05-agents-edus-uow-memory-areas.md) — `NUM_POOLAGENTS`, `db2loggw`, `INSTANCE_MEMORY`, `DATABASE_MEMORY`, STMM, `db2mtrk`
- [B-06: Standalone, DPF, and pureScale architectures and operational boundaries](02-db2-foundations-architecture/B-06-standalone-dpf-purescale-architectures.md) — Single-member vs shared-nothing DPF vs shared-disk pureScale

## Domain C — SQL, Catalogs, Objects, Storage, and Utilities
- [C-01: SQL, transactions, isolation, SQLCODE, and SQLSTATE fundamentals](03-sql-catalogs-storage-utilities/C-01-sql-transactions-isolation-sqlcode-sqlstate.md) — `UR`/`CS`/`RS`/`RR`, `CUR_COMMIT`, `SAVEPOINT`, `SQLCODE`/`SQLSTATE`
- [C-02: Schemas, tables, data types, indexes, constraints, and dependencies](03-sql-catalogs-storage-utilities/C-02-schemas-tables-types-indexes-constraints.md) — Row vs column-organized, `IDENTITY`, PK/FK/Check, `INCLUDE` indexes, `TABDEP`
- [C-03: Db2 catalogs, administrative views, monitor functions, and snapshots](03-sql-catalogs-storage-utilities/C-03-catalogs-admin-views-mon-get-snapshots.md) — `SYSCAT.*`, `SYSIBMADM.*`, `MON_GET_*(-2)`, legacy snapshots
- [C-04: Tablespaces, storage groups, containers, AUTORESIZE, and space reclamation](03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md) — `STOGROUP`, Automatic Storage vs DMS/SMS, `LOWER HIGH WATER MARK`, `REDUCE MAX`
- [C-05: EXPORT, IMPORT, LOAD, INGEST, db2move, and db2look](03-sql-catalogs-storage-utilities/C-05-export-import-load-ingest-db2move-db2look.md) — Distinct utility semantics, `COPY YES` vs `NONRECOVERABLE`, `db2move`, `db2look`
- [C-06: RUNSTATS, REORGCHK, table REORG, index REORG, types, phases, and monitoring](03-sql-catalogs-storage-utilities/C-06-runstats-reorgchk-table-index-reorg.md) — Classic vs Inplace table `REORG`, phases, pause/resume/stop, Index `REORG`, `RUNSTATS`
- [C-07: Integrity, pending states, exception tables, dependencies, and package maintenance](03-sql-catalogs-storage-utilities/C-07-integrity-pending-states-exceptions-packages.md) — `SET INTEGRITY`, exception tables, `SYSCAT.INVALIDOBJECTS`, `db2rbind`

## Domain D — Security and Connectivity
- [D-01: Authentication, operating-system identity, providers, and security plugins](04-security-connectivity/D-01-authentication-os-identity-security-plugins.md) — `SERVER`, `SERVER_ENCRYPT`, `KERBEROS`, `GSSPLUGIN`, `TOKEN`, `GROUP_PLUGIN`, PAM
- [D-02: Authorities, privileges, roles, groups, ownership, and effective access](04-security-connectivity/D-02-authorities-privileges-roles-effective-access.md) — `SYSADM` vs `SECADM` vs `DBADM` vs `DATAACCESS`, `CREATE ROLE`, `AUTH_LIST_*`
- [D-03: Client catalogs, aliases, drivers, connection configuration, and reroute](04-security-connectivity/D-03-client-catalogs-drivers-acr-wlb.md) — CLP catalog, `db2dsdriver.cfg`, JDBC/CLI/`ibm_db`, ACR & WLB
- [D-04: TLS, certificates, keystores, native database encryption, and backup encryption](04-security-connectivity/D-04-tls-certificates-keystores-native-backup-encryption.md) — GSKit `.kdb`/`.p12`, `SSL_SVCENAME`, `CREATE DB ... ENCRYPT`, master key rotation, backup encryption
- [D-05: Auditing, RCAC, masks, LBAC, and sensitive-data controls](04-security-connectivity/D-05-auditing-rcac-masks-lbac-controls.md) — `db2audit`, `CREATE AUDIT POLICY`, RCAC `PERMISSION`/`MASK`, LBAC labels/policies
- [D-06: Layer-by-layer security and connectivity failure diagnosis](04-security-connectivity/D-06-layered-security-connectivity-diagnosis.md) — 6-layer triage from TCP/DNS to TLS, Auth, Authorities, RCAC, and Driver

## Domain E — Monitoring, Diagnostics, and Incident Evidence
- [E-01: Incident scope, timeline, baseline, and evidence quality](05-monitoring-diagnostics/E-01-incident-scope-timeline-baseline-evidence.md) — Triage, non-destructive capture, UTC timeline, avoiding premature restart
- [E-02: db2diag.log, notification logs, diagnostic signatures, and FODC](05-monitoring-diagnostics/E-02-db2diag-nfy-diagnostic-signatures-fodc.md) — `db2diag` filtering, `.nfy`, `DIAGLEVEL`/`DIAGSIZE`, `db2fodc`
- [E-03: db2pd, monitor table functions, and snapshots](05-monitoring-diagnostics/E-03-db2pd-mon-get-snapshots.md) — Latch-free `db2pd` vs SQL `MON_GET_*` vs legacy snapshots
- [E-04: Connections, applications, agents, transactions, and long-running work](05-monitoring-diagnostics/E-04-connections-applications-uow-long-running.md) — `LIST APPLICATIONS`, `MON_GET_UNIT_OF_WORK`, `FORCE APPLICATION`, rollback monitoring
- [E-05: Event-monitor families, targets, lifecycle, storage, and interpretation](05-monitoring-diagnostics/E-05-event-monitors-targets-lifecycle-ue.md) — `LOCKING`/`UOW`/`ACTIVITIES`, `TABLE`/`UE`/`FILE`, `EVMON_FORMAT_UE_TO_TABLES`
- [E-06: Db2/OS observability, metric definitions, alerts, and operational reporting](05-monitoring-diagnostics/E-06-db2-os-observability-metrics-alerts.md) — Hit ratios, log utilization, lock wait, sort overflow, alert hysteresis

## Domain F — Logging, Backup, Restore, and Recovery
- [F-01: Circular/archive logging, log paths, sizing, log chains, and log-full diagnosis](06-logging-backup-recovery/F-01-circular-archive-logging-chains-log-full.md) — `LOGARCHMETH1`, `LOGPRIMARY`/`LOGSECOND`, `MIRRORLOGPATH`, `SQL0964C`
- [F-02: RPO/RTO, backup design, retention, capacity, encryption, and restore rehearsal](06-logging-backup-recovery/F-02-rpo-rto-backup-design-retention-rehearsal.md) — `NUM_DB_BACKUPS`, `REC_HIS_RETENTN`, `AUTO_DEL_REC_OBJ`, RTO rehearsal
- [F-03: Backup types and command selection](06-logging-backup-recovery/F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md) — Offline, online, full, incremental, delta, tablespace, `LOAD COPY`, snapshot, vendor
- [F-04: Backup execution, progress, history, image verification, and failure handling](06-logging-backup-recovery/F-04-backup-execution-progress-history-db2ckbkp.md) — `LIST UTILITIES`, `MON_GET_UTILITY`, `db2ckbkp`, `LIST HISTORY BACKUP`
- [F-05: Full and redirected restore, alternate targets, path changes, and post-restore validation](06-logging-backup-recovery/F-05-full-redirected-restore-alternate-targets.md) — `REPLACE EXISTING`, `INTO NEWDB`, `REDIRECT GENERATE SCRIPT`, `SET STOGROUP PATHS`
- [F-06: Automatic/manual incremental and delta restore chains](06-logging-backup-recovery/F-06-incremental-delta-restore-chains-db2ckrst.md) — `INCREMENTAL AUTOMATIC`, manual target-base-target chain, `db2ckrst`
- [F-07: Rollforward, end-of-logs, point-in-time recovery, STOP/COMPLETE decisions, and missing logs](06-logging-backup-recovery/F-07-rollforward-end-of-logs-pit-missing-logs.md) — `TO END OF LOGS`, PIT `USING LOCAL TIME`/`UTC`, `OVERFLOW LOG PATH`, `STOP` vs `COMPLETE`
- [F-08: Tablespace backup and recovery, online/offline behavior, and consistency checks](06-logging-backup-recovery/F-08-tablespace-backup-recovery-mrt.md) — Online tablespace restore/rollforward, Minimum Recovery Time (MRT), `REBUILD`
- [F-09: Recovery failure drills, decision trees, legal next steps, evidence, and measured RTO](06-logging-backup-recovery/F-09-recovery-failure-drills-decision-trees-rto.md) — Missing log, corrupt image, out-of-order incremental, premature `COMPLETE`, RTO timing

## Domain G — HA/DR, Replication, and Topology Operations
- [G-01: HA versus DR versus backup, failure domains, and service restoration objectives](07-hadr-replication-topologies/G-01-ha-dr-backup-failure-domains-sla.md) — Failure domains, why HADR is not a backup, SLA/RPO/RTO alignment
- [G-02: HADR roles, states, synchronization modes, queues, and guarantees](07-hadr-replication-topologies/G-02-hadr-roles-states-sync-modes-queues.md) — `SYNC`/`NEARSYNC`/`ASYNC`/`SUPERASYNC`, `PEER`/`REMOTE_CATCHUP`, `READS ON STANDBY`
- [G-03: HADR setup, planned takeover, forced takeover gates, reintegration, and failback](07-hadr-replication-topologies/G-03-hadr-setup-takeover-reintegration-failback.md) — Planned vs `BY FORCE`, fencing against split-brain, reintegration vs reinit
- [G-04: HADR delay, log transport/replay diagnosis, and safe remediation](07-hadr-replication-topologies/G-04-hadr-delay-transport-replay-diagnosis.md) — Transport gap vs replay gap, spooling, standby reader lock blocking
- [G-05: Q Replication and SQL Replication operations; keep CDC as a distinct product track](07-hadr-replication-topologies/G-05-q-replication-sql-replication-cdc.md) — `asncap`/`asnapply`, MQ queues, `asnclp`, InfoSphere CDC product boundary
- [G-06: Separate DPF and pureScale architecture, command scope, failures, and labs](07-hadr-replication-topologies/G-06-dpf-purescale-operations-failures-labs.md) — DPF (`db2_all`, `REDISTRIBUTE`, skew) vs pureScale (`db2instance`, `db2cluster`, CF, GBP)

## Domain H — SQL Performance, Concurrency, and Maintenance
- [H-01: Baselines, workload measurement, service objectives, and bottleneck isolation](08-performance-concurrency-maintenance/H-01-baselines-workload-time-spent-isolation.md) — Db2 time-spent model (`MON_GET_SERVICE_SUBCLASS`), top-N SQL isolation
- [H-02: Compilation, access plans, EXPLAIN tables, db2exfmt, and plan interpretation](08-performance-concurrency-maintenance/H-02-compilation-access-plans-explain-db2exfmt.md) — `SYSINSTALLOBJECTS`, `db2exfmt`, `EXPLAIN_FROM_SECTION`, join/scan operators
- [H-03: Statistics, cardinality, skew, parameter markers, optimizer choices, and rebind](08-performance-concurrency-maintenance/H-03-statistics-cardinality-skew-reopt-rebind.md) — Distribution/column-group stats, `REOPT NONE/ONCE/ALWAYS`, `REBIND`
- [H-04: Index and query design, read/write costs, and measured plan changes](08-performance-concurrency-maintenance/H-04-index-query-design-read-write-costs.md) — Composite/covering (`INCLUDE`) indexes, sargable SQL, write amplification
- [H-05: Locks, deadlocks, isolation, transaction design, and safe intervention](08-performance-concurrency-maintenance/H-05-locks-deadlocks-isolation-concurrency.md) — `MON_GET_LOCKWAITS`, `LOCKTIMEOUT`, `LOCK_ESCALS`, `CUR_COMMIT`, deadlocks
- [H-06: Bufferpools, sort, package cache, memory pressure, and competing consumers](08-performance-concurrency-maintenance/H-06-bufferpools-sort-pckcache-memory-pressure.md) — Bufferpools, `SORTHEAP`/`SHEAPTHRES_SHR`, `PCKCACHESZ`, STMM contention
- [H-07: Workload management, I/O, utility contention, and maintenance tuning](08-performance-concurrency-maintenance/H-07-wlm-io-utility-contention-maintenance.md) — WLM `SERVICE CLASS`/`THRESHOLD`, `UTIL_IMPACT_LIMIT`, I/O servers/cleaners

## Domain I — Change, Upgrades, Migration, and Architecture
- [I-01: Production change design, blast radius, stop criteria, rollback, and acceptance](09-change-upgrades-migration-architecture/I-01-production-change-design-blast-radius-rollback.md) — Blast radius, go/no-go gates, rollback plans, smoke tests
- [I-02: Fix packs, software maintenance, install copies, and topology sequencing](09-change-upgrades-migration-architecture/I-02-fix-packs-install-copies-topology-sequencing.md) — `installFixPack`, out-of-place `db2iupdt`, HADR/pureScale rolling sequence, `db2updv121`
- [I-03: Db2 upgrade planning, prechecks, execution, application tests, and fallback limits](09-change-upgrades-migration-architecture/I-03-db2-upgrade-planning-prechecks-fallback.md) — `db2ckupgrade`, `db2iupgrade`, `UPGRADE DATABASE`, one-way fallback boundary
- [I-04: Cross-platform migration, compatibility, logical movement, and reconciliation](09-change-upgrades-migration-architecture/I-04-cross-platform-migration-endianness-reconciliation.md) — Endianness rules, `db2look`/`db2move`/`LOAD`, sequence sync, count/hash reconciliation
- [I-05: Federation, wrappers, servers, user mappings, nicknames, and pushdown diagnosis](09-change-upgrades-migration-architecture/I-05-federation-wrappers-servers-nicknames-pushdown.md) — `DRDA` wrapper, `SERVER`, `USER MAPPING`, `NICKNAME`, `SHIP` pushdown check
- [I-06: Capacity planning and reference architectures with recovery/failover headroom](09-change-upgrades-migration-architecture/I-06-capacity-planning-reference-architectures.md) — N+1 failover, 2x largest table REORG headroom, log/backup sizing

## Domain J — Automation and Operational Engineering
- [J-01: Bash/ksh for Db2: quoting, environment, exit codes, signals, and secret handling](10-automation-operational-engineering/J-01-bash-ksh-db2-quoting-exit-codes-secrets.md) — `set -euo pipefail`, `db2profile`, CLP `rc=0/1/2/4/8`, `trap`, secret safety
- [J-02: Safe shell runbooks and collectors with bounded scope and partial-failure handling](10-automation-operational-engineering/J-02-safe-shell-runbooks-collectors-bounded-scope.md) — `flock`, `timeout`, per-DB isolation, `--dry-run`, structured logs
- [J-03: Python automation: subprocesses, drivers/CLI, timeouts, parsing, and secrets](10-automation-operational-engineering/J-03-python-automation-ibm-db-timeouts-secrets.md) — `ibm_db_dbi`, `subprocess.run(timeout=...)`, parameterized SQL, JSON logs
- [J-04: Testable, idempotent administrative automation and ambiguous timeout handling](10-automation-operational-engineering/J-04-idempotent-automation-ambiguous-timeouts.md) — Check-then-act, SQLSTATE retries, post-timeout state reconciliation
- [J-05: Scheduling, alerting, dashboards, credentials, retries, and operational reports](10-automation-operational-engineering/J-05-scheduling-alerting-dashboards-credentials.md) — `systemd` timers vs `cron`, secret stores, deduplicated alerts, reports
- [J-06: Fleet automation, canaries, concurrency limits, per-target results, and rollback](10-automation-operational-engineering/J-06-fleet-automation-canaries-concurrency-rollback.md) — Canary -> waves, `max_workers`, circuit breaker, per-target JSON summary

## Domain K — Senior DBA Scenarios and Capstone
- [K-01: Incident practicum: log full, locks, storage, and connectivity](11-senior-dba-capstone/K-01-incident-practicum-log-locks-storage-net.md) — Multi-domain live triage without destructive restarts
- [K-02: Recovery practicum: full, incremental, point-in-time, and tablespace recovery](11-senior-dba-capstone/K-02-recovery-practicum-full-incr-pit-tbsp.md) — End-to-end recovery drills and measured RTO
- [K-03: Availability/change practicum: HADR, upgrade, failover, and rollback decisions](11-senior-dba-capstone/K-03-availability-change-practicum-hadr-upgrade.md) — Takeover gates, fencing, rolling FP, upgrade fallback limits
- [K-04: Enterprise capstone: architecture, security, recovery, performance, and operations](11-senior-dba-capstone/K-04-enterprise-capstone-architecture-ops.md) — Full enterprise Db2 12.1 blueprint and verification suite
