# A-05: Networking, DNS, Ports, Firewalls, Time, and Client/Server Evidence

```
Lesson ID: A-05
Domain: 01-host-linux-readiness
Baseline: IBM Db2 LUW 12.1 on Linux x86-64 (RHEL 9 / SLES 15)
Platform/Topology Notes:
  - Linux x86-64: firewalld / iptables, chrony for NTP, ss / ip / tcpdump for network evidence; /etc/services resolution.
  - AIX: no network tuning options; /etc/services; chrony / xntpd; netstat / entstat.
  - Windows: Windows Defender Firewall via netsh or PowerShell; w32time service.
  - DPF / pureScale: pureScale requires dedicated low-latency RDMA over Converged Ethernet (RoCE) or InfiniBand interconnect; DPF requires high-speed private switch fabric with MTU 9000 (Jumbo Frames).
Required Authority: OS root (firewall rules, chrony configuration, packet capture); db2inst1 for DBM CFG SVCENAME checks.
Verification Status: Reference-checked against official IBM Db2 12.1 documentation; not yet executed in live lab.
```

---

## 1. Quick Answer

**Purpose:** Configure, audit, and troubleshoot host-level TCP/IP networking, service port bindings, firewall access rules, DNS name resolution, and Chrony time synchronization required for reliable Db2 client connectivity and HADR log streaming without encountering `SQL30081N` communication failures.

**When to use:** Resolving client connection timeouts (`SQL30081N`), diagnosing intermittent HADR disconnections, configuring TLS listener ports, or remediating clock drift across clustered database nodes.

**Safest first step:** Run non-destructive network socket and time verification commands (`ss -tulpn | grep -E "50000|50443"`, `getent hosts db2host`, and `chronyc tracking`) to verify socket state, DNS resolution, and NTP synchronization offset.

---

## 2. Learn the Concept

### Db2 Client/Server Network Path & Dependencies

Db2 client connectivity traverses multiple layers from the remote client driver to the internal database listener EDU:

```mermaid
sequenceDiagram
    autonumber
    participant Client as Application / Driver
    participant DNS as DNS / Hosts Resolution
    participant FW as Linux Firewall (firewalld)
    participant Kernel as Linux TCP Stack (Port 50000)
    participant Db2 as Db2 Engine (db2tcpcm EDU)

    Client->>DNS: Resolve db2host.example.com
    DNS-->>Client: Returns 192.0.2.10
    Client->>FW: TCP SYN to 192.0.2.10:50000
    Note over FW: Firewall Rule Check
    FW->>Kernel: Pass packet to OS socket
    Kernel->>Db2: Handshake to db2tcpcm listener
    Db2-->>Client: TCP SYN-ACK (Session Established)
```

### Critical Architectural Nuances:
1. **`SVCENAME` Parameter Resolution:** In the Db2 Database Manager Configuration (`DBM CFG`), `SVCENAME` defines the listening port. It can be set directly to a numeric port (e.g., `50000`) or a service name (e.g., `db2c_db2inst1`). If set to a name, Db2 must be able to resolve that name inside `/etc/services`. If the entry is missing from `/etc/services`, `db2start` fails to initialize TCP/IP communication (`SQL5043N`).
2. **Clock Synchronization (NTP / Chrony):** Db2 HADR and pureScale depend on consistent timestamps. If host clocks drift by more than 50 milliseconds, transaction commit sequencing, recovery history records, and HADR log replay coordination become misaligned.
3. **Firewall Drop vs. Reject:** A firewall that **drops** packets causes the client application to freeze for the full TCP connection timeout duration (typically 60–120 seconds) before throwing `SQL30081N (rc=110 Connection timed out)`. A firewall that **rejects** packets returns an immediate TCP RST, producing `SQL30081N (rc=111 Connection refused)`.

---

## 3. Choose an Approach

| Component | Standard / Recommended Practice | Fallback / Antipattern | Operational Consequence of Antipattern |
|---|---|---|---|
| **Port Definition** | **Numeric Port** (e.g., `50000`) in `SVCENAME` | Named string in `/etc/services` | Stale or missing `/etc/services` prevents Db2 listener from starting |
| **Time Sync Daemon** | **Chrony** (`chronyd`) | Legacy `ntpd` | Slower convergence; clock jumps destabilize transaction logging |
| **Firewall Management** | Zone-based rules targeting specific CIDRs | Completely disabling firewall (`systemctl stop firewalld`) | Violates enterprise security compliance and SOC2 auditing standards |
| **Interconnect (pureScale)** | Dedicated private RoCE/uDAPL network | Shared corporate LAN | Packet collisions and latency spikes trigger node fencing in pureScale |

---

## 4. Understand the Lifecycle

```
[ Phase 1: DNS & Name Resolution Validation ]
   - Validate forward and reverse DNS lookups: getent hosts <hostname>.
   - Ensure local loopback (127.0.0.1 localhost) is intact.
         │
         ▼
[ Phase 2: Port & Service Registration ]
   - Assign numeric port (e.g. 50000) or register in /etc/services.
   - Configure DBM CFG: db2 update dbm cfg using SVCENAME 50000.
         │
         ▼
[ Phase 3: Firewall Access Provisioning ]
   - Open specific TCP port in firewalld for application subnet.
   - Reload firewall rules: firewall-cmd --reload.
         │
         ▼
[ Phase 4: Time Synchronization & Socket Verification ]
   - Verify chronyc tracking reports clock offset < 10 ms.
   - Start Db2 and confirm ss -tulpn shows LISTEN on port 50000.
```

---

## 5. Do the Work

### Branch 1: Port Configuration, Firewall Opening, and Network Evidence Capture
*Target:* Linux Shell & Db2 CLP  
*Identity:* `root` (for firewall/network tools) / `db2inst1` (for Db2 DBM CFG)  
*Required Authority:* OS root + Db2 `SYSADM`

#### Step 1: Precheck Network Port and Name Resolution
```bash
# Verify hostname resolves consistently to local IP
getent hosts $(hostname -f)

# Check if port 50000 is already bound by another process
ss -tulpn | grep 50000
```

#### Step 2: Scoped Execution — Configure Db2 Listener & Open Firewall
```bash
# 1. As db2inst1: Configure DBM configuration for TCP/IP
su - db2inst1 -c "db2set DB2COMM=TCPIP"
su - db2inst1 -c "db2 update dbm cfg using SVCENAME 50000"

# 2. As root: Open port 50000 in firewalld for internal app subnet
firewall-cmd --permanent --zone=internal --add-port=50000/tcp
firewall-cmd --reload

# 3. As root: Verify Chrony time synchronization status
chronyc tracking
```

#### Step 3: Expected Result
- `db2 update dbm cfg` returns `DB20000I The UPDATE DATABASE MANAGER CONFIGURATION command completed successfully.`
- `firewall-cmd --reload` returns `success`.
- `chronyc tracking` shows `System time` offset `< 0.010` seconds.

#### Step 4: Postcheck Verification — Socket Listening
```bash
# After starting Db2 (su - db2inst1 -c "db2start"), verify active listener
ss -tulpn | grep 50000
```
*Expected Output:*
```
tcp   LISTEN 0      128          0.0.0.0:50000      0.0.0.0:*    users:(("db2sysc",pid=14829,fd=31))
```

#### Step 5: Rollback / Escalation Boundary
If the port was opened on the wrong zone or firewall rule must be reverted:
```bash
firewall-cmd --permanent --zone=internal --remove-port=50000/tcp
firewall-cmd --reload
```
If `db2start` still fails to bind TCP/IP (`SQL5043N`), verify `SVCENAME` is unoccupied in `ss -tulpn` and escalate to network/security teams if upstream corporate firewalls or SELinux policies block socket binding.

---

## 6. Worked Example

### Realistic Scenario: Resolving Client `SQL30081N` Connection Timeout
An application on `192.0.2.55` fails to connect to Db2 on `192.0.2.10:50000` with `SQL30081N`.

```bash
# 1. On database server: Check if db2sysc is listening
[root@db2node01 ~]# ss -tan | grep 50000
LISTEN 0      128          0.0.0.0:50000      0.0.0.0:*

# 2. Check active firewall rules for port 50000
[root@db2node01 ~]# firewall-cmd --list-ports
# (Output is blank - port is blocked by firewall!)

# 3. Inspect dropped packets in real time using tcpdump
[root@db2node01 ~]# tcpdump -nn -i eth0 port 50000 and src host 192.0.2.55
tcpdump: verbose output suppressed, use -v or -vv for full protocol decode
14:22:01.102914 IP 192.0.2.55.48912 > 192.0.2.10.50000: Flags [S], seq 389210291, win 64240, length 0
14:22:02.104821 IP 192.0.2.55.48912 > 192.0.2.10.50000: Flags [S], seq 389210291, win 64240, length 0

# 4. Remediation: Allow inbound traffic from application subnet
[root@db2node01 ~]# firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.0.2.0/24" port port="50000" protocol="tcp" accept'
success
[root@db2node01 ~]# firewall-cmd --reload
success

# 5. Retest from client
[user@app01 ~]$ nc -zv 192.0.2.10 50000
Ncat: Connected to 192.0.2.10:50000.
```

**Interpretation:**
- `tcpdump` captured repeated incoming TCP SYN packets (`Flags [S]`) from the client with zero SYN-ACK responses from the host.
- The Linux kernel firewall was silently dropping incoming requests.
- Adding the rich rule allowed the TCP 3-way handshake to complete immediately.

---

## 7. Diagnose Problems

### Issue 1: `SQL30081N` (TCP/IP Communication Error) with `rc=111 (Connection Refused)`
- **Symptom:** Client applications fail immediately upon connection attempt with:
  `SQL30081N A communication error has been detected. Communication protocol being used: "TCP/IP". Communication API being used: "SOCKETS". Location: "...". Protocol specific error code(s): "111", "*", "*". SQLSTATE=08001`
- **Evidence Collection:**
  ```bash
  # Check if port is listening
  ss -tulpn | grep 50000
  # Check Db2 communication variables
  su - db2inst1 -c "db2set -all" | grep DB2COMM
  # Check DBM CFG
  su - db2inst1 -c "db2 get dbm cfg" | grep SVCENAME
  ```
- **Diagnostic Signature:** `ss -tulpn` shows no process listening on port 50000, and `db2set` is missing `DB2COMM=TCPIP`.
- **Root Cause:** Db2 was started without the TCP/IP communication protocol manager enabled, or the instance was not restarted after updating `SVCENAME`.
- **Safe Correction:**
  1. Configure `db2set DB2COMM=TCPIP`.
  2. Verify `SVCENAME` is set to `50000`.
  3. Restart instance:
     ```bash
     db2stop force
     db2start
     ```
- **Recheck:** Re-run `ss -tulpn | grep 50000` and confirm `LISTEN` state.
- **Unsafe Fix to Avoid:** Do not change client configuration connection ports without verifying server listener status first.

### Issue 2: Clock Drift Causing HADR Replay Delays and Inconsistent Recovery History
- **Symptom:** HADR standby reports irregular log replay delays, or `db2diag.log` logs timestamp regression warnings.
- **Evidence Collection:**
  ```bash
  chronyc tracking
  chronyc sources -v
  ```
- **Diagnostic Signature:** `System time` reports offset `> 0.050000 seconds` (50 ms) and `Leap status: Not synchronised`.
- **Root Cause:** The Chrony daemon is stopped or cannot reach upstream NTP servers due to an outbound UDP port 123 firewall restriction.
- **Safe Correction:**
  1. Verify outbound UDP port 123 access to NTP servers.
  2. Ensure Chrony is active:
     ```bash
     systemctl enable --now chronyd
     chronyc makestep
     ```
- **Recheck:** Run `chronyc tracking` and confirm `System time` offset is `< 0.005 seconds`.
- **Unsafe Fix to Avoid:** Never run `date -s "..."` to abruptly jump host time backwards by several seconds while Db2 is active. Stepping time backwards corrupts internal transaction log sequencing (`LSN` / log timestamp validation).

---

## 8. Practice

### Guided Lab: Verify Ports, Firewall, and Clock Synchronization

#### Lab Objectives:
1. Verify Db2 TCP/IP listener configuration.
2. Audit firewall rules and test socket reachability.
3. Validate time synchronization with Chrony.

#### Step-by-Step Procedure:
```bash
# 1. Audit active listening sockets
ss -tulpn | grep -E "db2|50000"

# 2. Check DNS resolution for local host
getent hosts $(hostname)

# 3. Check firewall rules for Db2 port
sudo firewall-cmd --list-ports

# 4. Safe Failure Drill: Probe an unbound port (simulates SQL30081N rc=111), then bind test listener
nc -zv 127.0.0.1 50099 || echo "Expected Connection Refused on unbound port"
nc -l -p 50099 >/dev/null 2>&1 &
NC_PID=$!
sleep 1
nc -zv 127.0.0.1 50099

# 5. Validate Chrony time tracking
chronyc tracking

# 6. Cleanup / Reset: Stop temporary netcat listener and unset temp shell var
kill ${NC_PID} 2>/dev/null || true
wait ${NC_PID} 2>/dev/null || true
unset NC_PID
```

**Expected Result:** Probing port `50099` before binding fails immediately (`Connection refused`), probing after starting `nc` succeeds, `chronyc tracking` reports synchronized time, and port `50099` is closed after cleanup.

**Explanation:** Distinguishing an unbound/rejected port (`rc=111 Connection refused`) from a silently dropped packet (`rc=110 Connection timed out`) immediately tells you whether to inspect `db2tcpcm` (`DB2COMM`/`SVCENAME`) or firewall drop rules.

---

## 9. Check Understanding

1. **What is the critical diagnostic difference between `SQL30081N` return code `110` (Connection timed out) and `111` (Connection refused)?**  
   *Answer:* Return code `110` indicates that TCP packets were silently discarded along the network path (typically dropped by a firewall or network routing failure), causing the client to wait until the OS TCP retransmission timeout expires. Return code `111` indicates that the packet reached the target host, but the operating system kernel explicitly rejected the connection with a TCP RST packet because no application was listening on that port or the local firewall sent a TCP reject.

2. **Why is using a numeric port (e.g. `50000`) in `DBM CFG SVCENAME` preferred over using a named service string (e.g. `db2c_db2inst1`)?**  
   *Answer:* A named service string requires the operating system to perform a lookup in `/etc/services`. If `/etc/services` is overwritten during OS patching, missing, or has incorrect file permissions, the Db2 TCP listener fails to start (`SQL5043N`). A numeric port provides direct, deterministic port binding without external file dependencies.

3. **Why does sudden clock drift across hosts destabilize an active Db2 HADR cluster?**  
   *Answer:* Db2 transaction logs contain commit timestamps used for replication lag calculations, point-in-time recovery targets, and takeover synchronization windows. If the standby host clock drifts significantly relative to the primary, calculations for log replay delay become erratic, and point-in-time recovery rollforward operations can behave unpredictably.

---

## 10. Look It Up Later

### Network & Connectivity Diagnostic Checklist:
- [ ] Confirm `DB2COMM=TCPIP` is set in `db2set -all`.
- [ ] Verify `SVCENAME` is set to numeric port `50000`.
- [ ] Confirm port is open in `firewalld`: `firewall-cmd --list-ports`.
- [ ] Confirm listener is active: `ss -tulpn | grep 50000`.
- [ ] Verify DNS: `getent hosts <hostname>` returns expected IP.
- [ ] Verify time synchronization: `chronyc tracking` reports offset `< 10ms`.

### Related Lessons:
- [A-01: Host Virtualization and Failure Domains](A-01-host-virtualization-failure-domains.md)
- [B-01: Instances, Databases, Members, and Request Path](../02-db2-foundations-architecture/B-01-instances-databases-members-request-path.md)
- [D-03: Client Catalogs, Aliases, and Reroute (ACR)](../04-security-connectivity/D-03-client-catalogs-drivers-acr-wlb.md)
- [D-06: Layer-by-Layer Security and Connectivity Diagnosis](../04-security-connectivity/D-06-layered-security-connectivity-diagnosis.md)

### Authoritative References:
- [IBM Documentation: db2set — Db2 profile registry command](https://www.ibm.com/docs/en/db2/12.1?topic=commands-db2set-db2-profile-registry)
- [IBM Documentation: Configuration parameters summary](https://www.ibm.com/docs/en/db2/12.1?topic=parameters-configuration-summary)
- [Chrony Documentation](https://chrony.tuxfamily.org/documentation.html)
- [Chrony Configuration Reference (chrony.conf)](https://chrony.tuxfamily.org/doc/latest/chrony.conf.html)
