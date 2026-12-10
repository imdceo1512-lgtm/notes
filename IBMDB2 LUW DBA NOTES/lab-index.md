# Db2 LUW 12.1 Hands-On Lab Index

This index organizes all 68 hands-on labs across the course. Every lab is designed for a disposable single-member database (`LABDB`) on Linux x86-64, complete with pre-requisites, guided steps, expected outputs, safe failure injection drills, and non-destructive cleanup commands.

---

## Domain A: Host, Linux, and Operational Readiness
- [Lab A-01: Virtualization & NUMA Auditing](01-host-linux-readiness/A-01-host-virtualization-failure-domains.md#8-practice) — Audit vCPU topology, CPU steal, and NUMA node distances using `lscpu` and `numactl`.
- [Lab A-02: Identity, Limits & Systemd Service Validation](01-host-linux-readiness/A-02-linux-identity-permissions-limits.md#8-practice) — Verify `db2inst1` user limits under systemd and test `/proc/<pid>/limits` enforcement.
- [Lab A-03: Process, EDU & Memory Sizing Diagnosis](01-host-linux-readiness/A-03-cpu-memory-paging-edu-diagnosis.md#8-practice) — Correlate `top -H` threads with `db2pd -edus` and verify HugePages / swap settings.
- [Lab A-04: Storage Multipathing & I/O Latency Verification](01-host-linux-readiness/A-04-storage-filesystems-multipath-io.md#8-practice) — Measure sequential vs random I/O latency with `iostat -xz` and inspect multipath failover state.
- [Lab A-05: Network Ports, Firewalls & Time Drift Verification](01-host-linux-readiness/A-05-networking-dns-ports-firewalls-time.md#8-practice) — Test port 50000 connectivity with `nc` and diagnose clock skew with `chronyc`.

## Domain B: Db2 LUW Foundations and Architecture
- [Lab B-01: Engine Processes & Client Request Path Tracing](02-db2-foundations-architecture/B-01-instances-databases-members-request-path.md#8-practice) — Trace a remote SQL connection from `db2tcpcm` listener to dedicated `db2agent`.
- [Lab B-02: Instance Creation, Licensing & Lifecycle Control](02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md#8-practice) — Check `db2ls`, apply license via `db2licm`, and perform safe `db2start` / `db2stop force`.
- [Lab B-03: Database Creation & Immediate vs Deferred CFG Testing](02-db2-foundations-architecture/B-03-database-creation-activation-cfg-scope.md#8-practice) — Create UTF-8 database and observe behavior of immediate vs deferred parameters with `SHOW DETAIL`.
- [Lab B-04: Safe CLP Scripting & Custom Terminator Handling](02-db2-foundations-architecture/B-04-clp-sql-boundaries-scripts-quoting.md#8-practice) — Execute multi-statement SQL script with `-td@` and `-vsf` error termination flags.
- [Lab B-05: Memory Pools & STMM Dynamic Adjustment](02-db2-foundations-architecture/B-05-agents-edus-uow-memory-areas.md#8-practice) — Query `MON_GET_MEMORY_POOL` and observe STMM balancing under memory pressure.
- [Lab B-06: Architecture Comparison Drill (Standalone vs DPF vs pureScale)](02-db2-foundations-architecture/B-06-standalone-dpf-purescale-architectures.md#8-practice) — Compare multi-partition aggregation queries (`member=-2`) and node definitions.

## Domain C: SQL, Catalogs, Objects, Storage, and Utilities
- [Lab C-01: Transaction Isolation & Savepoint Rollback Drill](03-sql-catalogs-storage-utilities/C-01-sql-transactions-isolation-sqlcode-sqlstate.md#8-practice) — Compare `UR`, `CS` with `CUR_COMMIT`, and test partial rollback via `SAVEPOINT`.
- [Lab C-02: Constraints, Foreign Keys & INCLUDE Indexes](03-sql-catalogs-storage-utilities/C-02-schemas-tables-types-indexes-constraints.md#8-practice) — Build parent/child tables with `ON DELETE CASCADE` and an index-only `INCLUDE` index.
- [Lab C-03: Catalog Navigation & Real-Time Monitoring Queries](03-sql-catalogs-storage-utilities/C-03-catalogs-admin-views-mon-get-snapshots.md#8-practice) — Query `SYSCAT.TABLES` metadata and join with real-time `MON_GET_TABLE` activity.
- [Lab C-04: Storage Reclamation (Lower HWM & Reduce Max)](03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md#8-practice) — Allocate 100k rows, delete data, run `LOWER HIGH WATER MARK`, and reclaim filesystem space with `REDUCE MAX`.
- [Lab C-05: High-Speed LOAD vs Transactional IMPORT Comparison](03-sql-catalogs-storage-utilities/C-05-export-import-load-ingest-db2move-db2look.md#8-practice) — Compare throughput and logging of `IMPORT` vs `LOAD ... COPY YES`, and recover from `Load Pending`.
- [Lab C-06: Online In-Place Table REORG & Index Cleanup Drill](03-sql-catalogs-storage-utilities/C-06-runstats-reorgchk-table-index-reorg.md#8-practice) — Run `REORGCHK`, start `REORG TABLE INPLACE`, pause, resume, and monitor with `MON_GET_REORG_STATUS`.
- [Lab C-07: Pending State Resolution with Exception Tables](03-sql-catalogs-storage-utilities/C-07-integrity-pending-states-exceptions-packages.md#8-practice) — Trigger `Check Pending` with `LOAD`, resolve using `SET INTEGRITY ... FOR EXCEPTION`, and run `db2rbind`.

## Domain D: Security and Connectivity
- [Lab D-01: Authentication Plugin Configuration & Testing](04-security-connectivity/D-01-authentication-os-identity-security-plugins.md#8-practice) — Switch `AUTHENTICATION` between `SERVER` and `SERVER_ENCRYPT` and verify error handling.
- [Lab D-02: Separation of Duties & Role-Based Access Control](04-security-connectivity/D-02-authorities-privileges-roles-effective-access.md#8-practice) — Verify `SYSADM` cannot read data, grant `DATAACCESS` via `SECADM`, and test role inheritance.
- [Lab D-03: Client Directory Configuration & ACR Verification](04-security-connectivity/D-03-client-catalogs-drivers-acr-wlb.md#8-practice) — Catalog remote node and alias, configure `UPDATE ALTERNATE SERVER`, and test failover reroute.
- [Lab D-04: TLS Keystore Configuration & Native Database Encryption](04-security-connectivity/D-04-tls-certificates-keystores-native-backup-encryption.md#8-practice) — Generate `.p12` keystore with `gsk8capicmd_64`, create encrypted database, and rotate master key.
- [Lab D-05: Row & Column Access Control (RCAC) Implementation](04-security-connectivity/D-05-auditing-rcac-masks-lbac-controls.md#8-practice) — Create dynamic column mask for sensitive data and test unmasking by authorized role.
- [Lab D-06: Layer-by-Layer Connectivity Troubleshooting](04-security-connectivity/D-06-layered-security-connectivity-diagnosis.md#8-practice) — Diagnose simulated network, TLS, authentication, and privilege failures methodically.

## Domain E: Monitoring, Diagnostics, and Incident Evidence
- [Lab E-01: Non-Destructive 5-Minute Incident Evidence Capture](05-monitoring-diagnostics/E-01-incident-scope-timeline-baseline-evidence.md#8-practice) — Capture volatile latch, lock, transaction, and OS state before taking service-affecting actions.
- [Lab E-02: db2diag.log Filtering & Manual db2fodc Execution](05-monitoring-diagnostics/E-02-db2diag-nfy-diagnostic-signatures-fodc.md#8-practice) — Extract errors using `db2diag` time windows and trigger a non-disruptive `db2fodc -perf` collection.
- [Lab E-03: Latch-Free db2pd shared Memory Inspection](05-monitoring-diagnostics/E-03-db2pd-mon-get-snapshots.md#8-practice) — Inspect locks, transactions, and EDUs using `db2pd` without SQL engine overhead.
- [Lab E-04: Long-Running Transaction Identification & Safe Termination](05-monitoring-diagnostics/E-04-connections-applications-uow-long-running.md#8-practice) — Locate oldest uncommitted UOW, inspect log footprint, and safely terminate with `FORCE APPLICATION`.
- [Lab E-05: Unformatted Event Monitor (UE) Creation & Formatting](05-monitoring-diagnostics/E-05-event-monitors-targets-lifecycle-ue.md#8-practice) — Create locking event monitor, capture lock timeout event, and format using `EVMON_FORMAT_UE_TO_TABLES`.
- [Lab E-06: Database Health Metrics & Hit Ratio Dashboards](05-monitoring-diagnostics/E-06-db2-os-observability-metrics-alerts.md#8-practice) — Write SQL queries for bufferpool hit ratio, log space utilization, and sort overflow percentage.

## Domain F: Logging, Backup, Restore, and Recovery
- [Lab F-01: Archive Logging Transition & Log-Full Recovery](06-logging-backup-recovery/F-01-circular-archive-logging-chains-log-full.md#8-practice) — Enable `LOGARCHMETH1`, resolve `SQL1116N`, and recover from simulated `SQL0964C`.
- [Lab F-02: Backup Retention Sizing & Pruning Verification](06-logging-backup-recovery/F-02-rpo-rto-backup-design-retention-rehearsal.md#8-practice) — Configure `AUTO_DEL_REC_OBJ`, execute multiple backups, and verify automatic history pruning.
- [Lab F-03: Backup Selection Execution (Full, Incr, Delta, Tbsp)](06-logging-backup-recovery/F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md#8-practice) — Run and compare offline full, online full with logs, incremental, delta, and tablespace backups.
- [Lab F-04: Image Integrity Verification with db2ckbkp](06-logging-backup-recovery/F-04-backup-execution-progress-history-db2ckbkp.md#8-practice) — Verify backup header, page checksums, and included log files using `db2ckbkp -h` and `-l`.
- [Lab F-05: Redirected Restore to Alternate Storage Paths](06-logging-backup-recovery/F-05-full-redirected-restore-alternate-targets.md#8-practice) — Generate redirect script, alter storage group paths, and restore database under a new name.
- [Lab F-06: Multi-Stage Incremental Restore with db2ckrst](06-logging-backup-recovery/F-06-incremental-delta-restore-chains-db2ckrst.md#8-practice) — Generate manual restore sequence with `db2ckrst` and execute automatic incremental restore.
- [Lab F-07: Point-in-Time Rollforward & Missing Log Remediation](06-logging-backup-recovery/F-07-rollforward-end-of-logs-pit-missing-logs.md#8-practice) — Restore database, rollforward to specific timestamp using `OVERFLOW LOG PATH`, and complete recovery.
- [Lab F-08: Online Single-Tablespace Recovery](06-logging-backup-recovery/F-08-tablespace-backup-recovery-mrt.md#8-practice) — Restore and roll forward a single damaged tablespace while the rest of the database remains online.
- [Lab F-09: Disaster Recovery Decision Drill & Measured RTO](06-logging-backup-recovery/F-09-recovery-failure-drills-decision-trees-rto.md#8-practice) — Execute a timed recovery drill against simulated backup/log corruption and measure actual RTO.

## Domain G: HA/DR, Replication, and Topology Operations
- [Lab G-01: RPO/RTO Failure Domain Mapping Drill](07-hadr-replication-topologies/G-01-ha-dr-backup-failure-domains-sla.md#8-practice) — Classify disaster scenarios (storage crash, WAN cut, logical corruption) into HADR vs Backup workflows.
- [Lab G-02: HADR Synchronization Mode & Queue Inspection](07-hadr-replication-topologies/G-02-hadr-roles-states-sync-modes-queues.md#8-practice) — Inspect `MON_GET_HADR` metrics across `NEARSYNC`, `ASYNC`, and `SUPERASYNC`.
- [Lab G-03: Planned Takeover & Split-Brain Prevention Drill](07-hadr-replication-topologies/G-03-hadr-setup-takeover-reintegration-failback.md#8-practice) — Perform graceful planned takeover, failback, and practice forced takeover fencing rules.
- [Lab G-04: HADR Transport vs Replay Bottleneck Isolation](07-hadr-replication-topologies/G-04-hadr-delay-transport-replay-diagnosis.md#8-practice) — Diagnose simulated network latency vs slow standby replay caused by locks on reads-on-standby.
- [Lab G-05: Q Replication Status & Control Table Monitoring](07-hadr-replication-topologies/G-05-q-replication-sql-replication-cdc.md#8-practice) — Check `asnqccmd` status, inspect MQ transmission queue depth, and query `IBMQREP_CAPMON`.
- [Lab G-06: DPF Hash Distribution & pureScale Cluster Inspection](07-hadr-replication-topologies/G-06-dpf-purescale-operations-failures-labs.md#8-practice) — Run cross-partition `db2_all` commands in DPF and inspect CF/member states in pureScale.

## Domain H: SQL Performance, Concurrency, and Maintenance
- [Lab H-01: Db2 Time-Spent Bottleneck Isolation](08-performance-concurrency-maintenance/H-01-baselines-workload-time-spent-isolation.md#8-practice) — Deconstruct database workload time into CPU, lock wait, bufferpool read, and log wait percentages.
- [Lab H-02: Access Plan Formatting with db2exfmt](08-performance-concurrency-maintenance/H-02-compilation-access-plans-explain-db2exfmt.md#8-practice) — Capture EXPLAIN tables for a join query and interpret operator trees in `db2exfmt`.
- [Lab H-03: Data Skew Remediation with Distribution Statistics](08-performance-concurrency-maintenance/H-03-statistics-cardinality-skew-reopt-rebind.md#8-practice) — Fix optimizer cardinality underestimation on skewed columns using `RUNSTATS ... WITH DISTRIBUTION`.
- [Lab H-04: Index-Only Scan Optimization with INCLUDE Columns](08-performance-concurrency-maintenance/H-04-index-query-design-read-write-costs.md#8-practice) — Eliminate table `FETCH` overhead by adding `INCLUDE` columns to a selective composite index.
- [Lab H-05: Lock Timeout & Deadlock Diagnostic Drill](08-performance-concurrency-maintenance/H-05-locks-deadlocks-isolation-concurrency.md#8-practice) — Intentionally induce a 2-session lock conflict and diagnose with `MON_GET_LOCKWAITS`.
- [Lab H-06: Sort Overflow Diagnosis & Bufferpool Tuning](08-performance-concurrency-maintenance/H-06-bufferpools-sort-pckcache-memory-pressure.md#8-practice) — Trigger sort spills to disk and eliminate overflows by resizing `SORTHEAP` and `SHEAPTHRES_SHR`.
- [Lab H-07: Workload Management (WLM) Query Threshold Enforcement](08-performance-concurrency-maintenance/H-07-wlm-io-utility-contention-maintenance.md#8-practice) — Define an `ACTIVITYTOTALTIME` threshold to automatically cancel runaway queries.

## Domain I: Change, Upgrades, Migration, and Architecture
- [Lab I-01: Production Change Plan & Go/No-Go Gate Execution](09-change-upgrades-migration-architecture/I-01-production-change-design-blast-radius-rollback.md#8-practice) — Author and dry-run an operational change window plan with explicit rollback checkpoints.
- [Lab I-02: Dual-Copy Out-of-Place Fix Pack Update Simulation](09-change-upgrades-migration-architecture/I-02-fix-packs-install-copies-topology-sequencing.md#8-practice) — Stage new fix pack copy, update instance with `db2iupdt`, and run `db2updv121`.
- [Lab I-03: Major Version Upgrade Prechecks with db2ckupgrade](09-change-upgrades-migration-architecture/I-03-db2-upgrade-planning-prechecks-fallback.md#8-practice) — Execute `db2ckupgrade` against database, resolve reported warnings, and document fallback boundaries.
- [Lab I-04: Cross-Platform Migration & Row Count Reconciliation](09-change-upgrades-migration-architecture/I-04-cross-platform-migration-endianness-reconciliation.md#8-practice) — Perform logical schema and data movement using `db2look` + `db2move` and reconcile checksums.
- [Lab I-05: DRDA Federation & Pushdown Verification in db2exfmt](09-change-upgrades-migration-architecture/I-05-federation-wrappers-servers-nicknames-pushdown.md#8-practice) — Create remote wrapper, server, and nickname, and verify `SHIP` operator execution.
- [Lab I-06: Production Capacity & Sizing Model Construction](09-change-upgrades-migration-architecture/I-06-capacity-planning-reference-architectures.md#8-practice) — Calculate CPU, RAM, log, and disk capacity requirements with 2x REORG and N+1 failover headroom.

## Domain J: Automation and Operational Engineering
- [Lab J-01: Robust Shell Scripting with Exit Code & Signal Traps](10-automation-operational-engineering/J-01-bash-ksh-db2-quoting-exit-codes-secrets.md#8-practice) — Write a Bash script handling Db2 CLP exit codes (`0`, `1`, `2`, `4`) and signal traps cleanly.
- [Lab J-02: Lock-Guarded Multi-Database Diagnostic Collector](10-automation-operational-engineering/J-02-safe-shell-runbooks-collectors-bounded-scope.md#8-practice) — Build a collector script utilizing `flock` and `timeout` with bounded per-database isolation.
- [Lab J-03: Python Automation with Parameterized Queries & Timeouts](10-automation-operational-engineering/J-03-python-automation-ibm-db-timeouts-secrets.md#8-practice) — Write a Python script querying tablespace metrics to JSON with error handling and parameter binding.
- [Lab J-04: Idempotent Database Provisioner](10-automation-operational-engineering/J-04-idempotent-automation-ambiguous-timeouts.md#8-practice) — Author an idempotent DDL script that verifies current catalog state before executing schema changes.
- [Lab J-05: Systemd Timer Service Setup & Metrics Reporter](10-automation-operational-engineering/J-05-scheduling-alerting-dashboards-credentials.md#8-practice) — Create a systemd service and timer unit running periodic health checks with environment isolation.
- [Lab J-06: Canary-First Fleet Rollout Script](10-automation-operational-engineering/J-06-fleet-automation-canaries-concurrency-rollback.md#8-practice) — Build a staged rollout workflow that deploys configuration to a canary database before fleet execution.

## Domain K: Senior DBA Scenarios and Capstone
- [Lab K-01: Multi-Incident Crisis Practicum](11-senior-dba-capstone/K-01-incident-practicum-log-locks-storage-net.md#8-practice) — Triage concurrent transaction log full, lock wait chain, and disk saturation without engine restart.
- [Lab K-02: Disaster Recovery & Measured RTO Practicum](11-senior-dba-capstone/K-02-recovery-practicum-full-incr-pit-tbsp.md#8-practice) — Execute full recovery drill including redirected restore and point-in-time rollforward under time limits.
- [Lab K-03: High-Availability Takeover & Upgrade Decision Practicum](11-senior-dba-capstone/K-03-availability-change-practicum-hadr-upgrade.md#8-practice) — Make go/no-go decisions on forced takeover and major upgrade rollback scenarios.
- [Lab K-04: Enterprise DBA Capstone Blueprint Review](11-senior-dba-capstone/K-04-enterprise-capstone-architecture-ops.md#8-practice) — Complete architecture, security, performance, and recovery validation for a multi-terabyte Db2 deployment.
