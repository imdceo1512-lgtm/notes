# Domain F: Logging, Backup, Restore, and Recovery

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (single-member instance `db2inst1`, database `LABDB`).  
> **Target Audience:** Database Administrators and Recovery Architects responsible for zero-data-loss logging pipelines, RPO/RTO engineering, backup verification, redirected/incremental restores, point-in-time rollforward, and disaster recovery drills.

---

## Overview

A database backup you have never tested restoring is not a backup—it is a wish. Domain F covers the complete Db2 recovery engine from first principles: how circular vs. archive logging governs recoverability, how to design retention and encryption for target RPO/RTO, and the distinct syntax, states, and failure paths for every backup and recovery branch (offline full, online full, incremental, delta, tablespace, `LOAD COPY`, snapshot, redirected restore, `db2ckrst` chains, rollforward PIT/`END OF LOGS`, and Minimum Recovery Time).

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [F-01](F-01-circular-archive-logging-chains-log-full.md) | Circular/archive logging, log paths, sizing, log chains, and log-full diagnosis | `LOGARCHMETH1`, `LOGPRIMARY`/`LOGSECOND`, `MIRRORLOGPATH`, log chains, `SQL0964C` | Reference-checked |
| [F-02](F-02-rpo-rto-backup-design-retention-rehearsal.md) | RPO/RTO, backup design, retention, capacity, encryption, and restore rehearsal | RPO/RTO sizing, `NUM_DB_BACKUPS`, `REC_HIS_RETENTN`, `AUTO_DEL_REC_OBJ`, rehearsal | Reference-checked |
| [F-03](F-03-backup-types-offline-online-incr-delta-tbsp-load-snap.md) | Backup types and command selection | Distinct Offline, Online, Full, Incremental, Delta, Tablespace, LOAD Copy, Snapshot, Vendor | Reference-checked |
| [F-04](F-04-backup-execution-progress-history-db2ckbkp.md) | Backup execution, progress, history, image verification, and failure handling | `UTIL_IMPACT_LIMIT`, `LIST UTILITIES`, `MON_GET_UTILITY`, `db2ckbkp`, `LIST HISTORY` | Reference-checked |
| [F-05](F-05-full-redirected-restore-alternate-targets.md) | Full and redirected restore, alternate targets, path changes, and post-restore validation | `REPLACE EXISTING`, `INTO NEWDB`, `REDIRECT GENERATE SCRIPT`, `SET STOGROUP PATHS` | Reference-checked |
| [F-06](F-06-incremental-delta-restore-chains-db2ckrst.md) | Automatic/manual incremental and delta restore chains | `INCREMENTAL AUTOMATIC`, manual target->base->target sequence, `db2ckrst` | Reference-checked |
| [F-07](F-07-rollforward-end-of-logs-pit-missing-logs.md) | Rollforward, end-of-logs, point-in-time recovery, STOP/COMPLETE decisions, and missing logs | `TO END OF LOGS`, PIT `USING LOCAL TIME`/`UTC`, `OVERFLOW LOG PATH`, `STOP` vs `COMPLETE` | Reference-checked |
| [F-08](F-08-tablespace-backup-recovery-mrt.md) | Tablespace backup and recovery, online/offline behavior, and consistency checks | Online tablespace backup/restore/rollforward, Minimum Recovery Time (MRT), `REBUILD` | Reference-checked |
| [F-09](F-09-recovery-failure-drills-decision-trees-rto.md) | Recovery failure drills, decision trees, legal next steps, evidence, and measured RTO | Missing log, corrupt image, wrong-order incremental, premature `COMPLETE`, RTO drills | Reference-checked |

---

## Suggested Progression

1. Master circular vs archive logging, dual/mirror/failover paths, and `SQL0964C` in **F-01**.
2. Align backup schedules, retention pruning, and encryption with RPO/RTO SLAs in **F-02**.
3. Distinguish all 8 backup methods and command options in **F-03**, then execute and verify with `db2ckbkp` in **F-04**.
4. Practice full and redirected restores (`REDIRECT GENERATE SCRIPT`) in **F-05** and incremental/delta chains (`db2ckrst`) in **F-06**.
5. Execute end-of-logs and point-in-time rollforward (`OVERFLOW LOG PATH`, `STOP`/`COMPLETE`) in **F-07**.
6. Perform online single-tablespace recovery and enforce Minimum Recovery Time rules in **F-08**.
7. Test real-world failure decision trees and measure actual RTO in **F-09**.
