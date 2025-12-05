# EvoSec-Lab Software Stack

---

## 🖥️ Hypervisors & Virtualization

| Layer | Technology | Role | Notes |
|-------|-----------|------|-------|
| Hypervisor | **Qubes OS** | Primary hypervisor for Dell R710 | Security-focused, compartmentalized VMs for lab workloads |
| Virtualization | **Proxmox VE** | Storage virtualization & secondary hypervisor | Manages EqualLogic storage arrays, VM provisioning, and snapshots |
| VM Management | **Libvirt / KVM** | Low-level VM orchestration | Used by Qubes OS and Proxmox for VM lifecycle management |
| Containerization | **Docker / Podman** | Microservice experimentation | Lightweight containers for isolated lab services |

---

## 🛠️ Operating Systems

| System | Role | Notes |
|--------|------|------|
| **Qubes OS Templates** | Lab VM base | Debian and Fedora templates for App VMs |
| **Debian / Ubuntu LTS** | Core services & monitoring | Stable environment for SOC, automation, and proxies |
| **SELKS** | Security monitoring | Deployed on SOC console for Suricata IDS/IPS |

---

## 🌐 Networking & Security Software

| Tool | Purpose | Notes |
|------|--------|------|
| **Cisco ASA / SonicWall OS** | Firewall / Perimeter security | IDS feed to SOC, VLAN enforcement |
| **Open vSwitch (OVS)** | Virtual switch | VLAN segmentation within hypervisors |
| **pfSense (optional lab VM)** | Routing / VPN experimentation | Supports lab-to-lab VPN testing |
| **Wireshark / Tshark** | Packet capture & analysis | Used in SOC or lab VMs for traffic inspection |

---

## 🤖 Automation & Orchestration

| Component | Role | Notes |
|-----------|------|------|
| **LLM Agent** | Orchestration & real-time monitoring | Reads logs, triggers VLAN shifts, automates honeypot/tarpit activation |
| **Ansible / Terraform** | IaC & provisioning | VM, container, and network automation |
| **GitHub Actions / CI/CD** | Pipeline automation | Automates lab deployments and updates |
| **Prometheus + Grafana** | Monitoring & alerting | Tracks VM health, network flows, and system metrics |

---

## 📊 Monitoring & Logging

| Tool | Purpose | Notes |
|------|--------|------|
| **ELK Stack (Elastic / Logstash / Kibana)** | Centralized log management | Aggregates logs from VMs, SOC, and firewalls |
| **Suricata IDS / SELKS** | Threat detection & packet inspection | Real-time IDS with alerts sent to SOC console |
| **Nagios / Zabbix** | Host and service monitoring | Ensures uptime and tracks resource utilization |

---

## 💾 Storage & Backup Software

| Software | Role | Notes |
|----------|------|------|
| **Proxmox VE Storage Manager** | VM storage orchestration | Manages EqualLogic iSCSI arrays and snapshots |
| **rsync / BorgBackup** | Backup automation | Scheduled snapshots to off-site storage |
| **ZFS / RAID tools** | Filesystem & redundancy | Ensures data integrity for lab workloads |

---

## ✅ Summary

The software stack in EvoSec-Lab emphasizes:

- **Security & isolation** via Qubes OS and network segmentation  
- **High flexibility** with Proxmox, Docker, and containerized services  
- **Automation-first operations** using LLM, Ansible, and CI/CD pipelines  
- **Visibility & observability** through logging, metrics, and SOC integrations  

This stack enables research-grade experimentation while maintaining an enterprise-standard, secure, and reproducible environment.
