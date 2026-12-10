# K-04: Enterprise Capstone: Architecture, Security, Recovery, Performance, and Operations

```
Lesson ID: K-04
Domain: 11-senior-dba-capstone
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (Complete Enterprise OLTP + Reporting Platform Blueprint)
Platform/Topology Notes:
  - Synthesizes all 10 technical domains (A–J) into a unified, auditable enterprise architecture and verification suite.
  - Addresses Standalone+HADR, pureScale, and DPF selection trade-offs across Linux x86-64, AIX, and Windows boundaries.
Required Authority: Principal DBA / Enterprise Architect (`SYSADM`, `SECADM`, `DBADM`, `WLMADM`, `SYSMON`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Design, justify, and verify a complete greenfield **Enterprise IBM Db2 LUW 12.1 Platform** spanning **1) Host/Linux/Storage topology & headroom**, **2) 3-Layer HA/DR/Backup resilience**, **3) Zero-trust Security (TLS 1.3, Native Encryption, `SECADM` Separation, RCAC, Audit)**, **4) Performance & WLM isolation**, and **5) Canary-gated Automation & SRE Observability**—avoiding hidden cross-domain gaps.

**When to use:** Architecting new mission-critical enterprise Db2 systems, conducting pre-go-live Operational Readiness Reviews (ORRs), or preparing for senior/principal DBA technical design reviews.

**Safest first step:** Audit every architectural pillar against a formal **Cross-Domain Readiness Rubric** so a strong HA design isn't undermined by an un-backed-up `.p12` keystore, an un-tested restore, or `THP=always` on Linux!

---

## 2. Learn the Concept

### The Five-Pillar Enterprise Db2 12.1 Reference Blueprint

```mermaid
flowchart TD
    subgraph P1["1. Linux & Storage Foundation (A & I-06)"]
        OS["RHEL 9 | THP=never | swappiness=1 | LimitNOFILE=65536\n1:1 vCPU Reserved (0% Steal) | Separate Failure Domains"]
        Disk["XFS noatime | Direct I/O\nDedicated /db2log (<5ms) | /db2data (2x Largest Table REORG Reserve)"]
    end

    subgraph P2["2. Resilience: HA + DR + Immutable Backup (F & G)"]
        HA["Local HA Standby (NEARSYNC, PEER_WINDOW=300)\n+ Pacemaker STONITH + ACR"]
        DR["Cross-Region DR Standby (ASYNC/SUPERASYNC, SPOOL=AUTO)"]
        BKP["Weekly Online Full + Daily Delta (ENCRYPT + INCLUDE LOGS)\nImmutable Vault + Quarterly PIT Rehearsal"]
    end

    subgraph P3["3. Defense-in-Depth Security (D)"]
        Sec["TLS 1.2/1.3 (50443) + SERVER_ENCRYPT/KERBEROS\nNative AES-256 Encryption + Off-Host .p12/KMIP Custody\nSYSADM != SECADM != DATAACCESS | RCAC Masks | Audit Policy"]
    end

    subgraph P4["4. Performance & Governance (C & H)"]
        Perf["STMM + BP Isolation | CUR_COMMIT=ON | LOCKTIMEOUT=30\nWLM Service Classes + Thresholds | RUNSTATS Profiles"]
    end

    subgraph P5["5. Automation & SRE Ops (E & J)"]
        Ops["MON_GET_* Delta SLIs + db2pd P1 Freeze | DIAGSIZE=1024\nsystemd Timers + Vault Secrets | Canary/Wave Rollouts"]
    end

    P1 --> P2 --> P3 --> P4 --> P5
```

### Common Cross-Domain Architectural Traps Caught in Capstone Reviews:
1. **"Encrypted Database + Lost Keystore":** Enabling `CREATE DATABASE ... ENCRYPT` without copying `.p12`/`.sth` (and keeping rotated master keys!) to the DR site and immutable vault renders DR and backups useless (`D-04`).
2. **"HADR Without Immutable PIT Backups":** Relying on 3-node HADR for everything leaves zero protection against an accidental `DROP TABLE` or ransomware (`G-01`).
3. **"Tiny Standby / Tiny WAN":** Sizing Standby at 50% of Primary CPU or sizing WAN for average daily log rate collapses production on failover or nightly `REORG` (`I-06`).
4. **"Unthrottled Ad-Hoc BI on OLTP Primary":** Allowing Excel/BI users into `SYSDEFAULTUSERCLASS` alongside checkout OLTP without WLM thresholds or `DB2_HADR_ROS` isolation causes lock/CPU storms (`H-07`).

---

## 3. Choose an Approach

| Enterprise Requirement | Blueprint Choice | Key Verification Proof |
|---|---|---|
| **99.99% SLA, RPO=0 local, RPO<1m regional, PIT=4h** | Primary + Local `NEARSYNC` HA + Remote `ASYNC` DR + Encrypted Vault Backups | `MON_GET_HADR`, `db2ckbkp`, Quarterly RTO Drill (`K-02`) |
| **99.999% Zero-Downtime Active-Active OLTP** | **pureScale** (2+ Members, 2 CFs, GPFS) + Remote HADR DR Cluster | `db2instance -list` (`PEER` CF), WLB failover test |
| **Strict Regulatory PII & Separation of Duties** | Separate `SECADM` from `SYSADM`/`DBADM`; RCAC `MASK`/`PERMISSION`; `CREATE AUDIT POLICY` | `AUTH_LIST_AUTHORITIES_FOR_AUTHID`, `SYSCAT.CONTROLS` |
| **Automated Zero-Surprise Fleet Ops** | `systemd` timers + `ibm_db_dbi` `?` bindings + Canary -> Standby Wave -> Primary Wave | Per-target JSON receipts & `env -i` test passes |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Requirements & Sizing (A-01, I-06) ]    Define SLAs, failure domains, 2x REORG & N+1 parity.
[ Phase 2: Host & Engine Hardening (A-02..05, B) ] Enforce THP=never, LimitNOFILE, XFS, UTC Chrony, STMM.
[ Phase 3: Security & Encryption Gate (D-01..05) ] Deploy TLS 1.3, Native Encrypt + Key Vault, Roles, RCAC, Audit.
[ Phase 4: Resilience & WLM Gate (F, G, H) ]       Enable LOGARCHMETH1, HADR, ACR, WLM, RUNSTATS profiles.
[ Phase 5: Operational Readiness Review (E, J, K) ] Pass full verification suite + GameDay DR & P1 drills!
```

---

## 5. Do the Work

### Branch 1: Execute the Complete Enterprise Operational Readiness Verification Suite
*Target:* Production-Candidate Db2 12.1 Host (`LABDB`)  
*Identity:* `db2inst1` + `SECADM` + OS `root`  
*Required Authority:* Read-only audit privileges across OS, `SYSADM`/`SYSMON`, and `SECADM`

#### Step 1: Precheck Audit Scope, Authorities, and Active Instance
```bash
id
pgrep -o db2sysc >/dev/null && echo "db2sysc active" || echo "ERROR: db2sysc not running"
db2 "CONNECT TO LABDB" && db2 "CONNECT RESET"
```

#### Step 2: Host & Kernel Readiness Check (Domain A)
```bash
# 1. Virtualization & NUMA & THP & Swappiness & Chrony
systemd-detect-virt
cat /sys/kernel/mm/transparent_hugepage/enabled   # Must show [never]
sysctl vm.zone_reclaim_mode vm.swappiness         # Expect 0 and 1..10
cat /proc/"$(pgrep -o db2sysc)"/limits | grep -E "Max open files|Max processes"
chronyc tracking | grep -E "System time|Leap status"
mount | grep -E "db2data|db2log|db2arch"          # Verify noatime,nodiratime
```

#### Step 3: Engine, Diagnostic & Logging Readiness Check (Domains B, E, F)
```bash
# 2. Version, License, Diag rotation, Archive logging & Retention
db2level
db2licm -l | grep -E "Product name|Status"
db2 "GET DBM CFG SHOW DETAIL" | grep -iE "DIAGSIZE|UTIL_IMPACT_LIMIT|INSTANCE_MEMORY|SSL_SVCENAME|KEYSTORE"
db2 "GET DB CFG FOR LABDB SHOW DETAIL" | grep -iE "LOGARCHMETH|FAILARCHPATH|TRACKMOD|AUTO_DEL_REC_OBJ|LOCKTIMEOUT|CUR_COMMIT|LOGINDEXBUILD"
db2 "LIST HISTORY BACKUP ALL FOR LABDB" | tail -n 10
```

#### Step 4: Security, HADR & Performance Governance Check (Domains D, G, H)
```bash
# 3. Separation of duties, Encryption, RCAC, Audit, HADR & WLM
db2 "CONNECT TO LABDB"
db2 "SELECT GRANTEE, SECURITYADMAUTH, DATAACCESSAUTH, DBADMAUTH FROM SYSCAT.DBAUTH WHERE GRANTEE IN ('DB2INST1', 'PUBLIC')"
db2 "SELECT OBJECT_TYPE, ALGORITHM, KEY_LENGTH, MASTER_KEY_LABEL FROM TABLE(SYSPROC.ADMIN_GET_ENCRYPTION_INFO())"
db2 "SELECT COUNT(*) AS RCAC_CONTROLS FROM SYSCAT.CONTROLS WHERE ENABLED='Y'"
db2 "SELECT AUDITPOLICYNAME FROM SYSCAT.AUDITPOLICIES"
db2 "SELECT HADR_ROLE, HADR_STATE, HADR_SYNCMODE, LOG_GAP FROM TABLE(MON_GET_HADR(-2))"
db2 "SELECT THRESHOLDNAME, ENABLED FROM SYSCAT.THRESHOLDS"
db2 "SELECT COUNT(*) AS INVALID_PKGS FROM SYSCAT.PACKAGES WHERE VALID != 'Y'"
db2 "CONNECT RESET"
```

#### Step 5: Expected Result
- Every single pillar returns verifiable compliance evidence (`THP=[never]`, `DIAGSIZE>0`, `LOGARCHMETH1` active, `AUTO_DEL_REC_OBJ=ON`, `CUR_COMMIT=ON`, `LOCKTIMEOUT=30`, `AES-256` encrypted, `SYSADM` separated from `DATAACCESS`, `HADR=PEER`, `0` invalid packages).

#### Step 6: Rollback / Escalation Boundary
```bash
db2 "CONNECT RESET" >/dev/null 2>&1 || true
db2 terminate >/dev/null 2>&1 || true
```
- **Read-only audit boundary:** This verification suite changes zero OS, instance, or database settings.
- **Escalation boundary:** If any pillar fails (e.g., `DB2INST1` still holds `DATAACCESS`, `.p12` keystore is absent from DR, `THP != [never]`, or `AUTO_DEL_REC_OBJ=OFF`), mark the Operational Readiness Review **NO-GO** and escalate remediation to the owning `SECADM`, Linux SA, or DBA before production cutover.

---

## 6. Worked Example

### Realistic Scenario: Enterprise Operational Readiness Review (ORR) Scorecard for `FIN_CORE`
Before approving go-live for a 4 TB Tier-0 financial Db2 12.1 platform:

```text
ORR Audit Summary (FIN_CORE):
[PASS] Pillar 1 (Linux/Storage): Bare-metal 64-core / 512 GB RAM, THP=[never], NVMe /db2log w_await=0.4ms, 2x REORG reserve verified.
[PASS] Pillar 2 (HA/DR/Backup): Local NEARSYNC HADR (0.8ms RTT, separate AZ) + Remote DR ASYNC + Daily encrypted vault backups.
[FAIL] Pillar 3 (Security): Found db2inst1 still held DATAACCESS + DBADM from initial CREATE DATABASE; .p12 keystore wasn't replicated to DR!
       -> Remediation: SECADM revoked DATAACCESS/DBADM from db2inst1; synced .p12 + .sth to DR vault & tested encrypted restore!
[PASS] Pillar 4 (Perf/WLM): BP_OLTP isolated from BP_RPT; LOCKTIMEOUT=30; CUR_COMMIT=ON; WLM stops ad-hoc > 10m.
[PASS] Pillar 5 (Ops/Auto): systemd timers + MON_GET_* delta SLIs + canary rollout verified; K-02 DR drill RTO = 42m (< 60m SLA).
Result: Go-Live APPROVED after closing Pillar 3 findings!
```

**Interpretation:**
- Even a strong platform almost went live with two silent security/recovery defects (`db2inst1` holding `DATAACCESS` and missing `.p12` DR replication) caught only by the 5-Pillar Cross-Domain ORR!

---

## 7. Diagnose Problems

### Issue 1: "Everything Passed Unit Tests, Yet Production Fails Under Combined Load & Backup"
- **Symptom:** App works in QA, HADR works when idle, Backup works alone—but at 02:00 AM when Backup + `REORG` + Nightly Batch overlap, HADR falls 30 GB behind and OLTP stalls!
- **Evidence Collection:** Check `UTIL_IMPACT_LIMIT`, `HADR_SPOOL_LIMIT`, `LOGINDEXBUILD`, and WAN/I/O saturation (`iostat -xz`, `MON_GET_HADR`).
- **Root Cause:** Domains were tested in isolation instead of under **combined operational concurrency** (unthrottled backup starving I/O, unthrottled `REORG` flooding HADR spool/WAN, missing WLM batch queue).
- **Safe Correction:** Enforce `UTIL_IMPACT_LIMIT 20`, `HADR_SPOOL_LIMIT AUTOMATIC`, WLM batch concurrency caps (`H-07`), and schedule `REORG` outside peak batch windows.
- **Recheck:** Run combined load + backup + HADR stress test in staging.
- **Unsafe Fix to Avoid:** Never skip backups or turn off HADR logging to make nightly batch finish faster!

### Issue 2: Keystore / Certificate Expiry Causes Simultaneous Outage Across Primary & Standby
- **Symptom:** On the 1-year anniversary of deployment, TLS handshake fails (`SQL5043N` / `PKIX path building failed`) on **both** Primary and Standby simultaneously!
- **Evidence Collection:** `gsk8capicmd_64 -cert -details -db ... -stashed` (`NotAfter` date).
- **Root Cause:** TLS certificates were generated with a 1-year expiry and zero automated certificate expiry alerting in observability (`E-06` / `J-05`).
- **Safe Correction:** Add a weekly `systemd` timer checking `gsk8capicmd_64` certificate `NotAfter` dates (alerting at `30`, `14`, and `7` days before expiry), and rotate certs rolling-style via Standby-first takeover (`I-02`).
- **Recheck:** Confirm certificate expiry monitor emits days-remaining SLI.
- **Unsafe Fix to Avoid:** Never generate 30-year self-signed certs in production—use enterprise CA automation and expiry monitoring!

---

## 8. Practice

### Guided Lab: Execute the End-to-End Capstone ORR Checklist on `LABDB`

#### Lab Objectives:
1. Execute the consolidated 5-Pillar ORR verification script against `LABDB`.
2. Identify every gap between `LABDB`'s current disposable lab state and an enterprise production baseline.
3. Document a prioritized remediation plan.

#### Step-by-Step Procedure:
```bash
# Run read-only 5-Pillar Capstone Audit on LABDB
echo "=== PILLAR 1: HOST & KERNEL ==="
cat /sys/kernel/mm/transparent_hugepage/enabled 2>/dev/null || true
sysctl vm.zone_reclaim_mode vm.swappiness 2>/dev/null || true

echo "=== PILLAR 2: ENGINE, LOGGING & BACKUP ==="
db2level | head -n 3
db2 "GET DBM CFG" | grep -iE "DIAGSIZE|UTIL_IMPACT_LIMIT|INSTANCE_MEMORY"
db2 "GET DB CFG FOR LABDB" | grep -iE "LOGARCHMETH1|TRACKMOD|AUTO_DEL_REC_OBJ|LOCKTIMEOUT|CUR_COMMIT"

echo "=== PILLAR 3: SECURITY & ENCRYPTION ==="
db2 "CONNECT TO LABDB"
db2 "SELECT GRANTEE, SECURITYADMAUTH, DATAACCESSAUTH, DBADMAUTH FROM SYSCAT.DBAUTH WHERE GRANTEE IN ('DB2INST1','PUBLIC')"
db2 "SELECT COUNT(*) AS ENC_INFO_ROWS FROM TABLE(SYSPROC.ADMIN_GET_ENCRYPTION_INFO())"
db2 "SELECT COUNT(*) AS RCAC_ACTIVE FROM SYSCAT.CONTROLS WHERE ENABLED='Y'"

echo "=== PILLAR 4 & 5: WLM, HEALTH & PACKAGES ==="
db2 "SELECT COUNT(*) AS INVALID_PKGS FROM SYSCAT.PACKAGES WHERE VALID != 'Y'"
db2 "SELECT COUNT(*) AS THRESHOLDS FROM SYSCAT.THRESHOLDS WHERE ENABLED='Y'"
db2 "CONNECT RESET"
```

**Expected Result:** Produces a clear gap assessment showing exactly which enterprise controls are active vs. missing on `LABDB`.

#### Safe Failure Drill:
Run a read-only ORR gate check against `LABDB` to observe `[FAIL] NO-GO` detection when enterprise controls (such as `DATAACCESS` revocation on `DB2INST1` or archive logging) are not yet enabled in a disposable lab:
```bash
db2 "CONNECT TO LABDB" >/dev/null
DATAACC=$(db2 -x "SELECT DATAACCESSAUTH FROM SYSCAT.DBAUTH WHERE GRANTEE='DB2INST1'" | tr -d '[:space:]')
LOGMETH=$(db2 -x "SELECT VALUE FROM SYSIBMADM.DBCFG WHERE NAME='logarchmeth1'" | tr -d '[:space:]')
echo "DB2INST1 DATAACCESS=${DATAACC} | LOGARCHMETH1=${LOGMETH}"
if [[ "${DATAACC}" == "Y" || "${LOGMETH}" == "OFF" ]]; then
    echo "[FAIL] ORR Gate = NO-GO (remediate Pillar 2/3 gaps before production sign-off)"
else
    echo "[PASS] Pillar 2/3 baseline checks passed"
fi
db2 "CONNECT RESET" >/dev/null
```

#### Cleanup / Reset:
```bash
db2 "CONNECT RESET" >/dev/null 2>&1 || true
db2 terminate >/dev/null 2>&1 || true
unset DATAACC LOGMETH 2>/dev/null || true
```
*(Read-only ORR verification lab; no database objects, grants, or configuration parameters were modified.)*

#### Explanation:
Cross-domain ORR checks catch silent production blockers—such as `DB2INST1` retaining `DATAACCESS`, `LOGARCHMETH1=OFF`, or missing RCAC/thresholds—by validating OS, resilience, security, performance, and operational controls together rather than in isolated unit tests.

---

## 9. Check Understanding

1. **Why does a complete enterprise Db2 design require *all three* of HA (HADR/pureScale), DR (Cross-Region), and Immutable PIT Backups?**  
   *Answer:* HA protects against local host/rack/AZ crashes with zero RPO and seconds/minutes RTO; DR protects against regional datacenter loss; and Immutable PIT Backups protect against **logical destruction** (`DROP TABLE`, `DELETE`, bad code, ransomware) which HA/DR replicate instantaneously everywhere!

2. **What four silent defects most frequently fail Operational Readiness Reviews (ORRs) on otherwise well-built Db2 platforms?**  
   *Answer:* (1) `db2inst1` retaining `DATAACCESS` / `SECADM` (violating separation of duties); (2) Native Encryption `.p12` keystores not backed up or synced to DR; (3) `AUTO_DEL_REC_OBJ = OFF` or missing `2x largest table` REORG disk headroom; and (4) never running a timed end-to-end DR restore rehearsal (`K-02`).

3. **How do Domains A through J depend on one another during a live production incident?**  
   *Answer:* OS/storage health (`A`) underpins logging and bufferpool latency (`B`, `F`, `H`); security/connectivity layers (`D`) gate client access; observability (`E`) and safe automation (`J`) preserve non-destructive evidence and enforce bounded rollouts; and change discipline (`I`) ensures updates always preserve a tested fallback path (`K-03`).

---

## 10. Look It Up Later

### Enterprise Capstone Master Sign-Off Checklist:
- [ ] **Host (A):** `THP=[never]`, `zone_reclaim_mode=0`, `swappiness<=10`, `LimitNOFILE=65536`, `noatime`, dedicated `/db2log` (`<5ms`), `0%` CPU steal, Chrony synced.
- [ ] **Resilience (F, G):** `LOGARCHMETH1` + `FAILARCHPATH`, `AUTO_DEL_REC_OBJ=ON`, `TRACKMOD=YES`, HADR `NEARSYNC`/`ASYNC` + `LOGINDEXBUILD=ON` + `HADR_SPOOL_LIMIT=AUTOMATIC` + ACR, Quarterly measured PIT restore rehearsal.
- [ ] **Security (D):** TLS 1.2/1.3 (`SSL_SVCENAME`), `SERVER_ENCRYPT`/`KERBEROS`, Native `ENCRYPT` + backed-up `.p12`/KMIP, `SYSADM != SECADM != DATAACCESS`, `PUBLIC` hardened, Audit & RCAC active.
- [ ] **Performance (C, H):** `CUR_COMMIT=ON`, `LOCKTIMEOUT=30`, `STMM` + isolated BPs, `RUNSTATS` profiles, WLM thresholds, `UTIL_IMPACT_LIMIT=20`, `2x` largest-table REORG headroom.
- [ ] **Operations (E, J, I):** `DIAGSIZE=1024`, delta `MON_GET_*` SLIs + cert expiry alerts, `systemd` timers (`env -i` verified), canary-gated fleet automation, pre-change `db2ckupgrade`/`db2ckbkp` Stop Gates.

### Related Lessons:
- [K-01: Incident Practicum: Log Full, Locks, Storage, and Connectivity](K-01-incident-practicum-log-locks-storage-net.md)
- [K-02: Recovery Practicum: Full, Incremental, Point-in-Time, and Tablespace](K-02-recovery-practicum-full-incr-pit-tbsp.md)
- [K-03: Availability/Change Practicum: HADR, Upgrade, and Rollback](K-03-availability-change-practicum-hadr-upgrade.md)

### Authoritative References:
- [IBM Documentation: Configuration parameters summary](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-configuration-summary)
- [IBM Documentation: Configuring TLS support in Db2](https://www.ibm.com/docs/en/db2/12.1?topic=server-configuring-tls-support-db2)
- [IBM Documentation: Overview of Db2 native encryption](https://www.ibm.com/docs/en/db2/12.1?topic=encryption-overview-db2-native)
- [IBM Documentation: High availability disaster recovery (HADR)](https://www.ibm.com/docs/en/db2/12.1?topic=hadr-high-availability-disaster-recovery)
- [IBM Documentation: BACKUP DATABASE command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-backup-database-command)
- [IBM Documentation: MON_GET_DATABASE table function - Get database metrics](https://www.ibm.com/docs/en/db2/12.1?topic=routines-mon_get_database-table-function-get-database-metrics)
