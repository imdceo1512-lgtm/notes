# G-01: HA versus DR versus Backup, Failure Domains, and Service Restoration Objectives

```
Lesson ID: G-01
Domain: 07-hadr-replication-topologies
Baseline: IBM Db2 LUW 12.1 on Linux x86-64
Platform/Topology Notes:
  - Linux x86-64 / AIX / Windows: Failure domain isolation principles apply across bare-metal, KVM/VMware, PowerVM LPARs, and Cloud Availability Zones/Regions.
  - DPF / pureScale: pureScale provides active-active intra-site HA (zero-RPO member failure); cross-site DR pairs pureScale or DPF with HADR / storage replication / Q Replication.
Required Authority: Enterprise Architect / Senior DBA (read-only SLA & topology inspection via `db2pd -hadr`, `LIST HISTORY BACKUP`).
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Distinguish **High Availability (HA)**, **Disaster Recovery (DR)**, and **Immutable Backups** cleanly by **Failure Domain**, **RPO**, and **RTO**—eliminating the fatal mistake of treating HADR or SAN mirroring as a replacement for point-in-time backups.

**When to use:** Designing enterprise Db2 resilience architectures, negotiating SLAs with business stakeholders, auditing shared single points of failure (SPOFs), or classifying live outages into the right recovery layer.

**Safest first step:** Map every outage scenario (disk failure, host crash, rack/AZ power loss, region outage, accidental `DROP TABLE` / ransomware) to its exact protection layer before committing to an SLA.

---

## 2. Learn the Concept

### Why HA ≠ DR ≠ Backup

Replication and HA copy **every committed transaction—including `DROP TABLE app.orders`, `DELETE FROM app.customers`, and application logic corruption—onto the Standby in milliseconds**! Only an isolated, point-in-time recoverable backup protects against logical human error or ransomware.

```mermaid
flowchart TD
    subgraph FailureDomains["Failure Domains & Protection Layers"]
        FD1["1. Local Host / Rack / AZ Failure\n-> Protected by HA\n(pureScale or Local HADR SYNC/NEARSYNC)\nRTO: Seconds-Minutes | RPO: 0"]
        FD2["2. Regional / Datacenter Outage\n-> Protected by DR\n(Cross-Region HADR ASYNC/SUPERASYNC)\nRTO: Minutes-Hours | RPO: Bounded Seconds"]
        FD3["3. Logical Corruption / DROP TABLE / Ransomware\n-> Protected ONLY by Backup\n(Immutable Off-Host Backups + Archive Logs)\nRTO: Hours | RPO: PIT Before Error"]
    end

    SharedDep["Shared Dependency Check:\nDNS, VIP, Kerberos/LDAP, Keystores (.p12),\nApplication Connection Strings (ACR)"]
    FD1 --- SharedDep
    FD2 --- SharedDep
    FD3 --- SharedDep
```

### Critical Architectural Distinctions:
1. **High Availability (HA):** Protects against localized hardware/OS/process failures within the same datacenter or across Availability Zones (`< 2 ms` RTT). Targets **seconds-to-minutes RTO** and **zero RPO** (via HADR `SYNC`/`NEARSYNC` or pureScale).
2. **Disaster Recovery (DR):** Protects against datacenter-wide catastrophes (power grid loss, flood, fiber cut) over high-latency WAN links (`10–80 ms` RTT). Uses HADR `ASYNC` / `SUPERASYNC` (or Q Replication) so WAN latency doesn't throttle primary OLTP commits.
3. **Backup & Point-in-Time Recovery:** Protects against **time-travel threats** (`DROP TABLE`, bad batch deployment, SQL injection, ransomware) via offline/online backups + archive logs stored on **immutable/isolated** off-host media (`F-01`–`F-09`).
4. **Hidden Shared Dependencies:** An HADR standby 500 miles away still fails to restore service if it depends on a single-region Active Directory KDC, a hardcoded primary IP in app config, or an un-replicated `.p12` encryption keystore!

---

## 3. Choose an Approach

| Outage / Threat | Does HA (HADR Local) Save You? | Does DR (HADR Remote) Save You? | Does PIT Backup Save You? | Correct Action |
|---|---|---|---|---|
| **Primary host kernel panic / PSU failure** | **Yes** (automated failover via Pacemaker/TSAMP) | Yes (higher RTO/RPO) | Too slow (violates HA RTO) | Fail over to local HA Standby |
| **Datacenter power/network outage** | **No** (both local hosts down!) | **Yes** (takeover at DR site) | Too slow (hours) | Execute DR Takeover + ACR/DNS flip |
| **Accidental `DELETE` without `WHERE` at 14:00** | **NO!** (Replicated instantly!) | **NO!** (Replicated instantly!) | **Yes!** (PIT Rollforward to 13:59:59) | Restore backup to alternate DB -> PIT -> merge rows |
| **Ransomware encrypts `/db2data` & `/db2arch`** | **NO** (if shared creds/OS compromised) | **NO** (if replicated/compromised) | **Yes** (if WORM / air-gapped vault) | Rebuild clean host -> Restore from immutable vault |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Classify Failure Domains & Business SLAs ]
   - Gather RPO/RTO requirements per tier (Tier-0 Mission Critical vs Tier-2 Internal).
   - Map every component (Compute, SAN, Switch, AD/DNS, Keystore) for SPOFs.
         │
         ▼
[ Phase 2: Architect 3 Independent Layers ]
   - HA Layer: Local HADR Standby (separate host/rack/AZ) + Pacemaker/ACR.
   - DR Layer: Remote HADR Auxiliary Standby (separate region) in ASYNC/SUPERASYNC.
   - Backup Layer: Daily backups + archive logs copied to immutable off-host vault.
         │
         ▼
[ Phase 3: Eliminate Hidden Dependency Coupling ]
   - Replicate .p12 keystores / KMIP endpoints to DR.
   - Verify DNS/ACR/firewall rules allow app servers to reach DR standby.
         │
         ▼
[ Phase 4: Regular Multi-Layer Testing ]
   - Test HA failover quarterly; test DR takeover semi-annually; test PIT restore quarterly.
```

---

## 5. Do the Work

### Branch 1: Audit an Existing Deployment for Failure Domains and 3-Layer Coverage
*Target:* Db2 Server Shell & CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSMON` (Db2) + read access to host topology

#### Step 1: Precheck HA/DR Layer (`db2pd -hadr`)
```bash
# Inspect HADR status, sync mode, and peer/connect state
db2pd -db LABDB -hadr
db2 "SELECT HADR_ROLE, HADR_STATE, HADR_SYNCMODE, STANDBY_ID, HADR_CONNECT_STATUS \
     FROM TABLE(MON_GET_HADR(-2))"
```

#### Step 2: Precheck Backup & Log Layer (`LIST HISTORY` & Retention)
```bash
# Verify recent backups and archive log retention
db2 "LIST HISTORY BACKUP ALL FOR LABDB" | tail -n 20
db2 "GET DB CFG FOR LABDB" | grep -iE "LOGARCHMETH|FAILARCHPATH|AUTO_DEL_REC_OBJ|KEYSTORE"
```

#### Step 3: Expected Result
- `MON_GET_HADR` confirms active Primary/Standby pairing (and multi-standby DR if configured).
- `LIST HISTORY` confirms recent valid backups stored independently of the primary/standby data disks.

#### Step 4: Postcheck Verification — Dependency Audit
```bash
# Verify Alternate Server (ACR) and TLS/Encryption keystore readiness
db2 "LIST DB DIRECTORY" | grep -iE "Database alias|Alternate"
db2 "GET DBM CFG" | grep -iE "KEYSTORE_LOCATION|SSL_SVCENAME|AUTHENTICATION"
```

#### Step 5: Escalation / Stop Boundary
- Read-only architecture audit; do not alter production configuration during discovery.
- **Stop & Escalate:** If `LOGARCHMETH1 = OFF`, backups reside only on the primary host, `HADR_STATE != PEER` (for HA pairs), or `.p12` keystore custody / `ALTERNATE SERVER` is missing, halt production SLA sign-off and escalate to infrastructure/security owners to close the gap.

---

## 6. Worked Example

### Realistic Scenario: Reviewing an Enterprise Proposal That "Replaced Backups with HADR"
An application team proposes skipping backups and archive logging on `PROD_PAY` because "we have a 3-node HADR cluster across two regions."

```
Proposed Architecture Audit Findings:
1. Hardware Crash (Primary dies):
   -> Local HA Standby (NEARSYNC) takes over in 45s. PASS.
2. Datacenter Loss (Primary + Local Standby die):
   -> Remote DR Standby (SUPERASYNC) takes over in 8 min. PASS (with bounded RPO).
3. Logical Error (Bad deploy drops APP.LEDGER at 11:05 AM):
   -> DROP TABLE APP.LEDGER replicates via HADR log shipping to BOTH standbys in <150 ms!
   -> ZERO backups exist -> PERMANENT DATA LOSS! CRITICAL FAIL!
4. Hidden SPOF Found:
   -> Primary DB uses Native Encryption (KEYSTORE_LOCATION=/home/db2inst1/ks/db2.p12),
      and the .p12 file was never backed up off-host. If both sites burn, data is lost.
```

**Interpretation:**
- Adding daily Online Backups + `LOGARCHMETH1` + immutable off-host replication + `.p12` vault custody closes the logical corruption gap while HADR covers HA and DR SLAs.

---

## 7. Diagnose Problems

### Issue 1: HA Failover Fails During Datacenter Outage Due to Colocated Failure Domain
- **Symptom:** A single SAN storage array firmware bug or top-of-rack switch crash takes down **both** Primary and HA Standby simultaneously.
- **Evidence Collection:** Check VMware/KVM host anti-affinity rules, SAN array WWPNs, and physical rack/AZ placement (`A-01`).
- **Diagnostic Signature:** Both Primary and Standby VMs share the same hypervisor cluster, power PDU, or SAN controller.
- **Root Cause:** Infrastructure provisioning placed HA siblings inside the same physical failure domain.
- **Safe Correction:**
  1. Enforce strict **anti-affinity** rules (separate hypervisors, racks, power feeds, and storage arrays—shared-nothing for HADR!).
  2. Document failure domain boundaries in the CMDB and re-verify quarterly.
- **Recheck:** Simulate single rack/storage outage in tabletop/chaos review; confirm Standby remains online.
- **Unsafe Fix to Avoid:** Never build HADR where Primary and Standby `/db2data` reside on two LUNs from the same physical SAN array!

### Issue 2: Successful DR Takeover Followed by Application Outage Due to Un-Synced Dependencies
- **Symptom:** `TAKEOVER HADR` succeeds in 30 seconds, yet all application pods fail to connect (`SQL30082N` or `SQL30081N`).
- **Evidence Collection:**
  ```bash
  db2diag -H 15m -level "Severe,Error"
  ss -tulpn | grep -E "50000|50443"
  ```
- **Diagnostic Signature:** DR host lacks firewall rules for app subnet, lacks service account OS users in PAM, or lacks the TLS certificate / encryption `.p12` keystore.
- **Root Cause:** DR validation only tested `db2pd -hadr` between DBAs without testing end-to-end app connectivity, auth, and keystores.
- **Safe Correction:** Include **app-level smoke tests, firewall audits, PAM/LDAP reachability, and keystore sync checks** in every DR takeover playbook (`G-03`).
- **Recheck:** Run end-to-end client `db2cli validate -dsn ...` against DR host during test windows.
- **Unsafe Fix to Avoid:** Never assume "HADR state = PEER" means the DR site is actually ready for live production traffic.

---

## 8. Practice

### Guided Lab: Classify 6 Outage Scenarios and Design a 3-Layer Matrix

#### Lab Objectives:
1. Classify 6 distinct outage types into HA, DR, or Backup recovery layers.
2. Audit `LABDB` for shared dependencies (`LOGARCHMETH1`, `KEYSTORE_LOCATION`, `ALTERNATE SERVER`).

#### Scenario Classification Table (Complete & Verify):
1. **PSU failure on primary host** -> **HA** (Local HADR `NEARSYNC` / pureScale).
2. **Developer runs `TRUNCATE TABLE app.orders IMMEDIATE`** -> **Backup** (PIT recovery to alternate DB + export/load).
3. **Entire Region A loses fiber & power** -> **DR** (Cross-region HADR `ASYNC`/`SUPERASYNC` takeover).
4. **Ransomware encrypts primary + NAS backup share** -> **Immutable Air-Gapped Backup** (Vault/S3 Object Lock).
5. **Single tablespace disk corruption** -> **Backup** (Online single-tablespace restore + rollforward `F-08`).
6. **Buggy OS kernel patch hangs primary during maintenance** -> **HA** (Planned zero-loss takeover `G-03`).

```bash
# Audit LABDB local readiness checklist:
db2 "GET DB CFG FOR LABDB" | grep -iE "LOGARCHMETH|HADR|AUTO_DEL_REC_OBJ"
db2 "GET DBM CFG" | grep -iE "KEYSTORE|SSL_SVCENAME|AUTHENTICATION"
```

**Expected Result:** Every outage maps to a distinct recovery mechanism, with zero reliance on HADR for logical corruption.

#### Safe Failure Drill:
- Check what happens when `LOGARCHMETH1 = OFF` or `Alternate Server = None` in the audit output above: even if `db2pd -hadr` shows a healthy pair, missing archive logs eliminate point-in-time recovery against `DROP TABLE`, and a missing `ALTERNATE SERVER` leaves clients stranded with `SQL30081N` after a takeover.

#### Cleanup / Reset:
- Read-only lab; no database objects, HADR settings, or files were modified. Run `db2 "TERMINATE"` if you want to close the local CLP background process.

#### Explanation:
- Mapping each scenario to HA, DR, or Immutable Backup clarifies why HADR log shipping replicates destructive SQL just as faithfully as valid commits—and why `LOGARCHMETH1`, keystore replication, and ACR configuration must be audited alongside HADR.

---

## 9. Check Understanding

1. **Why does HADR (even with 3 standbys) NOT protect a database from accidental `DROP TABLE` or malicious `DELETE`?**  
   *Answer:* HADR ships and replays every physical transaction log record from the Primary to all Standbys in near real time. A committed `DROP TABLE` or `DELETE` is replicated and applied identically on every standby, destroying the data everywhere unless you have immutable point-in-time backups + archive logs.

2. **What is the core architectural difference between HA and DR in Db2 LUW?**  
   *Answer:* **HA** protects against single-host/rack/AZ faults over low-latency links (`< 2 ms` RTT), using synchronous/near-synchronous modes (`SYNC`/`NEARSYNC` or pureScale) for zero RPO and seconds-to-minutes RTO. **DR** protects against entire datacenter/region loss over higher-latency WAN links, using asynchronous modes (`ASYNC`/`SUPERASYNC`) so WAN round-trips don't slow down primary transactions.

3. **Name three "hidden dependencies" that commonly break an application after an otherwise successful DR database takeover.**  
   *Answer:* (1) Missing `.p12` Native Encryption keystore or unreachable KMIP server, (2) missing OS/PAM accounts or unreachable regional LDAP/Kerberos KDC, and (3) missing firewall rules / stale hardcoded IPs (missing ACR `<alternateserverlist>` or DNS updates).

---

## 10. Look It Up Later

### Failure Domain & SLA Quick Reference:
- [ ] **HA:** Local host/AZ failure -> HADR `SYNC`/`NEARSYNC` or pureScale (RPO ~0, RTO sec–min).
- [ ] **DR:** Regional failure -> HADR `ASYNC`/`SUPERASYNC` or Q Rep (RPO bounded, RTO min–hr).
- [ ] **Backup:** Logical corruption / ransomware -> Online Full + Incr/Delta + Archive Logs on immutable off-host vault.
- [ ] **Audit dependencies:** Keystores (`.p12`), TLS certs, PAM/AD/KDC, firewall rules, ACR alternate servers.

### Related Lessons:
- [A-01: Host Virtualization and Failure Domains](../01-host-linux-readiness/A-01-host-virtualization-failure-domains.md)
- [F-02: RPO/RTO, Backup Design, Retention, and Rehearsal](../06-logging-backup-recovery/F-02-rpo-rto-backup-design-retention-rehearsal.md)
- [G-02: HADR Roles, States, Sync Modes, and Queues](G-02-hadr-roles-states-sync-modes-queues.md)
- [G-03: HADR Setup, Takeover, Reintegration, and Failback](G-03-hadr-setup-takeover-reintegration-failback.md)

### Authoritative References:
- [IBM Documentation: High availability and disaster recovery (HADR)](https://www.ibm.com/docs/en/db2/12.1?topic=hadr-high-availability-disaster-recovery)
