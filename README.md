# 💫 About Me

IT professional with 4+ years of experience in endpoint deployment, Active Directory administration,
and user support across a 1,000+ user enterprise environment.

Currently working as a **Technical Support Representative (Tier II)** at Cyber Power Systems,
handling complex hardware and software escalations and managing end-to-end cases in Dynamics 365.

Previously at **Minnesota State University, Mankato** — deploying 10–15 Windows, macOS, and iPad
endpoints weekly via SCCM and Jamf, managing AD accounts and domain enrollment, and documenting
procedures in TeamDynamix.

Outside of work, I build and operate homelab infrastructure that mirrors production environments —
focused on virtualization, hybrid identity, observability, backup/DR, and automation.

Currently completing **Microsoft Certified: Windows Server Hybrid Administrator Associate (AZ-800/801)**.

---

## 🧠 Infrastructure Projects

### 🏛️ Project Olympus — Self-Hosted Proxmox Infrastructure
*March 2026 – Present*

Production homelab running on Proxmox VE with 7 LXC containers across a fully segmented network.

**Infrastructure Stack:**
- **DNS** — Pi-hole with internal `.olympus.lab` zone and A records for all services
- **Reverse Proxy** — Nginx with wildcard SSL/TLS termination
- **Monitoring** — Prometheus + Grafana dashboards + Alertmanager routing alerts to Discord
- **Backup** — Proxmox Backup Server with vzdump, 3-2-1 retention strategy, pct restore tested
- **Automation** — N8N workflows for health monitoring and backup verification; Python script for
  container status reporting; Bash scripts for automated Node Exporter deployment across all containers
- **Remote Access** — Twingate zero-trust access for secure remote management
- **Storage** — Nextcloud for self-hosted cloud storage

**Operational Results:**
- 98.45% uptime maintained on full monitoring stack
- Completed full DR simulation — zero data loss, **2-minute RTO** (vs. 2-hour target)
- Authored formal DR runbook executable by someone unfamiliar with the environment
- Automated backup verification alerts to Discord on daily schedule

👉 [View Repository](https://github.com/Nimesh04/Olympus)

---

### 🔧 Hybrid Active Directory & Entra ID Lab (AZ-800)
*February 2026 – Present*

Designed and implemented a hybrid identity environment integrating on-premises Active Directory
with Microsoft Entra ID.

**Key Work:**
- Built AD DS forest (`corp.lab`) with DNS, OU structure, GPOs, and delegation
- Configured Azure AD Connect with Password Hash Sync and OU-scoped filtering
- Synced users and groups to Microsoft Entra ID and validated cloud authentication
- Registered on-premises Domain Controller with **Azure Arc**
- Queried domain controller authentication logs using **KQL** in Azure Monitor
- Managed infrastructure using Windows Admin Center

**Troubleshooting Experience:**
- Diagnosed DC promotion failures (SID conflicts, Kerberos time sync issues)
- Resolved GPO application failures using `gpresult` and policy analysis
- Worked through UPN suffix mismatch and Azure AD Connect scope conflicts

👉 [View Repository](https://github.com/Nimesh04/AZ-800-Lab)

---

### 🧱 Active Directory Infrastructure Lab
*November 2025 – January 2026*

End-to-end Windows Server 2022 domain environment built from scratch in VMware.

- Deployed domain controller with AD DS, DNS, and DHCP
- Designed OU structure and implemented **15+ Group Policy Objects** for security hardening
  (password complexity, account lockout, screen lock, software restriction)
- Automated bulk user provisioning via **PowerShell CSV scripts**
- Simulated account lockouts and performed domain recovery scenarios
- Authored SOP for bulk account management

---

### ⚙️ InfraCraft — Distributed Job Execution Engine
*Python*

Flask-based job execution system built to practice real-world system design patterns.

- Concurrent task handling with thread-safe execution and timeout controls
- Logging and monitoring dashboard for job visibility
- Designed to simulate distributed systems concepts (job queues, worker threads, failure handling)

👉 [View Repository](https://github.com/Nimesh04/InfraCraft)

---

## 💻 Technical Skills

**Systems & Infrastructure**
- Proxmox VE (LXC containers, VM management, storage pools, networking)
- Windows Server 2022 (AD DS, DNS, DHCP, GPO)
- Linux — Ubuntu / Debian (systemd, SSH, Bash, service management)
- Windows 10 / 11 endpoint administration
- macOS support via Jamf MDM

**Identity & Access Management**
- Active Directory (users, groups, OUs, GPO, delegation, FSMO roles)
- Microsoft Entra ID / Azure AD Connect (PHS, OU filtering, UPN sync)
- Azure Arc — DC registration and hybrid management
- MFA, Conditional Access, SSO
- User provisioning / deprovisioning lifecycle

**Endpoint & Device Management**
- SCCM — imaging pipelines, task sequences, software deployment, compliance
- Jamf — macOS/iOS MDM enrollment, profiles, policies, smart groups
- Windows Autopilot (conceptual + lab)
- Microsoft Intune — device compliance, app deployment

**Backup & Recovery**
- Proxmox Backup Server, vzdump, pct restore
- 3-2-1 backup strategy design and implementation
- DR simulation and runbook authoring

**Monitoring & Observability**
- Prometheus — metrics collection and alerting rules
- Grafana — dashboard design for infrastructure visibility
- Alertmanager — alert routing to Discord / notification channels
- N8N — workflow automation for health checks and backup verification
- Uptime Kuma

**Networking & Security**
- TCP/IP, DNS, DHCP, VLANs, subnetting
- Nginx reverse proxy with SSL/TLS
- Pi-hole DNS (internal zone management, ad blocking)
- Twingate zero-trust remote access
- Firewall concepts, least privilege, network segmentation

**Automation & Scripting**
- PowerShell — AD user provisioning, Group Policy management, system queries
- Python — backup verification scripts, N8N integration
- Bash — automated deployment scripts across LXC containers
- KQL — authentication log queries in Azure Monitor

**Ticketing & Tools**
- TeamDynamix (SLA-based ticket management, documentation)
- Dynamics 365 (case management, SOP maintenance)
- Event Viewer, gpresult, dcdiag, repadmin
- Windows Admin Center

---

## 📜 Certifications

- **Microsoft Certified: Windows Server Hybrid Administrator Associate (AZ-800 & AZ-801)** — In Progress

---

## ✍️ Notes

Building practical systems administration skills through hands-on lab work, real infrastructure
operations, and deliberate troubleshooting — not just reading about it.

Every project here is something I built, broke, diagnosed, and documented.
