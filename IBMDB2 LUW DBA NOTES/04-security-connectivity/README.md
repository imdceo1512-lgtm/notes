# Domain D: Security and Connectivity

> **Domain Baseline:** IBM Db2 LUW 12.1 on Linux x86-64 (single-member instance `db2inst1`, database `LABDB`).  
> **Target Audience:** Database Administrators, Security Engineers, and Application Architects responsible for authentication, least-privilege authorization, client connectivity, TLS/encryption, auditing, and fine-grained access controls.

---

## Overview

Db2 security is strictly layered: **Connectivity** brings the client packet to the instance, **Authentication** proves who the user is, **Authorization** enforces what authorities and object privileges they hold, **Encryption** (TLS + Native Database/Backup Encryption) protects data in transit and at rest, and **Governance Controls** (`db2audit`, RCAC, LBAC) log actions and filter sensitive rows/columns. Crucially, since Db2 9.7+ and continuing in 12.1, `SYSADM` is separated from `SECADM` and `DATAACCESS`—an instance administrator can keep the engine running without being able to read sensitive customer data.

Domain D covers every security and connectivity layer, along with a systematic 6-layer troubleshooting methodology.

---

## Domain Lessons

| Lesson ID | Lesson Title | Focus Areas | Verification |
|---|---|---|---|
| [D-01](D-01-authentication-os-identity-security-plugins.md) | Authentication, operating-system identity, providers, and security plugins | `SERVER`, `SERVER_ENCRYPT`, `KERBEROS`, `GSSPLUGIN`, `TOKEN` (JWT), `GROUP_PLUGIN`, PAM | Reference-checked |
| [D-02](D-02-authorities-privileges-roles-effective-access.md) | Authorities, privileges, roles, groups, ownership, and effective access | `SYSADM` vs `SECADM` vs `DBADM` vs `DATAACCESS`, `CREATE ROLE`, `AUTH_LIST_*` | Reference-checked |
| [D-03](D-03-client-catalogs-drivers-acr-wlb.md) | Client catalogs, aliases, drivers, connection configuration, and reroute | CLP catalogs, `db2dsdriver.cfg`, JDBC/CLI/`ibm_db`, ACR & WLB | Reference-checked |
| [D-04](D-04-tls-certificates-keystores-native-backup-encryption.md) | TLS, certificates, keystores, native database encryption, and backup encryption | GSKit `.p12`/`.kdb`, `SSL_SVCENAME`, `CREATE DB ... ENCRYPT`, master key rotation | Reference-checked |
| [D-05](D-05-auditing-rcac-masks-lbac-controls.md) | Auditing, RCAC, masks, LBAC, and sensitive-data controls | `db2audit`, `CREATE AUDIT POLICY`, RCAC `PERMISSION`/`MASK`, LBAC labels | Reference-checked |
| [D-06](D-06-layered-security-connectivity-diagnosis.md) | Layer-by-layer security and connectivity failure diagnosis | 6-layer triage from TCP/DNS to TLS, Auth, Authorities, RCAC, and Driver | Reference-checked |

---

## Suggested Progression

1. Start with **D-01** to configure authentication modes (`SERVER_ENCRYPT`, `TOKEN`, Kerberos) and OS PAM/group plugins.
2. Study **D-02** to implement strict separation of duties (`SYSADM` vs `SECADM`) and role-based least privilege.
3. Configure client connectivity, `db2dsdriver.cfg`, and Automatic Client Reroute (ACR) in **D-03**.
4. Harden data in transit (TLS 1.2/1.3) and at rest (Native Database & Backup Encryption) in **D-04**.
5. Enforce row/column masking (RCAC), LBAC, and `db2audit` compliance trails in **D-05**.
6. Synthesize all layers into a repeatable incident triage playbook in **D-06**.
