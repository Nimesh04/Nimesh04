# 💫 About Me

IT professional with a B.S. in Computer Information Technology, focused on infrastructure: Windows Server, Active Directory and Entra ID, virtualization, observability, backup/DR, and automation. Moving toward systems administration and cloud operations.

Currently a **Technical Support Representative (Tier II)** at Cyber Power Systems, handling complex hardware and software escalations and managing end-to-end cases in Dynamics 365.

Previously a part-time **IT Support Specialist at Minnesota State University, Mankato** (2021–2025) while completing my degree. I deployed 10–15 Windows, macOS, and iPad endpoints weekly via SCCM and Jamf, managed AD accounts and domain enrollment across a 1,000+ user environment, and documented procedures in TeamDynamix.

Outside of work, I build and operate homelab infrastructure that mirrors production environments: virtualization, hybrid identity, observability, backup/DR, and automation.

Currently studying for **AZ-104 (Microsoft Azure Administrator)**. Passed AZ-900.

---

## 🧠 Infrastructure Projects

### ☁️ Azure Administration Lab (AZ-104)
*December 2026 – Present*

Hands-on Azure labs built alongside my AZ-104 (Microsoft Azure Administrator) preparation, covering identity, networking, storage, compute, and monitoring.

👉 [View Repository](https://github.com/Nimesh04/AZ-104-Lab)

---

### 🏛️ Project Olympus — Self-Hosted Proxmox Infrastructure
*March 2026 – June 2026*

Production-style homelab on Proxmox VE with 7 LXC containers across a segmented network. Services are named after the Greek pantheon (Athena for Pi-hole, Hermes for N8N, Argus for Uptime Kuma, Cerberus for Nginx Proxy Manager, Hephaestus for Portainer).

<img width="896" height="618" alt="image" src="https://github.com/user-attachments/assets/bdfb3198-d43b-465b-8f93-7a09a20549c1" />


**Infrastructure Stack:**
- **Cluster** — Two-node Proxmox cluster (`homelab`: ThinkPad X1 Carbon; `Hyperion`: Dell T5810, 64GB) with a third vote from a `corosync-qnetd` QDevice on a separate machine to keep quorum
- **Compute / Storage** — Containers run on `homelab`; `Hyperion` hosts the Windows Server 2022 domain controller (DC01) on SSD (`local-lvm`) and HDD (`vmdata`) storage
- **DNS** — Pi-hole with internal `.olympus.lab` zone and A records for all services
- **Reverse Proxy** — Nginx with wildcard SSL/TLS termination
- **Monitoring** — Prometheus + Grafana dashboards + Alertmanager routing alerts to Discord
- **Backup** — Proxmox Backup Server with vzdump, 3-2-1 retention strategy, `pct restore` tested
- **Automation** — N8N workflows for health monitoring and backup verification; Python script for container status reporting; Bash scripts for automated Node Exporter deployment across all containers
- **Containers** — Docker and Portainer
- **Remote Access** — Twingate zero-trust access for secure remote management
- **Storage** — Nextcloud for self-hosted cloud storage

**Operational Results:**
- 98.45% uptime maintained on the full monitoring stack
- Completed a full DR simulation with zero data loss and a **2-minute RTO** (vs. a 2-hour target)
- Authored a formal DR runbook executable by someone unfamiliar with the environment
- Automated daily backup verification alerts to Discord

👉 [View Repository](https://github.com/Nimesh04/Olympus)

---

### 🔧 Hybrid Active Directory & Entra ID Lab
*November 2025 – May 2026*

Windows Server 2022 domain environment built from scratch (starting in VMware), then extended into a hybrid identity environment integrating on-premises Active Directory with Microsoft Entra ID. The domain controller (`olympuscorp.lab`) now runs on the Proxmox cluster.

**Key Work:**
- Deployed a domain controller with AD DS, DNS, and DHCP; designed the OU structure and delegation
- Implemented **15+ Group Policy Objects** for security hardening (password complexity, account lockout, screen lock, software restriction)
- Automated bulk user provisioning via **PowerShell CSV scripts** and authored an SOP for bulk account management
- Simulated account lockouts and performed domain recovery scenarios
- Configured Azure AD Connect with Password Hash Sync and OU-scoped filtering
- Synced users and groups to Microsoft Entra ID and validated cloud authentication
- Registered the on-premises Domain Controller with **Azure Arc**
- Queried domain controller authentication logs using **KQL** in Azure Monitor
- Managed infrastructure using Windows Admin Center

**Troubleshooting Experience:**
- Diagnosed DC promotion failures (SID conflicts, Kerberos time sync issues)
- Resolved GPO application failures using `gpresult` and policy analysis
- Worked through UPN suffix mismatch and Azure AD Connect scope conflicts

👉 [View Repository](https://github.com/Nimesh04/AZ-800-Lab)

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
- Linux: Ubuntu / Debian (systemd, SSH, Bash, service management)
- Windows 10 / 11 endpoint administration
- macOS support via Jamf MDM

**Identity & Access Management**
- Active Directory (users, groups, OUs, GPO, delegation, FSMO roles)
- Microsoft Entra ID / Azure AD Connect (PHS, OU filtering, UPN sync)
- Azure Arc: DC registration and hybrid management
- MFA, SSO
- User provisioning / deprovisioning lifecycle

**Cloud**
- Microsoft Azure (AZ-900 passed, AZ-104 in progress)
- Azure Monitor, Log Analytics, KQL
- Azure Arc, Microsoft Entra ID

**Endpoint & Device Management**
- SCCM: imaging pipelines, task sequences, software deployment, compliance
- Jamf: macOS/iOS MDM enrollment, profiles, policies, smart groups
- Learning: Microsoft Intune, Windows Autopilot

**Backup & Recovery**
- Proxmox Backup Server, vzdump, `pct restore`
- 3-2-1 backup strategy design and implementation
- DR simulation and runbook authoring

**Monitoring & Observability**
- Prometheus: metrics collection and alerting rules
- Grafana: dashboard design for infrastructure visibility
- Alertmanager: alert routing to Discord / notification channels
- N8N: workflow automation for health checks and backup verification
- Uptime Kuma

**Networking & Security**
- TCP/IP, DNS, DHCP, VLANs, subnetting
- Nginx reverse proxy with SSL/TLS
- Pi-hole DNS (internal zone management, ad blocking)
- Twingate zero-trust remote access
- Firewall concepts, least privilege, network segmentation

**Automation & Scripting**
- PowerShell: AD user provisioning, Group Policy management, system queries
- Python: backup verification scripts, N8N integration
- Bash: automated deployment scripts across LXC containers
- KQL: authentication log queries in Azure Monitor

**Ticketing & Tools**
- TeamDynamix (SLA-based ticket management, documentation)
- Dynamics 365 (case management, SOP maintenance)
- Event Viewer, gpresult, dcdiag, repadmin
- Windows Admin Center

---

## 📜 Certifications

- **Microsoft Certified: Azure Fundamentals (AZ-900)**
- **Microsoft Certified: Azure Administrator Associate (AZ-104)** — In Progress

---

## ✍️ Notes

Building practical systems administration skills through hands-on lab work, real infrastructure operations, and deliberate troubleshooting, not just reading about it.

Every project here is something I built, broke, diagnosed, and documented.
