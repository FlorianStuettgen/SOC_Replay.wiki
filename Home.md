# Home

<div align="center">
  <img src="/assets/photos/test2.jpeg" alt="Enterprise Rack Configuration" width="90%" style="border-radius: 12px; box-shadow: 0 6px 20px rgba(0,0,0,0.25);"/>
</div>

<div align="center" style="margin-top: 16px;">
  <img src="https://img.shields.io/badge/Status:-Active-brightgreen?style=for-the-badge&logo=proxmox&logoColor=white" alt="Lab Status"/>
  <img src="https://img.shields.io/badge/Built:-Solo-blue?style=for-the-badge&logo=github&logoColor=white" alt="Built Solo"/>
  <img src="https://img.shields.io/badge/License-MIT-lightgrey?style=for-the-badge&logo=github&logoColor=white" alt="MIT License"/>
  <img src="https://img.shields.io/badge/Nerd_Factor:-11/10-pink?style=for-the-badge&logo=dependabot&logoColor=white" alt="Nerd Factor"/>
  <img src="https://img.shields.io/badge/LinkedIn-Florian_Stuettgen-blue?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
</div>

---

> [!NOTE]  
> Engineered with enterprise-grade precision and fully documented hardware, software, and network operations.  
> All sensitive credentials and operational secrets are obfuscated to maintain security while preserving transparency in architecture and workflow.

---

<details open>
<summary><strong>Table of Contents</strong></summary>

1. [Key Highlights](#key-highlights)  
2. [Lab Overview & Platform](#lab-overview--platform)  
   - [Compute & Storage](#compute--storage)  
   - [Network & OOB Management](#network--oob-management)  
   - [Security & SOC Node](#security--soc-node)  
3. [System Architecture & Qubes OS Integration](#system-architecture--qubes-os-integration)  
4. [Logical Architecture & Zones](#logical-architecture--zones)  
5. [Professional Impact](#professional-impact)  
6. [100% Solo Operator](#100-solo-operator)  

</details>

---

## **Key Highlights**
- **Enterprise-Grade Simulation** — Realistic hardware and network topologies emulate production-grade environments.  
- **Project Controls Workflows** — Structured planning, monitoring, and documentation for all IT and network operations.  
- **Security Experimentation** — Safe deployment of honeypots, tar pits, and monitoring tools for threat simulation.  
- **Automation & Orchestration** — LLM + SaltStack dynamically manage VM placement, firewall rules, and honeypot activation.  
- **Isolated Testing Environment** — Fully contained lab for experimentation without external risk.  
- **Comprehensive Documentation** — Diagrams, runbooks, and procedural notes for repeatability and clarity.

---

## **Lab Overview & Physical Platform**
This section presents a detailed overview of the lab’s hardware, software, and operational capabilities, emphasizing the integration of compute, storage, network, and security services.

<details open>
<summary><em>Component list, specifications, and operational status</em></summary>

| Component        | Specification                            | Description                                                                 | Status |
|-----------------|-----------------------------------------|----------------------------------------------------------------------------|--------|
| **Compute Node (R710)**   | Dell R710, dual Xeon, 128GB RAM | Hosts **Qubes OS** for secure multi-domain isolation of management, lab, guest, and honeypot workloads. | 🟦 Secure & Isolated |
| **Primary Storage (EqualLogic + Avid Bay)** | Dual EqualLogic FS7610 + Avid 18-bay chassis | Runs **Proxmox VE** for storage-centric VMs, containers, and orchestration. Provides redundant, high-performance iSCSI/NFS storage. | 🟩 Operational & Stable |
| **Core Switch**  | Dell X1052P — 52-port VLAN trunking | Layer 2 switch with VLAN segmentation, PoE, and high-throughput connectivity. | 🟩 Active |
| **Perimeter Firewall** | Cisco ASA 5510/5515-X + SonicWall SRA 4200 | Security boundary with VPN, intrusion prevention, and multi-zone segmentation. | 🟩 Hardened & Secure |
| **SOC Node**     | Panasonic Toughbook → SELKS + Suricata | Real-time monitoring, ELK stack integration, IDS/IPS, and DPI analytics. | 🟧 Live DPI Active |
| **Out-of-Band Management** | OpenGear CM4148 + Rack KVM + HP TFT5600 | Remote access, serial console switching, and KVM-over-IP for all rack devices. | 🟩 Always Accessible |
| **Patch Panels & Cabling** | 24/48-port structured panels | Structured cabling ensures redundancy, isolation, and high performance. | 🟩 Fully Installed |
| **Lab Workstation** | Desktop PC + monitors | Central orchestration and administrative interface. | 🟩 Operational |
| **Honeypot Nodes** | Virtualized Qubes OS AppVMs | IDS/IPS testing and controlled attack simulation. | 🟧 Active |

</details>

### **Compute & Storage**

<details open>
<summary><em>Overview</em></summary>

- **Dell R710** runs **Qubes OS**, isolating workloads into AppVMs for management, experimentation, and honeypots.  
- **EqualLogic FS7610 + Avid 18-bay chassis** run **Proxmox VE**, hosting storage-intensive VMs and containerized workloads.  
- Dual-hypervisor strategy separates compute isolation (Qubes OS) from storage orchestration (Proxmox VE), balancing security with performance.

</details>

### **Network & OOB Management**

<details open>
<summary><em>Overview</em></summary>

- **Dell X1052P** manages VLAN segmentation, PoE, and high-throughput traffic.  
- Structured patch panels provide clean, redundant connectivity.  
- Out-of-band management via OpenGear CM4148 and Rack KVM ensures uninterrupted access to all devices during outages.

</details>

### **Security & SOC Node**

<details open>
<summary><em>Overview</em></summary>

- **Panasonic Toughbook** with SELKS + Suricata provides real-time monitoring, intrusion detection, and ELK analytics.  
- **SaltStack** orchestrates VM deployment, firewall rules, and honeypot activation across Qubes OS and Proxmox.  
- **LLM-driven analytics** analyze logs, anticipate threats, and reconfigure the lab dynamically.

</details>

---

## **System Architecture & Qubes OS Integration**
<div align="center">
  <img src="/assets/animations/lab-operations.gif" alt="Lab Operations Animation" width="100%"/>
</div>

- **Proxmox VE** handles storage, containers, and orchestration on EqualLogic + Avid hardware.  
- **Qubes OS** isolates experimental workloads securely on R710.  
- **SaltStack** coordinates VM orchestration across Proxmox and Qubes domains.  
- AppVMs are separated by trust level: management, lab, guest, and honeypots.  
- **LLM-driven analytics** optimize performance and dynamically enforce security.

---

## **Logical Architecture & Zones**
<div align="center">
  <img src="/assets/photos/diagram.svg" alt="System Architecture Diagram" width="100%"/>
</div>

| Zone       | Trust     | Color  | Purpose                              |
|------------|-----------|--------|--------------------------------------|
| Management | Highest   | 🔵 Blue | Administrative consoles & critical assets |
| Core       | High      | 🟢 Green | Proxmox VMs & Qubes R710 workloads   |
| DMZ        | Medium    | 🟡 Yellow| Controlled exposure & service testing |
| Lab        | Medium    | 🟠 Orange| Experimental workloads & sandboxing   |
| Honeypots  | Low       | 🔴 Red   | IDS/IPS bait & attack simulation      |
| Guest      | Lowest    | ⚫ Black | Untrusted devices & code testing      |

---

## **Professional Impact**
| Discipline                | Skills & Experience Demonstrated                                    |
|---------------------------|---------------------------------------------------------------------|
| **Network Engineering**    | VLAN design, ASA object-group mastery, L2/L3 architecture, zone-based routing |
| **Security Engineering**   | Honeypot deployment, Suricata IDS tuning, zero-trust enforcement, tar pits |
| **SRE / Platform Engineering** | Observability, HA/DR planning, reproducibility, full-stack orchestration |
| **DevOps & Automation**    | SaltStack orchestration, config-as-code, Qubes OS AppVM management |
| **Technical Leadership**   | End-to-end ownership, workflow optimization, risk-aware system design |
| **Research & Innovation**  | Experimentation with dynamic orchestration, honeypot automation, LLM integration |

---

## **100% Solo Operator**
Every component, configuration, and line of Markdown was completed by **one human**:

- Refurbished and integrated all enterprise hardware.  
- Built and configured Proxmox, Qubes OS, ASA, SonicWall, SELKS, and Suricata.  
- Authored all diagrams, documentation, and runbooks.  
- Continuously adding features, expanding lab operations, and integrating automation.

<p align="center">
  <strong>Built with precision.<br>Documented with obsession.<br>Operated with fire.</strong>
  <br><br>
  <img src="https://img.shields.io/badge/Level-Over_9000-ff0066?style=for-the-badge&logo=dependabot"/>
  <br><br>
  <a href="#home">Back to Top</a>
</p>
