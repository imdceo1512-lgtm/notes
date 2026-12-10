# G-05: Q Replication and SQL Replication Operations; Keep CDC as a Distinct Product Track

```
Lesson ID: G-05
Domain: 07-hadr-replication-topologies
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (InfoSphere Data Replication / Db2 Replication components)
Platform/Topology Notes:
  - Q Replication: Requires IBM MQ queues, `asncap`, `asnapply` (`asnqcap`/`asnqapp`), `asnclp` scripting, and `IBMQREP_*` control tables.
  - SQL Replication: Uses staging Change Data (`CD`) tables in source DB, `IBMSNAP_*` control tables, `asncap` / `asnapply` (no MQ needed).
  - IBM InfoSphere Data Replication Change Data Capture (CDC / IIDR CDC): Separate product architecture (Java-based Access Server, Management Console, `dm*` CLI / scrapers), NOT `asncap`/`asnqapp`!
  - DPF / pureScale: Q Replication natively supports multi-partition DPF and pureScale sources (reading logs across partitions/streams via `asnqcap`).
Required Authority: SYSADM/DBADM + MQ Admin (`mqm` group for Q Rep queues); SELECT/DML on `IBMQREP_*`/`IBMSNAP_*` control tables.
Verification Status: Reference-checked against official IBM Db2 12.1 & InfoSphere Data Replication documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Operate **Q Replication** (`asnqcap`, `asnqapp`, `asnqccmd`, `asnqacmd`, `asnclp`, IBM MQ queues, `IBMQREP_*` tables) and **SQL Replication** (`asncap`, `asnapply`, `CD` staging tables, `IBMSNAP_*`), while keeping **IBM InfoSphere CDC (IIDR CDC)** clearly separated as an independent agent-based product track with its own architecture and CLI.

**When to use:** Active-active bi-directional Db2 replication, selective table/subset replication across incompatible Db2 versions or endianness (AIX -> Linux migrations), or streaming Db2 changes to downstream analytics/Kafka.

**Safest first step:** Inspect Capture and Apply thread health (`asnqccmd ... status`, `asnqacmd ... status`) and MQ queue depth (`DISPLAY QSTATUS`) before issuing cold starts or resyncs—never run `startmode=cold` casually in production without understanding full target refresh cost!

---

## 2. Learn the Concept

### Comparing Three Distinct Replication Architectures

Unlike HADR (which replicates an *entire* database physically byte-for-byte on identical OS/version), logical replication replicates **committed SQL row changes** selectively across tables, versions, and even platforms!

```mermaid
flowchart TD
    subgraph QRep["1. Q Replication (High-Throughput / Low-Latency)"]
        Q_Log["Source Db2 Logs"] --> Q_Cap["Q Capture (asnqcap)"]
        Q_Cap -->|"MQ Messages (SendQ -> RecvQ)"| MQ["IBM MQ Queues"]
        MQ --> Q_App["Q Apply (asnqapp)"] --> Q_Tgt["Target Db2 Tables\n(IBMQREP_CAPMON / APPLYMON)"]
    end

    subgraph SQLRep["2. SQL Replication (Staging CD Tables)"]
        S_Log["Source Db2 Logs"] --> S_Cap["Capture (asncap)"]
        S_Cap -->|"SQL INSERT"| CD["CD Staging Tables (Source DB)"]
        CD -->|"ASNApply Pulls"| S_App["Apply (asnapply)"] --> S_Tgt["Target Db2 Tables\n(IBMSNAP_*)"]
    end

    subgraph CDC["3. IBM InfoSphere CDC (Separate Product Track!)"]
        C_Log["Source Db2 Logs"] --> C_Scrape["IIDR CDC Scraper Agent (dmts64)"]
        C_Scrape -->|"TCP/IP Direct Stream (No MQ/CD!)"| C_Tgt["CDC Target Engine\n(Db2 / Kafka / Snowflake / Oracle)"]
    end
```

### Critical Architectural Distinctions:
1. **Q Replication:**
   - **Transport:** Uses **IBM MQ** persistent queues (Send Queue -> Transmission Queue -> Remote Receive Queue).
   - **Strength:** Ultra-low latency (sub-second), parallel multi-browser apply threads, supports **Active-Active (Peer-to-Peer / Bidirectional)** conflict detection, and zero staging tables inside the source DB.
   - **Control Tables:** `IBMQREP_CAPPARMS`, `IBMQREP_SUBS`, `IBMQREP_CAPMON`, `IBMQREP_APPLYMON`, `IBMQREP_EXCEPTIONS`.
2. **SQL Replication:**
   - **Transport:** No MQ needed. Capture writes committed changes into **Change Data (`CD`) tables** inside the source database; `asnapply` polls `CD` tables over SQL/DRDA and applies batches to targets.
   - **Trade-off:** Higher latency (polling intervals) and extra I/O inside source DB due to `CD` table writes/pruning.
3. **IBM InfoSphere CDC (Distinct Product Track):**
   - Separate software binary (`IIDR CDC`), managed via **Access Server**, **Management Console GUI**, or `dm*` CLI (`dmstartmirror`, `dmshowevents`, `dmconfigurets`). Uses direct TCP/IP streaming between CDC agents—never shares `asnqcap` or `IBMQREP_*` tables!

---

## 3. Choose an Approach

| Replication Product | Transport | Latency | Cross-Platform / Heterogeneous? | Best Suited For |
|---|---|---|---|---|
| **Q Replication** | IBM MQ | Sub-second | Db2-to-Db2 (cross-endian/version) | Zero-downtime major upgrades, cross-endian AIX->Linux migrations, Active-Active DR |
| **SQL Replication** | Db2 `CD` Tables | Seconds–Minutes | Db2-to-Db2 / Federation | Low-cost fan-out distribution where MQ licensing isn't available |
| **IBM InfoSphere CDC** | Direct Agent TCP | Sub-second | **Any-to-Any** (Db2 <-> Oracle, Kafka, Snowflake, Cloud) | Heterogeneous enterprise data pipelines and real-time analytics streaming |
| **HADR** (Compare) | Raw Log TCP | Sub-millisecond | **No** (Same OS endianness & Db2 version) | Standard full-DB HA/DR failover (`G-02`/`G-03`) |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Setup via asnclp ]
   - Create MQ queues & channels (Q Rep) + Control tables (IBMQREP_*).
   - Define Q Subscriptions (CREATE QSUB) with initial load option (AUTOMATIC/MANUAL).
         │
         ▼
[ Phase 2: Start Capture & Apply ]
   - Start Q Capture: asnqcap capture_server=SRCDB capture_schema=ASN startmode=warmsi.
   - Start Q Apply: asnqapp apply_server=TGTDB apply_schema=ASN.
         │
         ▼
[ Phase 3: Monitor Latency, MQ Depth & Exceptions ]
   - Check status: asnqccmd / asnqacmd status.
   - Query IBMQREP_CAPMON, IBMQREP_APPLYMON, and IBMQREP_EXCEPTIONS.
         │
         ▼
[ Phase 4: Controlled Stop / Resync ]
   - Stop gracefully: asnqccmd ... stop; asnqacmd ... stop.
   - Cold start / resync ONLY when recovery horizon exceeded!
```

---

## 5. Do the Work

### Branch 1: Operate and Monitor Q Replication (`asnqccmd`, `asnqacmd`, `asnclp`)
*Target:* Source & Target Replication Hosts  
*Identity:* `db2inst1` (with `mqm` group membership)  
*Required Authority:* `DBADM`/`DATAACCESS` + MQ queue access

#### Step 1: Precheck Control Tables & MQ Queue Manager
```bash
# Verify MQ Queue Manager is running
dspmq

# Check MQ queue depth on Receive Queue (run via runmqsc)
echo "DISPLAY QSTATUS(ASN.SRC_TO_TGT.RECVQ) CURDEPTH" | runmqsc QM_TGT
```

#### Step 2: Scoped Execution — Start & Inspect Q Capture / Q Apply
```bash
# 1. Start Q Capture in warm-switch mode (safe steady-state start)
nohup asnqcap capture_server=SRCDB capture_schema=ASN startmode=warmsi > /tmp/asnqcap.log 2>&1 &

# 2. Start Q Apply
nohup asnqapp apply_server=TGTDB apply_schema=ASN > /tmp/asnqapp.log 2>&1 &

# 3. Check live operational thread status via command utilities
asnqccmd capture_server=SRCDB capture_schema=ASN status
asnqacmd apply_server=TGTDB apply_schema=ASN status
```

#### Step 3: Postcheck Verification — Query Latency & Exceptions
```bash
# On Source: Check Capture latency and memory queue
db2 "SELECT MONITOR_TIME, CURRENT_MEMORY/1048576 AS MEM_MB, TRANS_PUBLISHED, CAPTURE_LATENCY \
     FROM ASN.IBMQREP_CAPMON ORDER BY MONITOR_TIME DESC FETCH FIRST 5 ROWS ONLY"

# On Target: Check Apply end-to-end latency and any conflicted/failed rows in IBMQREP_EXCEPTIONS
db2 "SELECT MONITOR_TIME, RECVQ, END2END_LATENCY, APPLY_LATENCY, ROWS_APPLIED \
     FROM ASN.IBMQREP_APPLYMON ORDER BY MONITOR_TIME DESC FETCH FIRST 5 ROWS ONLY"
db2 "SELECT EXCEPTION_TIME, SUBNAME, SQLCODE, SQLSTATE, REASON FROM ASN.IBMQREP_EXCEPTIONS FETCH FIRST 10 ROWS ONLY"
```

#### Step 4: Rollback / Escalation Boundary (Graceful Stop Only)
```bash
asnqccmd capture_server=SRCDB capture_schema=ASN stop
asnqacmd apply_server=TGTDB apply_schema=ASN stop
```
- **Escalation Boundary:** Never issue `startmode=cold` or `CLEAR QLOCAL` to resolve queue backlogs—both discard replication state and force full target table reloads. If `asnqcap` stops due to `MQRC_Q_FULL` and source archive logs back to Capture's restart LSN risk pruning, stop log deletion and escalate immediately.

---

## 6. Worked Example

### Realistic Scenario: Triaging Rising End-to-End Latency (`END2END_LATENCY = 45,000 ms`)
Dashboards alert that Q Replication lag climbed to 45 seconds between `SRCDB` and `TGTDB`.

```bash
[db2inst1@tgt_host ~]$ db2 "SELECT SUBSTR(RECVQ,1,20) AS RECVQ, END2END_LATENCY, QAPPLY_LATENCY, CAPTURE_LATENCY, OLDEST_TRANS FROM ASN.IBMQREP_APPLYMON ORDER BY MONITOR_TIME DESC FETCH FIRST 1 ROWS ONLY"

RECVQ                END2END_LATENCY QAPPLY_LATENCY CAPTURE_LATENCY OLDEST_TRANS
-------------------- --------------- -------------- --------------- --------------------------
ASN.SRC_TO_TGT.RECVQ           45210          44100             320 2026-12-10-16.40.12.000000

# CAPTURE_LATENCY = 320 ms (Capture is fast!), QAPPLY_LATENCY = 44,100 ms (Target bottleneck!)
[db2inst1@tgt_host ~]$ echo "DISPLAY QSTATUS(ASN.SRC_TO_TGT.RECVQ) CURDEPTH" | runmqsc QM_TGT
AMQ8450I: Display queue status details.
   QUEUE(ASN.SRC_TO_TGT.RECVQ)             TYPE(QUEUE)
   CURDEPTH(18420)   <-- 18,420 messages queued waiting on Target Apply!

# Inspect Q Apply threads via asnqacmd:
[db2inst1@tgt_host ~]$ asnqacmd apply_server=TGTDB apply_schema=ASN status
# Reveals browser thread waiting on a lock held by an unindexed reporting job on Target!
```

**Interpretation:**
- Comparing `CAPTURE_LATENCY` (320 ms) vs `QAPPLY_LATENCY` (44.1 s) and `CURDEPTH = 18420` proved Q Capture and MQ were healthy; the bottleneck was inside `TGTDB` target apply (missing index on target table or lock contention).
- Adding the missing unique replication key index on the target table drained `CURDEPTH` to `0` within minutes.

---

## 7. Diagnose Problems

### Issue 1: `ASN7019E` / MQ Queue Full Stalls Q Capture
- **Symptom:** `asnqcap` stops publishing transactions with `ASN7019E` / MQRC `2053` (`MQRC_Q_FULL`), and source archive logs start piling up (`Capture` pins old log files until published!).
- **Evidence Collection:**
  ```bash
  echo "DISPLAY QSTATUS(ASN.SRC_TO_TGT.SENDQ) CURDEPTH MAXDEPTH" | runmqsc QM_SRC
  asnqccmd capture_server=SRCDB capture_schema=ASN status
  ```
- **Diagnostic Signature:** `CURDEPTH == MAXDEPTH` on `SENDQ` or `XMITQ`.
- **Root Cause:** MQ channel to target is down (`RETRYING`), or `asnqapp` is stopped on target, causing MQ queues to reach `MAXDEPTH`.
- **Safe Correction:**
  1. Fix MQ channel / restart `asnqapp` on target so messages drain.
  2. Increase MQ `MAXDEPTH` temporarily (`ALTER QLOCAL(...) MAXDEPTH(500000)`) if burst is large.
  3. **Verify** source `db2arch` still retains all archive logs back to Capture's restart LSN!
- **Recheck:** Watch `CURDEPTH` drain to `0` and confirm `asnqcap` resumes `ACTIVE`.
- **Unsafe Fix to Avoid:** Never run `CLEAR QLOCAL` on an active Q Replication queue unless you intend to drop transactions and perform a full cold-start reload!

### Issue 2: `IBMQREP_EXCEPTIONS` Accumulating `SQL0803N` / `SQL0100W` Row Conflicts
- **Symptom:** Target `asnqapp` reports replication exceptions (`ROWS_NOT_APPLIED`) in `ASN.IBMQREP_EXCEPTIONS`.
- **Evidence Collection:**
  ```bash
  db2 "SELECT SUBNAME, CONFLICT_RULE, SQLCODE, COUNT(*) FROM ASN.IBMQREP_EXCEPTIONS GROUP BY SUBNAME, CONFLICT_RULE, SQLCODE"
  ```
- **Diagnostic Signature:** `SQLCODE = -803` (duplicate key on insert) or `+100` (row not found on update/delete).
- **Root Cause:** Target database was modified directly by another application/script (breaking single-writer assumption or colliding in active-active mode without conflict resolution).
- **Safe Correction:**
  1. Inspect offending rows in `IBMQREP_EXCEPTIONS` and reconcile target table via `asntdiff` / `asntrep` (IBM table comparison & repair tools).
  2. Enforce read-only rules or proper `CONFLICT_ACTION` on target tables.
- **Recheck:** Re-run `asntdiff` and verify zero differences between source and target.
- **Unsafe Fix to Avoid:** Do not delete rows from `IBMQREP_EXCEPTIONS` without reconciling the underlying data drift.

---

## 8. Practice

### Guided Lab: Verify Q Replication Control Architecture & Command Syntax

#### Lab Objectives:
1. Distinguish Q Replication (`IBMQREP_*`), SQL Replication (`IBMSNAP_*`), and InfoSphere CDC (`dm*`) tooling.
2. Author a valid `asnclp` configuration script template for Q Replication.
3. Verify status/monitoring SQL queries against replication control schemas.

#### Step-by-Step Procedure:
```bash
# 1. Inspect available ASN replication binaries on host (if IIDR installed)
which asnqcap asnqapp asnqccmd asnqacmd asnclp asntdiff 2>/dev/null || echo "IIDR binaries not installed on lab host"

# 2. Author a reference asnclp setup script (dry-run review)
cat << 'EOF' > /tmp/qrep_sample.asnclp
ASNCLP SESSION SET TO Q REPLICATION;
SET SERVER CAPTURE TO DB LABDB;
SET CAPTURE SCHEMA SOURCE ASN;
SET SERVER TARGET TO DB TGTDB;
SET APPLY SCHEMA TARGET ASN;
CREATE QSUB USING REPLQMAP QMAP_LAB_TO_TGT (SUBNAME "SUB_ORDERS" APP.ORDERS);
EOF
cat /tmp/qrep_sample.asnclp

# 3. Cleanup temporary sample script
rm -f /tmp/qrep_sample.asnclp
```

**Expected Result:** Clear separation of Q Rep (`asnclp`/`asnqcap`), SQL Rep (`CD`/`IBMSNAP_*`), and CDC (`dm*`) tracks.

#### Safe Failure Drill:
- Review `/tmp/qrep_sample.asnclp` before removal and verify what happens if `REPLQMAP` (`QMAP_LAB_TO_TGT`) does not exist: `asnclp` rejects `CREATE QSUB` cleanly without creating partial subscription entries in `IBMQREP_SUBS`, underscoring why queue maps and MQ objects must be validated in Step 1 first.

#### Cleanup / Reset:
- Temporary file `/tmp/qrep_sample.asnclp` is removed via `rm -f /tmp/qrep_sample.asnclp`; no MQ queues, Capture/Apply daemons, or `IBMQREP_*` tables were created.

#### Explanation:
- Authoring a minimal `asnclp` script reinforces that Q Replication relies on IBM MQ queue maps (`REPLQMAP`) and `asnqcap`/`asnqapp`, keeping it cleanly separated from SQL Replication (`CD` tables) and InfoSphere CDC (`dm*` agents).

---

## 9. Check Understanding

1. **How does Q Replication differ from SQL Replication at the transport layer?**  
   *Answer:* Q Replication streams committed log transactions asynchronously through **IBM MQ queues** (no source staging tables, sub-second latency). SQL Replication inserts captured changes into **Change Data (`CD`) tables** inside the source database, which `asnapply` polls periodically over SQL/DRDA.

2. **Why is IBM InfoSphere CDC kept as a distinct product track from Q/SQL Replication?**  
   *Answer:* InfoSphere CDC (`IIDR CDC`) is a separate Java/C agent architecture (`Access Server`, `Management Console`, `dm*` CLI) streaming directly over TCP/IP to heterogeneous targets (Oracle, Kafka, Snowflake, Db2) without IBM MQ or `asncap`/`IBMQREP_*` control tables.

3. **If `QAPPLY_LATENCY` spikes to 45 seconds while `CAPTURE_LATENCY` stays at 300 ms and `CURDEPTH` on `RECVQ` climbs, where is the bottleneck?**  
   *Answer:* The bottleneck is on the **target database / Apply side** (slow target disk, missing replication key index on target table causing table scans on `UPDATE`/`DELETE`, or lock contention on the target table), not on Source Capture or MQ transport.

---

## 10. Look It Up Later

### Replication Operations Quick Reference:
- [ ] Start Q Capture: `asnqcap capture_server=<SRC> capture_schema=ASN startmode=warmsi`.
- [ ] Start Q Apply: `asnqapp apply_server=<TGT> apply_schema=ASN`.
- [ ] Check Q Capture/Apply status: `asnqccmd ... status` / `asnqacmd ... status`.
- [ ] Check MQ queue depth: `echo "DISPLAY QSTATUS(<RECVQ>) CURDEPTH" | runmqsc <QM>`.
- [ ] Check latency & exceptions: Query `ASN.IBMQREP_CAPMON`, `ASN.IBMQREP_APPLYMON`, `ASN.IBMQREP_EXCEPTIONS`.
- [ ] Compare & repair drift: `asntdiff` and `asntrep`.
- [ ] InfoSphere CDC (separate track): `dmstartmirror`, `dmshowevents`, Management Console.

### Related Lessons:
- [G-01: HA vs DR vs Backup Failure Domains](G-01-ha-dr-backup-failure-domains-sla.md)
- [G-04: HADR Delay, Transport vs Replay Diagnosis](G-04-hadr-delay-transport-replay-diagnosis.md)
- [I-04: Cross-Platform Migration and Logical Data Movement](../09-change-upgrades-migration-architecture/I-04-cross-platform-migration-endianness-reconciliation.md)

### Authoritative References:
- [IBM Documentation: Q Replication](https://www.ibm.com/docs/en/db2/12.1?topic=replication-q)
- [IBM Documentation: InfoSphere Data Replication Change Data Capture (CDC)](https://www.ibm.com/docs/en/idr)
