# Db2 LUW 12.1 Command and SQL Index

This index organizes the core CLI commands, SQL statements, table functions, and administrative utilities covered across all 68 lessons of this course.

---

## 1. Db2 Engine & Instance Lifecycle Commands

| Command | Primary Use | Baseline Syntax | Lesson Reference |
|---|---|---|---|
| `db2ls` | List installed Db2 copies, versions, and paths | `db2ls -c` | [B-02](02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md) |
| `db2licm` | Manage Db2 license keys and compliance | `db2licm -l` / `db2licm -a <file.lic>` | [B-02](02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md) |
| `db2icrt` | Create a new Db2 instance | `db2icrt -u <fenced_user> <instance_name>` | [B-02](02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md) |
| `db2iupdt` | Update instance to a new fix pack or path | `db2iupdt -u <fenced_user> <instance_name>` | [I-02](09-change-upgrades-migration-architecture/I-02-fix-packs-install-copies-topology-sequencing.md) |
| `db2idrop` | Drop an existing Db2 instance | `db2idrop -f <instance_name>` | [B-02](02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md) |
| `db2start` | Start the local Db2 instance | `db2start` | [B-01](02-db2-foundations-architecture/B-01-instances-databases-members-request-path.md), [B-02](02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md) |
| `db2stop` | Stop the local Db2 instance | `db2stop [force]` | [B-02](02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md) |
| `db2profile` | Environment profile for Bash/Ksh | `. ~<instance>/sqllib/db2profile` | [B-02](02-db2-foundations-architecture/B-02-install-copies-licensing-instance-lifecycle.md), [J-01](10-automation-operational-engineering/J-01-bash-ksh-db2-quoting-exit-codes-secrets.md) |
| `db2ilist` | List all instances on the host | `db2ilist` | [B-01](02-db2-foundations-architecture/B-01-instances-databases-members-request-path.md) |
| `db2instance` | Manage pureScale members and CFs | `db2instance -list` | [B-06](02-db2-foundations-architecture/B-06-standalone-dpf-purescale-architectures.md), [G-06](07-hadr-replication-topologies/G-06-dpf-purescale-operations-failures-labs.md) |

---

## 2. Database Definition & Configuration (CLP)

| Command | Primary Use | Baseline Syntax | Lesson Reference |
|---|---|---|---|
| `CREATE DATABASE` | Create database with automatic storage | `db2 "CREATE DATABASE LABDB AUTOMATIC STORAGE YES ON /db2data USING CODESET UTF-8 TERRITORY US COLLATE USING SYSTEM PAGESIZE 32768"` | [B-03](02-db2-foundations-architecture/B-03-database-creation-activation-cfg-scope.md) |
| `ACTIVATE DATABASE` | Explicitly activate database memory | `db2 "ACTIVATE DATABASE LABDB"` | [B-03](02-db2-foundations-architecture/B-03-database-creation-activation-cfg-scope.md) |
| `DEACTIVATE DATABASE` | Deactivate database when connections end | `db2 "DEACTIVATE DATABASE LABDB"` | [B-03](02-db2-foundations-architecture/B-03-database-creation-activation-cfg-scope.md) |
| `GET DBM CFG` | View instance-level configuration | `db2 "GET DBM CFG SHOW DETAIL"` | [B-03](02-db2-foundations-architecture/B-03-database-creation-activation-cfg-scope.md) |
| `UPDATE DBM CFG` | Update instance-level parameter | `db2 "UPDATE DBM CFG USING AUTHENTICATION SERVER_ENCRYPT IMMEDIATE"` | [B-03](02-db2-foundations-architecture/B-03-database-creation-activation-cfg-scope.md), [D-01](04-security-connectivity/D-01-authentication-os-identity-security-plugins.md) |
| `GET DB CFG` | View database-level configuration | `db2 "GET DB CFG FOR LABDB SHOW DETAIL"` | [B-03](02-db2-foundations-architecture/B-03-database-creation-activation-cfg-scope.md) |
| `UPDATE DB CFG` | Update database parameter | `db2 "UPDATE DB CFG FOR LABDB USING LOGARCHMETH1 DISK:/db2arch IMMEDIATE"` | [B-03](02-db2-foundations-architecture/B-03-database-creation-activation-cfg-scope.md), [F-01](06-logging-backup-recovery/F-01-circular-archive-logging-chains-log-full.md) |
| `db2set` | Db2 profile registry variables | `db2set DB2COMM=TCPIP` / `db2set -all` | [B-03](02-db2-foundations-architecture/B-03-database-creation-activation-cfg-scope.md), [D-03](04-security-connectivity/D-03-client-catalogs-drivers-acr-wlb.md) |

---

## 3. Storage & Storage Groups (SQL / CLP)

| Command / Statement | Primary Use | Baseline Syntax | Lesson Reference |
|---|---|---|---|
| `CREATE STOGROUP` | Create automatic storage group | `CREATE STOGROUP sg_data ON '/fs1/data', '/fs2/data'` | [C-04](03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md) |
| `CREATE TABLESPACE` | Create tablespace in storage group | `CREATE TABLESPACE ts_app IN sg_data PAGESIZE 32K AUTORESIZE YES` | [C-04](03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md) |
| `ALTER TABLESPACE LOWER HWM` | Lower high water mark for extent reclaim | `ALTER TABLESPACE ts_app LOWER HIGH WATER MARK` | [C-04](03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md) |
| `ALTER TABLESPACE REDUCE MAX` | Release free extents back to filesystem | `ALTER TABLESPACE ts_app REDUCE MAX` | [C-04](03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md) |
| `LIST TABLESPACES` | Summary of tablespace states and IDs | `db2 "LIST TABLESPACES SHOW DETAIL"` | [C-04](03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md) |

---

## 4. Maintenance, Reorganization & Statistics

| Command / Statement | Primary Use | Baseline Syntax | Lesson Reference |
|---|---|---|---|
| `REORGCHK` | Evaluate table/index fragmentation formulas | `db2 "REORGCHK CURRENT SCHEMA"` | [C-06](03-sql-catalogs-storage-utilities/C-06-runstats-reorgchk-table-index-reorg.md) |
| `REORG TABLE (Classic)` | Offline shadow-copy table reorganization | `db2 "REORG TABLE app.orders USE TEMPSPACE1 ALLOW READ ACCESS"` | [C-06](03-sql-catalogs-storage-utilities/C-06-runstats-reorgchk-table-index-reorg.md) |
| `REORG TABLE (Inplace)` | Online in-place table reorganization | `db2 "REORG TABLE app.orders INPLACE ALLOW WRITE ACCESS NOTRUNCATE"` | [C-06](03-sql-catalogs-storage-utilities/C-06-runstats-reorgchk-table-index-reorg.md) |
| `REORG TABLE PAUSE/RESUME/STOP` | Control online reorganization state | `db2 "REORG TABLE app.orders INPLACE PAUSE"` | [C-06](03-sql-catalogs-storage-utilities/C-06-runstats-reorgchk-table-index-reorg.md) |
| `REORG INDEXES` | Rebuild or cleanup indexes | `db2 "REORG INDEXES ALL FOR TABLE app.orders ALLOW WRITE ACCESS CLEANUP ONLY ALL"` | [C-06](03-sql-catalogs-storage-utilities/C-06-runstats-reorgchk-table-index-reorg.md) |
| `RUNSTATS` | Collect distribution statistics and index stats | `db2 "RUNSTATS ON TABLE app.orders WITH DISTRIBUTION AND SAMPLED DETAILED INDEXES ALL ALLOW WRITE ACCESS"` | [C-06](03-sql-catalogs-storage-utilities/C-06-runstats-reorgchk-table-index-reorg.md), [H-03](08-performance-concurrency-maintenance/H-03-statistics-cardinality-skew-reopt-rebind.md) |
| `SET INTEGRITY` | Check constraints after LOAD or ALTER | `db2 "SET INTEGRITY FOR app.orders IMMEDIATE CHECKED FOR EXCEPTION IN app.orders USE app.orders_exc"` | [C-07](03-sql-catalogs-storage-utilities/C-07-integrity-pending-states-exceptions-packages.md) |
| `db2rbind` | Rebind all packages in a database | `db2rbind LABDB -l /tmp/rbind.log all` | [C-07](03-sql-catalogs-storage-utilities/C-07-integrity-pending-states-exceptions-packages.md), [I-02](09-change-upgrades-migration-architecture/I-02-fix-packs-install-copies-topology-sequencing.md) |

---

## 5. Data Movement Utilities

| Command | Primary Use | Baseline Syntax | Lesson Reference |
|---|---|---|---|
| `EXPORT` | Extract table or query data to IXF/DEL | `db2 "EXPORT TO /backup/data/ord.ixf OF IXF SELECT * FROM app.orders"` | [C-05](03-sql-catalogs-storage-utilities/C-05-export-import-load-ingest-db2move-db2look.md) |
| `IMPORT` | Load data via transactional SQL engine | `db2 "IMPORT FROM /backup/data/ord.ixf OF IXF COMMITCOUNT 5000 INSERT INTO app.orders"` | [C-05](03-sql-catalogs-storage-utilities/C-05-export-import-load-ingest-db2move-db2look.md) |
| `LOAD` | High-speed direct-page insert utility | `db2 "LOAD FROM /backup/data/ord.ixf OF IXF INSERT INTO app.orders COPY YES TO /backup/load COPY"` | [C-05](03-sql-catalogs-storage-utilities/C-05-export-import-load-ingest-db2move-db2look.md) |
| `LOAD QUERY` | Check status of load operation | `db2 "LOAD QUERY TABLE app.orders"` | [C-05](03-sql-catalogs-storage-utilities/C-05-export-import-load-ingest-db2move-db2look.md) |
| `INGEST` | Continuous high-concurrency ingestion | `db2 "INGEST FROM FILE ord.csv FORMAT DELIMITED ( $c1 INT, $c2 CHAR(10) ) INSERT INTO app.orders VALUES($c1, $c2)"` | [C-05](03-sql-catalogs-storage-utilities/C-05-export-import-load-ingest-db2move-db2look.md) |
| `db2move` | Mass schema table movement | `db2move LABDB EXPORT -sn APP` / `db2move LABDB LOAD -sn APP` | [C-05](03-sql-catalogs-storage-utilities/C-05-export-import-load-ingest-db2move-db2look.md), [I-04](09-change-upgrades-migration-architecture/I-04-cross-platform-migration-endianness-reconciliation.md) |
| `db2look` | Extract DDL, statistics, and configuration | `db2look -d LABDB -e -a -x -o /tmp/schema.sql` | [C-05](03-sql-catalogs-storage-utilities/C-05-export-import-load-ingest-db2move-db2look.md), [I-04](09-change-upgrades-migration-architecture/I-04-cross-platform-migration-endianness-reconciliation.md) |

---

## 6. Backup, Restore & Recovery Commands

| Command | Primary Use | Baseline Syntax | Lesson Reference |
|---|---|---|---|
| `BACKUP DATABASE (Offline Full)` | Cold complete database backup | `db2 "BACKUP DATABASE LABDB TO /db2bkp COMPRESS"` | [F-03](06-logging-backup-recovery/F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md) |
| `BACKUP DATABASE (Online Full)` | Hot complete database backup with logs | `db2 "BACKUP DATABASE LABDB ONLINE TO /db2bkp COMPRESS INCLUDE LOGS"` | [F-03](06-logging-backup-recovery/F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md) |
| `BACKUP DATABASE (Incremental)` | Cumulative changes since last full | `db2 "BACKUP DATABASE LABDB ONLINE INCREMENTAL TO /db2bkp COMPRESS"` | [F-03](06-logging-backup-recovery/F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md) |
| `BACKUP DATABASE (Delta)` | Changes since last backup of any type | `db2 "BACKUP DATABASE LABDB ONLINE INCREMENTAL DELTA TO /db2bkp COMPRESS"` | [F-03](06-logging-backup-recovery/F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md) |
| `BACKUP DATABASE (Tablespace)` | Online backup of specific tablespace | `db2 "BACKUP DATABASE LABDB TABLESPACE (USERSPACE1) ONLINE TO /db2bkp"` | [F-03](06-logging-backup-recovery/F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md), [F-08](06-logging-backup-recovery/F-08-tablespace-backup-recovery-mrt.md) |
| `db2ckbkp` | Verify image integrity without restoring | `db2ckbkp -h /db2bkp/LABDB.0.db2inst1.DBPART000.20261210120000.001` | [F-04](06-logging-backup-recovery/F-04-backup-execution-progress-history-db2ckbkp.md) |
| `db2ckrst` | Query incremental restore chain order | `db2ckrst -d LABDB -t 20261210120000 -r database` | [F-06](06-logging-backup-recovery/F-06-incremental-delta-restore-chains-db2ckrst.md) |
| `RESTORE DATABASE (Full)` | Restore full database image | `db2 "RESTORE DATABASE LABDB FROM /db2bkp TAKEN AT 20261210120000"` | [F-05](06-logging-backup-recovery/F-05-full-redirected-restore-alternate-targets.md) |
| `RESTORE DATABASE (Redirected)` | Generate redirect script or change paths | `db2 "RESTORE DATABASE LABDB FROM /db2bkp TAKEN AT 20261210120000 REDIRECT GENERATE SCRIPT /tmp/redir.clp"` | [F-05](06-logging-backup-recovery/F-05-full-redirected-restore-alternate-targets.md) |
| `RESTORE DATABASE (Automatic)` | Automatic incremental restore | `db2 "RESTORE DATABASE LABDB INCREMENTAL AUTOMATIC FROM /db2bkp TAKEN AT 20261210150000"` | [F-06](06-logging-backup-recovery/F-06-incremental-delta-restore-chains-db2ckrst.md) |
| `ROLLFORWARD DATABASE` | Roll forward logs to end or point in time | `db2 "ROLLFORWARD DATABASE LABDB TO END OF LOGS AND COMPLETE"` / `db2 "ROLLFORWARD DATABASE LABDB TO 2026-12-10-14.30.00.000000 USING LOCAL TIME AND COMPLETE"` | [F-07](06-logging-backup-recovery/F-07-rollforward-end-of-logs-pit-missing-logs.md) |
| `ROLLFORWARD QUERY STATUS` | Inspect rollforward progress & MRT | `db2 "ROLLFORWARD DATABASE LABDB QUERY STATUS"` | [F-07](06-logging-backup-recovery/F-07-rollforward-end-of-logs-pit-missing-logs.md) |
| `LIST HISTORY BACKUP` | Query recovery history entries | `db2 "LIST HISTORY BACKUP ALL FOR LABDB"` | [F-02](06-logging-backup-recovery/F-02-rpo-rto-backup-design-retention-rehearsal.md), [F-04](06-logging-backup-recovery/F-04-backup-execution-progress-history-db2ckbkp.md) |
| `db2relocatedb` | Rename DB or relocate paths in place | `db2relocatedb -f /tmp/relocate_qadb.cfg` | [F-05](06-logging-backup-recovery/F-05-full-redirected-restore-alternate-targets.md) |
| `db2inidb` | Initialize mounted SAN/mirror snapshot clone | `db2inidb LABDB AS SNAPSHOT` | [F-03](06-logging-backup-recovery/F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md) |
| `RESTART DATABASE` / `AUTORESTART` | Trigger crash recovery after ungraceful shutdown | `db2 "RESTART DATABASE LABDB [WRITE RESUME]"` | [F-09](06-logging-backup-recovery/F-09-recovery-failure-drills-decision-trees-rto.md) |
| `RECOVER DROPPED TABLE` | Extract dropped table during tablespace rollforward | `db2 "ROLLFORWARD DB LABDB TO END OF LOGS AND STOP TABLESPACE (USERSPACE1) RECOVER DROPPED TABLE <id> TO /tmp/exp"` | [F-08](06-logging-backup-recovery/F-08-tablespace-backup-recovery-mrt.md) |

---

## 7. High Availability & Replication (HADR / Q Rep)

| Command | Primary Use | Baseline Syntax | Lesson Reference |
|---|---|---|---|
| `START HADR AS STANDBY` | Start standby log-receiving engine | `db2 "START HADR ON DATABASE LABDB AS STANDBY"` | [G-03](07-hadr-replication-topologies/G-03-hadr-setup-takeover-reintegration-failback.md) |
| `START HADR AS PRIMARY` | Start primary log-shipping engine | `db2 "START HADR ON DATABASE LABDB AS PRIMARY"` | [G-03](07-hadr-replication-topologies/G-03-hadr-setup-takeover-reintegration-failback.md) |
| `TAKEOVER HADR` | Graceful planned takeover from standby | `db2 "TAKEOVER HADR ON DATABASE LABDB"` | [G-03](07-hadr-replication-topologies/G-03-hadr-setup-takeover-reintegration-failback.md) |
| `TAKEOVER HADR BY FORCE` | Unplanned emergency takeover | `db2 "TAKEOVER HADR ON DATABASE LABDB BY FORCE [PEER WINDOW ONLY]"` | [G-03](07-hadr-replication-topologies/G-03-hadr-setup-takeover-reintegration-failback.md) |
| `STOP HADR` | Disassociate HADR pairing | `db2 "STOP HADR ON DATABASE LABDB"` | [G-02](07-hadr-replication-topologies/G-02-hadr-roles-states-sync-modes-queues.md) |
| `db2pd -hadr` | Fast latch-free HADR state dump | `db2pd -db LABDB -hadr` | [G-02](07-hadr-replication-topologies/G-02-hadr-roles-states-sync-modes-queues.md), [G-04](07-hadr-replication-topologies/G-04-hadr-delay-transport-replay-diagnosis.md) |
| `asnqccmd` | Manage Q Replication Capture program | `asnqccmd capture_server=SRCDB capture_schema=ASN status` | [G-05](07-hadr-replication-topologies/G-05-q-replication-sql-replication-cdc.md) |
| `asnqacmd` | Manage Q Replication Apply program | `asnqacmd apply_server=TGTDB apply_schema=ASN status` | [G-05](07-hadr-replication-topologies/G-05-q-replication-sql-replication-cdc.md) |

---

## 8. Diagnostics & Monitoring Tools

| Tool / Function | Primary Use | Baseline Syntax | Lesson Reference |
|---|---|---|---|
| `db2diag` | Filter and format `db2diag.log` | `db2diag -H 2h -level "Severe,Error" -fmt "%{timestamp} %{msg}\n"` | [E-02](05-monitoring-diagnostics/E-02-db2diag-nfy-diagnostic-signatures-fodc.md) |
| `db2fodc` | Trigger First Occurrence Data Collection | `db2fodc -hang -db LABDB` / `db2fodc -perf -db LABDB` | [E-02](05-monitoring-diagnostics/E-02-db2diag-nfy-diagnostic-signatures-fodc.md) |
| `db2pd` | Shared-memory problem determination | `db2pd -db LABDB -applications -transactions -locks -wlocks -mempools -edus` | [E-03](05-monitoring-diagnostics/E-03-db2pd-mon-get-snapshots.md) |
| `MON_GET_CONNECTION` | Live connection metrics and status | `SELECT * FROM TABLE(MON_GET_CONNECTION(NULL,-2))` | [E-04](05-monitoring-diagnostics/E-04-connections-applications-uow-long-running.md) |
| `MON_GET_UNIT_OF_WORK` | Active unit-of-work status & log space | `SELECT * FROM TABLE(MON_GET_UNIT_OF_WORK(NULL,-2))` | [E-04](05-monitoring-diagnostics/E-04-connections-applications-uow-long-running.md) |
| `MON_GET_TABLESPACE` | Live tablespace utilization and page counts | `SELECT * FROM TABLE(MON_GET_TABLESPACE('',-2))` | [C-04](03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md) |
| `MON_GET_BUFFERPOOL` | Bufferpool read counts and hit ratios | `SELECT * FROM TABLE(MON_GET_BUFFERPOOL('',-2))` | [E-06](05-monitoring-diagnostics/E-06-db2-os-observability-metrics-alerts.md), [H-06](08-performance-concurrency-maintenance/H-06-bufferpools-sort-pckcache-memory-pressure.md) |
| `MON_GET_PKG_CACHE_STMT` | Package cache SQL statements & stats | `SELECT * FROM TABLE(MON_GET_PKG_CACHE_STMT(NULL,NULL,NULL,-2))` | [H-01](08-performance-concurrency-maintenance/H-01-baselines-workload-time-spent-isolation.md), [H-04](08-performance-concurrency-maintenance/H-04-index-query-design-read-write-costs.md) |
| `MON_GET_LOCKWAITS` | Active lock holder/waiter chains | `SELECT * FROM TABLE(MON_GET_LOCKWAITS(NULL,-2))` | [H-05](08-performance-concurrency-maintenance/H-05-locks-deadlocks-isolation-concurrency.md) |
| `db2exfmt` | Format access plan from EXPLAIN tables | `db2exfmt -d LABDB -1 -o plan.txt` | [H-02](08-performance-concurrency-maintenance/H-02-compilation-access-plans-explain-db2exfmt.md) |
| `FORCE APPLICATION` | Terminate rogue connection or long UOW | `db2 "FORCE APPLICATION (123)"` | [E-04](05-monitoring-diagnostics/E-04-connections-applications-uow-long-running.md) |
| `LIST INDOUBT TRANSACTIONS` | Inspect/resolve 2PC / XA indoubt transactions | `db2 "LIST INDOUBT TRANSACTIONS"` | [E-04](05-monitoring-diagnostics/E-04-connections-applications-uow-long-running.md) |
| `SYSPROC.ADMIN_MOVE_TABLE` | Move/compress/re-partition table online | `CALL SYSPROC.ADMIN_MOVE_TABLE('APP','ORDERS', ... ,'MOVE')` | [C-04](03-sql-catalogs-storage-utilities/C-04-tablespaces-stogroups-autoresize-reclaim.md) |
| `db2support` | Collect IBM Support diagnostic bundle | `db2support /tmp/sup -d LABDB -c -s` | [E-02](05-monitoring-diagnostics/E-02-db2diag-nfy-diagnostic-signatures-fodc.md) |
| `INSPECT` / `db2dart` | Online / offline page corruption checks | `db2 "INSPECT CHECK DATABASE RESULTS KEEP insp.out"` | [E-02](05-monitoring-diagnostics/E-02-db2diag-nfy-diagnostic-signatures-fodc.md) |
| `dsmtop` | Real-time interactive CLI monitor | `dsmtop -d LABDB -n localhost -p 50000 -u db2inst1` | [E-03](05-monitoring-diagnostics/E-03-db2pd-mon-get-snapshots.md) |
| `db2advis` / `db2batch` | Index Design Advisor & SQL benchmark | `db2advis -d LABDB -i work.sql -m I` | [H-04](08-performance-concurrency-maintenance/H-04-index-query-design-read-write-costs.md) |
