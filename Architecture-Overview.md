# Architecture Overview
Comprehensive Breakdown of the EvoSec-Lab Infrastructure

---

## 🏛️ Purpose of the Architecture
The EvoSec-Lab architecture is designed to mimic a **production-grade, high-reliability, security-aware environment** while remaining fully operable within a homelab.

The objectives guiding this architecture include:
- High availability within practical limits  
- Strong network segmentation  
- Clear trust boundaries  
- Observability across all layers  
- Modularity for future expansion  
- Demonstrating professional engineering principles  

---

## 🧱 Core Architectural Pillars
This environment is built around four main pillars:

### 1. **Compute Layer**
- **Proxmox VE cluster (2 nodes)**  
- Centralized VM and container orchestration  
- PCIe passthrough where appropriate  
- Public/private templates for consistent deployments  

### 2. **Network Layer**
- Dedicated **core, distribution, and access** switching  
- Segmented VLAN architecture with isolated security zones  
- Router performing L3 segmentation, firewalling, and policy control  
- Managed WiFi with isolated SSIDs for IoT, Admin, Guests  

### 3. **Storage Layer**
- Local SSD/NVMe storage on each node  
- Networked storage (where applicable) for backups, replication, and archival  
- Tiered storage strategy for performance vs reliability  

### 4. **Security & Observability Layer**
- Distributed telemetry collection  
- Full-flow packet inspection (Zeek / Suricata)  
- Elastic-based logging pipeline  
- Hardened access and authentication  

---

## 🗺️ High-Level Topology Diagram
*(If you later provide an image, it can be added here. For now, this section describes the topology.)*
<html>
<body>
<!--StartFragment--><p data-start="2007" data-end="2058">[ISP]<br>
|<br>
[Router] — Core Firewall Policies<br>
|</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
[Core Switch] — VLAN Trunk
--
 
[Proxmox Node 1]      [Proxmox Node 2]
 
[Services Network] — Containers, Apps, Internal Services
 
[Management Network] — Out-of-band, IPMI/iDRAC, PVE Management
 
[Security Network] — SIEM, Packet Capture, IDS/IPS
 
[User/Client Networks] — Admin, Trusted, IoT, Guest

</div></div><!--EndFragment-->
</body>
</html>

---

## 🧬 Environment Components

### **Compute**
- Proxmox VE cluster running virtualization + containerization  
- Standardized VM templates for Ubuntu Server, Debian, and specialized OS images  
- LXC containers for microservices  

### **Network**
- Layer-3 router with firewall policies at the boundary  
- VLANs for:
  - Management  
  - Security  
  - Services  
  - Infrastructure  
  - IoT / Guest  
- DHCP reservations for key systems  
- DNS split-horizon capabilities  

### **Storage**
- ZFS, EXT4, or similar depending on host  
- VM replication between nodes  
- Backup target via NAS or external disk  
- Offsite backup strategy (cloud or cold storage)  

---

## 🔐 Security Model (High-Level)
The architecture follows a **Zero-Trust Inspired Model**, including:
- No implicit trust between VLANs  
- Principle of Least Privilege applied at the network, user, and service layer  
- All admin access routed through a hardened bastion  
- Authentication logged and forwarded to SIEM  
- Network sensors monitoring east–west traffic  

---

## 📡 Observability Strategy
A unified monitoring and logging approach provides:
- System metrics (CPU, RAM, disk, latency)  
- Proxmox cluster health  
- Network telemetry (Zeek, Suricata)  
- Application logs  
- Centralized dashboards and alerting  

---

## 🧭 Architectural Goals Check
| Goal | Supported |
|------|-----------|
| High availability | ✔ Within homelab constraints |
| Scalable | ✔ Modular topology |
| Secure | ✔ Network segmentation, SIEM, IDS |
| Observable | ✔ Unified monitoring stack |
| Professional | ✔ Mirrors enterprise architecture patterns |

---

## 📎 Related Pages
- [[Network Topology]]  
- [[Rack & Hardware Inventory]]  
- [[Security Architecture]]  
