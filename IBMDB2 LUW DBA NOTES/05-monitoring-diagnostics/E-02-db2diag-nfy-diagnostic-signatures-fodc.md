# E-02: db2diag.log, Notification Logs, Diagnostic Signatures, and FODC

```
Lesson ID: E-02
Domain: 05-monitoring-diagnostics
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (single-member lab database LABDB)
Platform/Topology Notes:
  - Linux x86-64: DIAGPATH & ALT_DIAGPATH; DIAGSIZE rotating logs; db2diag CLI parser; db2fodc (-hang, -perf, -memory, -db).
  - AIX / Windows: Identical db2diag and db2fodc CLI options; Windows logs to %PROGRAMDATA%\IBM\DB2\... by default.
  - DPF / pureScale: Shared or per-host DIAGPATH; db2diag -member all or -node filters specific partitions/members; db2fodc -allmembers.
Required Authority: db2inst1 (`SYSADM` / `SYSMON`) to run `db2diag` and `db2fodc`; `SYSADM` to alter `DIAGLEVEL`/`DIAGSIZE`.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Filter and interpret Db2's diagnostic log (`db2diag.log`) and administration notification log (`<instance>.nfy`) using the `db2diag` CLI tool, configure rotating log limits (`DIAGSIZE`) so logs never fill disks, and capture First Occurrence Data Collection (`db2fodc`) bundles during hangs or performance spikes.

**When to use:** Investigating any Db2 error (`SQLCODE`), engine crash, trap file, hang, or slow period, or packaging diagnostics for IBM Support.

**Safest first step:** Never `grep` a multi-gigabyte `db2diag.log` blindly—use `db2diag -H 2h -level "Severe,Error"` to extract complete multi-line diagnostic stanzas cleanly.

---

## 2. Learn the Concept

### Diagnostic Log Architecture & FODC Pipeline

Db2 writes structured diagnostic events to two primary files inside `DIAGPATH` (default `~/sqllib/db2dump/`): `db2diag.log` (detailed engine telemetry for DBAs/Support) and `<instance>.nfy` (concise human-readable alerts for operators).

```mermaid
flowchart TD
    Engine["Db2 Engine Event / Trap / Error\n(Filtered by DBM CFG DIAGLEVEL 0-4)"]
    Diag["db2diag.log\n(Multi-line stanzas: PID, TID, EDU, ZRC/SQLCODE)"]
    Nfy["db2inst1.nfy\n(Concise Operator Alerts)"]
    FODC["FODC_Hang / FODC_Perf / FODC_Trap\n(db2fodc Automated or Manual Package)"]
    DiagTool["db2diag CLI Filter\n(-H, -level, -time, -g)"]

    Engine --> Diag
    Engine --> Nfy
    Engine -->|"Critical Trap / Hang"| FODC
    Diag --> DiagTool
```

### Key Diagnostic Concepts:
1. **`DIAGLEVEL` (0–4):** Controls verbosity. `0` = No data, `1` = Severe only, `2` = Errors, `3` = Errors + Warnings (**Production Default**), `4` = Informational (noisy; use only temporarily during active debugging!).
2. **`DIAGSIZE` (Rotating Logs):** By default (`DIAGSIZE = 0`), `db2diag.log` grows infinitely until it fills the filesystem! Setting `DIAGSIZE 1024` (MB) creates rotating `db2diag.0.log`..`db2diag.9.log` files capped at 1 GB total (same for `.nfy`).
3. **`db2diag` Tool:** Unlike `grep`, `db2diag` understands multi-line record boundaries (timestamp, PID, TID, `EDUID`, `FUNCTION`, `MESSAGE`, `DATA`). You can filter by time (`-H 2h`), severity (`-level "Severe,Error"`), or field expression (`-g "sqlcode:=-964"`).
4. **`db2fodc` (First Occurrence Data Collection):** On severe traps or hangs, Db2 may auto-create an `FODC_*` directory. You can also invoke `db2fodc -hang -db LABDB` or `db2fodc -perf -db LABDB` manually to capture coordinated OS, `db2pd`, callstacks, and trace snapshots in one tarball.

---

## 3. Choose an Approach

| Diagnostic Need | Recommended Tool / Setting | Antipattern | Why Choose Recommended |
|---|---|---|---|
| **Search `db2diag.log`** | `db2diag -H 4h -level "Severe,Error"` | `grep -i error db2diag.log` | `grep` drops multi-line stack/SQLCODE context; `db2diag` returns complete stanzas |
| **Prevent log disk full** | `UPDATE DBM CFG USING DIAGSIZE 1024` | Cron `rm db2diag.log` | `DIAGSIZE` rotates cleanly inside Db2 without breaking open file handles |
| **Debug hang / slowness** | `db2fodc -hang` / `db2fodc -perf` | Manual ad-hoc scripts | Captures synchronized callstacks, `db2pd`, and OS stats in IBM-standard bundle |
| **Verbosity level** | `DIAGLEVEL = 3` (steady state) | Leaving `DIAGLEVEL = 4` permanently | Level 4 floods logs and rotates out crucial history in minutes |

---

## 4. Understand the Lifecycle

```
[ Phase 1: Proactive Configuration ]
   - Set DIAGPATH to dedicated mount (not /home/db2inst1 root if possible).
   - Set DIAGSIZE 1024 (rotating 1 GB cap) and DIAGLEVEL 3.
         │
         ▼
[ Phase 2: Incident Filtering ]
   - Filter db2diag by window & severity: db2diag -H 2h -level "Severe,Error".
   - Check <instance>.nfy for high-level alerts (log full, backup fail, HADR).
         │
         ▼
[ Phase 3: Deep FODC Capture (If Hang or Perf Spike) ]
   - Run db2fodc -perf -db LABDB -basic (or -hang).
   - Verify generated FODC_* directory in DIAGPATH.
         │
         ▼
[ Phase 4: Remediation & Cleanup ]
   - Revert DIAGLEVEL to 3 if temporarily raised to 4.
   - Archive/purge old FODC_* directories once RCA completes.
```

---

## 5. Do the Work

### Branch 1: Configure Rotating Diagnostic Logs and Filter Signatures
*Target:* Linux Shell & Db2 CLP  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM` (to alter `DIAGSIZE` / `DIAGLEVEL`); `SYSMON` (to read `db2diag`)

#### Step 1: Precheck Current Diagnostic Configuration
```bash
# Inspect DIAGPATH, DIAGLEVEL, and DIAGSIZE
db2 "GET DBM CFG SHOW DETAIL" | grep -iE "DIAGPATH|DIAGLEVEL|DIAGSIZE"
ls -lh ~/sqllib/db2dump/db2diag*.log ~/sqllib/db2dump/*.nfy
```

#### Step 2: Scoped Execution — Set Rotating `DIAGSIZE` & Filter `db2diag.log`
```bash
# 1. Enable 1024 MB (1 GB) rotating diagnostic logs (requires instance restart if changing from 0)
db2 "UPDATE DBM CFG USING DIAGSIZE 1024"

# 2. Filter last 4 hours for Severe and Error messages
db2diag -H 4h -level "Severe,Error"

# 3. Filter for a specific SQLCODE (e.g. -964 log full) or EDUID
db2diag -H 24h -g "sqlcode:=-964"
```

#### Step 3: Postcheck Verification
```bash
# Check rotating file numbering (when DIAGSIZE > 0, db2diag.0.log..db2diag.9.log are used)
db2 "GET DBM CFG SHOW DETAIL" | grep -i DIAGSIZE
```

#### Step 4: Rollback / Escalation Boundary
If `DIAGLEVEL` was temporarily raised to `4` for debugging, revert immediately once the error reproduces:
```bash
db2 "UPDATE DBM CFG USING DIAGLEVEL 3 IMMEDIATE"
```
*(Changing `DIAGSIZE` back to another size requires a scheduled `db2stop`/`db2start` if switching between rotating and single-file modes; escalate to IBM Support with `db2support` / `db2fodc` if traps or hangs persist.)*

---

### Branch 2: Trigger Manual `db2fodc` Collection for Performance Degradation
*Target:* Linux Shell  
*Identity:* `db2inst1`  
*Required Authority:* `SYSADM`

#### Step 1: Precheck Free Space in `DIAGPATH` (FODC bundles can be hundreds of MB)
```bash
df -h ~/sqllib/db2dump/
```

#### Step 2: Execute Non-Disruptive `db2fodc -perf`
```bash
# Collect 1-iteration performance diagnostic bundle in basic mode
db2fodc -perf -db LABDB -basic -fodcpath /tmp/fodc_out
```

#### Step 3: Postcheck & Support Collection Boundary (`db2support` & `db2dart` / `INSPECT`)
When opening an IBM Support Case (PMR) or checking physical page integrity (`SQL1034C` / suspected bad page):
```bash
# 1. Standard IBM Support diagnostic collector (bundles db2diag, CFGs, OS info, optimizer schema)
db2support /tmp/sup_out -d LABDB -c -s

# 2. Online physical page & index structure check (INSPECT - writes binary results to DIAGPATH, format via db2inspf)
db2 "INSPECT CHECK DATABASE RESULTS KEEP insp_labdb.out"
db2inspf ~/sqllib/db2dump/insp_labdb.out /tmp/insp_labdb_readable.txt

# 3. Offline physical integrity check (db2dart - MUST deactivate DB first for full /DB check!)
# db2dart LABDB /DB /RPT /tmp /RPTF dart_labdb.rpt
```
```bash
ls -lh /tmp/fodc_out/
# Archive or clean up temporary FODC data after analysis:
# rm -rf /tmp/fodc_out/FODC_Perf_*
```

---

## 6. Worked Example

### Realistic Scenario: Parsing a Multi-Line `db2diag.log` Failure Stanza
An application reported an error around `15:10`. Instead of `grep`, we run `db2diag` with time and severity filters.

```bash
[db2inst1@db2node01 ~]$ db2diag -time 2026-12-10-15.05.00:2026-12-10-15.15.00 -level "Severe,Error"

2026-12-10-15.10.12.441820+000 E4829102E512          LEVEL: Error
PID     : 14829                TID : 140128394812160 PROC : db2sysc 0
INSTANCE: db2inst1             NODE : 000            DB   : LABDB
APPHDL  : 0-942                APPID: 192.0.2.55.51204.261210150912
AUTHID  : APPUSER              HOSTNAME: db2node01.example.com
EDUID   : 64                   EDUNAME: db2agent (LABDB) 0
FUNCTION: DB2 UDB, data protection services, sqlpgarl, probe:2160
MESSAGE : ZRC=0x86100026=-2045771738=SQLP_DISK_FULL
          "Log archive destination disk full"
DATA #1 : String, 24 bytes
/db2arch/db2inst1/LABDB/
```

**Interpretation:**
- `db2diag` extracted the exact complete stanza in the 10-minute window.
- `APPHDL: 0-942` and `EDUID: 64` identify the exact session.
- `ZRC=0x86100026 (SQLP_DISK_FULL)` and `DATA #1` pinpoint `/db2arch/db2inst1/LABDB/` as full, explaining why log archiving failed.

---

## 7. Diagnose Problems

### Issue 1: Unbounded `db2diag.log` Fills `/home` or `sqllib` Filesystem
- **Symptom:** OS alerts that `/home` or `/db2dump` is 100% full; `ls -lh` shows a 45 GB `db2diag.log` file.
- **Evidence Collection:**
  ```bash
  df -h ~/sqllib/db2dump/
  db2 "GET DBM CFG" | grep -iE "DIAGPATH|DIAGSIZE|DIAGLEVEL"
  ```
- **Diagnostic Signature:** `DIAGSIZE = 0` (unlimited) and/or `DIAGLEVEL = 4` left on after old debugging.
- **Root Cause:** Without `DIAGSIZE > 0`, Db2 appends to `db2diag.log` forever. Worse, running `rm db2diag.log` while `db2sysc` is running leaves the deleted inode open, so disk space is **not** freed!
- **Safe Correction:**
  1. Safely archive and truncate without deleting open inode: use `db2diag -A` (archives current log with timestamp and starts a fresh empty `db2diag.log` safely!).
     ```bash
     db2diag -A
     # Compress or move the archived db2diag.log_2026-... file off the filesystem
     ```
  2. Set `DIAGLEVEL 3` immediately: `db2 "UPDATE DBM CFG USING DIAGLEVEL 3 IMMEDIATE"`.
  3. Schedule `DIAGSIZE 1024` (requires instance restart to switch from single file to rotating `0..9` files).
- **Recheck:** Run `df -h ~/sqllib/db2dump/` and confirm space freed.
- **Unsafe Fix to Avoid:** Never run `rm ~/sqllib/db2dump/db2diag.log` while the instance is online—Linux holds the deleted file descriptor open and disk stays 100% full until `db2stop`.

### Issue 2: `db2fodc` Fails or Fills Filesystem During Hang Capture
- **Symptom:** Running `db2fodc -hang` fails with write errors or threatens root filesystem capacity.
- **Evidence Collection:**
  ```bash
  df -h ~/sqllib/db2dump/
  ```
- **Diagnostic Signature:** Insufficient free space (`< 2 GB`) in default `DIAGPATH`.
- **Root Cause:** Large instances dump multiple `db2pd` and OS outputs into `FODC_*` folders under `DIAGPATH`.
- **Safe Correction:** Redirect FODC output to a dedicated filesystem with ample space using `-fodcpath`:
  ```bash
  db2fodc -hang -db LABDB -fodcpath /db2tmp/fodc
  ```
- **Recheck:** Verify `/db2tmp/fodc/FODC_Hang_*` completes cleanly without filling `DIAGPATH`.
- **Unsafe Fix to Avoid:** Do not run `db2fodc -hang -alldbs` with heavy trace options if `/db2dump` has less than 1 GB free.

---

## 8. Practice

### Guided Lab: Filter `db2diag.log`, Archive Safely with `db2diag -A`, and Inspect `.nfy`

#### Lab Objectives:
1. Inspect `DIAGPATH`, `DIAGLEVEL`, and `DIAGSIZE` settings.
2. Query `db2diag.log` using time, severity, and field filters.
3. Practice safe log archiving via `db2diag -A`.

#### Step-by-Step Procedure:
```bash
# 1. Inspect diagnostic settings
db2 "GET DBM CFG SHOW DETAIL" | grep -iE "DIAGPATH|DIAGLEVEL|DIAGSIZE"

# 2. View last 10 entries in notification log (.nfy)
tail -n 20 ~/sqllib/db2dump/${DB2INSTANCE}.nfy

# 3. Filter db2diag for Errors/Warnings in last 24 hours
db2diag -H 24h -level "Severe,Error,Warning" | head -n 40

# 4. Safe Failure Drill: Filter for a non-existent SQLCODE and compare grep vs db2diag stanza integrity
db2diag -H 24h -g "sqlcode:=-99999"
grep -i "Error" ~/sqllib/db2dump/db2diag.log | head -n 5
# Notice db2diag returns zero false matches cleanly, whereas single-line grep strips timestamps, EDUID, and ZRC context!

# 5. Safe Log Rotation Demo (Archives db2diag.log cleanly without losing inode)
db2diag -A
ls -lh ~/sqllib/db2dump/db2diag*

# 6. Cleanup / Reset (Read-only queries; optionally remove the empty test archive if DIAGPATH space is tight)
# Inspect archived filename first, then remove only if unneeded in lab:
ls -lh ~/sqllib/db2dump/db2diag.log_*
```

**Expected Result:** `db2diag -A` renames the active log with a timestamp and starts a fresh `db2diag.log` cleanly while preserving open file handles.

**Explanation:** Unlike `rm` (which leaves `db2sysc` writing to an unlinked inode) or `grep` (which fragments multi-line stanzas), `db2diag` parses complete structured records and `-A` rotates the active log safely without downtime.

---

## 9. Check Understanding

1. **Why is running `rm db2diag.log` on a live Db2 instance ineffective for freeing disk space, and what command should you use instead?**  
   *Answer:* Because `db2sysc` holds an open file descriptor to `db2diag.log`, `rm` only unlinks the directory entry—the kernel keeps the file blocks allocated until `db2stop`. Instead, use **`db2diag -A`** (which safely renames the file and signals Db2 to open a new `db2diag.log`) and configure `DIAGSIZE > 0` for automatic rotation.

2. **What is the difference between `db2diag.log` and `<instance>.nfy`?**  
   *Answer:* `db2diag.log` contains granular, developer/DBA-level diagnostic stanzas (ZRC codes, EDU IDs, internal function names, hex data dumps). `<instance>.nfy` is the administration notification log containing concise operational alerts (backup success/failure, tablespace full, HADR state changes) meant for quick operator review.

3. **When should you use `db2diag -H` instead of `grep`?**  
   *Answer:* Always. Db2 diagnostic records span 6 to 20 lines each; `grep` only matches single lines, losing the timestamp, database name, `EDUID`, and `DATA` context. `db2diag` parses complete multi-line stanzas by time range, severity, database, or `SQLCODE`.

---

## 10. Look It Up Later

### Diagnostic Logs & FODC Quick Reference:
- [ ] Check settings: `db2 "GET DBM CFG SHOW DETAIL" | grep -i DIAG`.
- [ ] Enable 1 GB rotation: `db2 "UPDATE DBM CFG USING DIAGSIZE 1024"` (restart to activate).
- [ ] Filter last 2h errors: `db2diag -H 2h -level "Severe,Error"`.
- [ ] Filter by SQLCODE: `db2diag -H 24h -g "sqlcode:=-964"`.
- [ ] Safely archive active log: `db2diag -A`.
- [ ] Collect FODC bundle: `db2fodc -perf -db <DB> -fodcpath /tmp/fodc` (or `-hang`).

### Related Lessons:
- [E-01: Incident Scope, Timeline, Baseline, and Evidence Quality](E-01-incident-scope-timeline-baseline-evidence.md)
- [E-03: db2pd, Monitor Table Functions, and Snapshots](E-03-db2pd-mon-get-snapshots.md)
- [K-01: Incident Practicum: Log Full, Locks, Storage, and Connectivity](../11-senior-dba-capstone/K-01-incident-practicum-log-locks-storage-net.md)

### Authoritative References:
- [IBM Documentation: db2diag — db2diag logs analysis tool](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2diag-logs-analysis-tool)
- [IBM Documentation: db2fodc — First occurrence data capture](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2fodc-first-occurrence-data-capture)
