# Domain A: Host, Linux, and Operational Readiness

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (RHEL 9 / SLES 15 baseline).  
> **Target Audience:** Systems engineers, operational DBAs, and SREs provisioning and validating the OS platform before Db2 deployment.

---

## Overview

A robust Db2 LUW database deployment relies unconditionally on the underlying host, kernel, memory management, storage subsystem, and network layer. Operating system misconfigurations—such as Transparent HugePages causing latch contention, improper `ulimit` values under `systemd`, misaligned I/O schedulers, or hypervisor CPU overcommit—frequently manifest as phantom database deadlocks, slow queries, and unexplained instance crashes.

Domain A provides the technical baseline and hands-on runbooks to validate, tune, and monitor the host platform before, during, and after Db2 installation.

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [A-01](A-01-host-virtualization-failure-domains.md) | Host, server, virtualization, capacity, and failure domains | Bare-metal vs VM, NUMA nodes, CPU steal (`%st`), failure domain mapping, Linux vs AIX/Windows | Reference-checked |
| [A-02](A-02-linux-identity-permissions-limits.md) | Linux identity, filesystems, permissions, limits, and services | `db2inst1`/`db2fenc1`, `limits.d` vs `systemd`, XFS vs ext4, `db2fmcd` fault monitor | Reference-checked |
| [A-03](A-03-cpu-memory-paging-edu-diagnosis.md) | CPU, memory, process, paging, and Db2 EDU diagnosis | `vmstat`, `mpstat`, THP vs HugePages, `db2sysc` EDUs, OOM-killer prevention | Reference-checked |
| [A-04](A-04-storage-filesystems-multipath-io.md) | Storage, filesystems, multipath, capacity, and I/O diagnosis | Direct I/O (`NO FILE SYSTEM CACHING`), `dm-multipath`, `iostat -xz`, LVM striping | Reference-checked |
| [A-05](A-05-networking-dns-ports-firewalls-time.md) | Networking, DNS, ports, firewalls, time, and client/server evidence | TCP/IP ports, `ss`, `firewalld`, `chronyc` time drift, `SQL30081N` network triage | Reference-checked |

---

## Suggested Progression

1. Start with **A-01** to assess physical vs virtual hardware architecture and NUMA topology.
2. Proceed to **A-02** to establish proper Linux user identities, groups, and systemd limits.
3. Use **A-03** to configure kernel memory parameters, disable Transparent HugePages, and establish baseline EDU monitoring.
4. Apply **A-04** to provision storage LUNs, configure multipathing, and benchmark I/O latency.
5. Conclude with **A-05** to open firewall ports, verify DNS resolution, and enforce clock synchronization via Chrony.
