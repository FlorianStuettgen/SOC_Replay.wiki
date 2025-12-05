# EvoSec-Lab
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

> **Tagline:** Engineered with enterprise-grade precision. Documented with obsession. Operated with fire.

## **Introductory Note / Disclaimer**

> [!NOTE]  
> EvoSec-Lab is a **portfolio-grade enterprise lab** engineered with meticulous attention to detail.  
> It combines hardware, software, network, and operational processes into a cohesive, secure, and reproducible environment.  
> 
> **Important:** All sensitive credentials, exact network configurations, and production-equivalent secrets are **obfuscated or excluded** to maintain operational security.  
> This wiki is designed to **showcase skills, architecture, and methodology**, not to expose critical infrastructure.

---

This wiki demonstrates:

- **Enterprise-Grade Engineering:** Hardware, software, and network designs mirror real-world production environments.
- **Documentation Excellence:** Diagrams, tables, and notes ensure clarity and repeatability.
- **Security Awareness:** Operational security (OpSec) is strictly maintained throughout all published content.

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

## **Key Highlights**

- **Enterprise-Grade Simulation** — Hardware and network topology mirror real production environments with realistic workloads.  
- **Project Controls Workflows** — Formalized processes for planning, monitoring, and documenting IT and network operations.  
- **Security Experimentation** — Deployment of honeypots, tar pits, and network monitoring for safe adversarial testing.  
- **Automation & Orchestration** — LLM + SaltStack dynamically manage VM placement, firewall rules, and honeypot activation.  
- **Isolated Testing Environment** — Fully contained lab for experimentation, mitigating risk to any external or production systems.  
- **Thorough Documentation** — Diagrams, notes, and procedures ensure repeatability, transparency, and operational clarity.

---

### **Visual Workflow Overview**

```mermaid
graph TD
    A[Lab Goals] --> B[Isolation & Security]
    A --> C[Automation & Orchestration]
    A --> D[Professional Documentation]
    B --> E[Qubes OS AppVMs]
    B --> F[Honeypot Nodes]
    C --> G[SaltStack + LLM]
    D --> H[Diagrams & Runbooks]

## **Lab Overview & Physical Platform**

This section integrates hardware, software, and operational details into a cohesive overview, highlighting all major components in the environment.

<details open>
<summary><em>Component List, Specifications, and Operational Status</em></summary>

| Component                 | Specification                        | Description                                                                 | Status |
|---------------------------|-------------------------------------|----------------------------------------------------------------------------|--------|
| **Compute Node (R710)**   | Dell R710, dual Xeon, 128GB RAM     | Runs **Qubes OS** as the primary experimental hypervisor for multi-domain security isolation (AppVMs for management, honeypots, and guest domains). | 🟦 Secure & Isolated |
| **Primary Storage (EqualLogic + Avid Bay)** | Dual EqualLogic FS7610 + Avid 18-bay chassis | Runs **Proxmox VE** to host storage-centric VMs, containers, and orchestration services. Provides redundant, high-performance iSCSI/NFS storage for all lab workloads. | 🟩 Operational & Stable |
| **Core Switch**           | Dell X1052P — 52-port VLAN trunking | Layer 2 central switch managing VLAN segmentation, PoE, and high-throughput traffic. | 🟩 Active |
| **Perimeter Firewall**    | Cisco ASA 5510/5515-X + SonicWall SRA 4200 | Security boundary with adaptive firewalling, VPN, intrusion prevention, and multi-zone segmentation. | 🟩 Hardened & Secure |
| **SOC Node**              | Panasonic Toughbook → SELKS + Suricata | Real-time monitoring, ELK stack integration, IDS/IPS, and DPI analysis. | 🟧 Live DPI Active |
| **Out-of-Band Management** | OpenGear CM4148 + Rack KVM + HP TFT5600 | Remote access, serial console switching, KVM-over-IP for all rack devices. | 🟩 Always Accessible |
| **Patch Panels & Cabling** | Standard 24/48-port panels | Structured cabling for connectivity, redundancy, and isolation. | 🟩 Fully Installed |
| **Lab Workstation**       | Desktop PC + monitors               | Administrative orchestration and monitoring of the lab environment. | 🟩 Operational |
| **Honeypot Nodes**        | Virtualized in Qubes OS AppVMs      | Attack surface simulation for IDS/IPS validation. | 🟧 Active |

</details>

---

### **Compute & Storage**
<details open>
<summary><em>Details</em></summary>

- **Dell R710** runs **Qubes OS**, isolating all workloads into AppVMs for management, lab experimentation, honeypots, and guest domains.  
- **EqualLogic FS7610 + Avid 18-bay chassis** run **Proxmox VE**, hosting storage-heavy VMs, orchestration, and containerized workloads.  
- This **dual-hypervisor setup** separates compute isolation (Qubes OS) from storage orchestration (Proxmox VE), maximizing security while maintaining performance.

```mermaid
graph TD
    R710[Qubes OS R710] -->|Runs| AppVMs[Management & Lab Workloads]
    EqualLogic[EqualLogic + Avid] -->|Runs| Proxmox[Storage & Containers]
    AppVMs -->|Isolated Workloads| Honeypots[Honeypot VMs]
</details>

Network & OOB Management
<details open> <summary><em>Details</em></summary>

Dell X1052P handles all VLAN segmentation and high-throughput traffic.

Patch panels and structured cabling maintain clean, redundant connectivity.

Out-of-band access via OpenGear CM4148 and Rack KVM ensures management during network outages.

graph LR
    CoreSwitch[Core Switch] --> VLANs[VLAN Segments]
    VLANs --> R710[R710 Compute Node]
    VLANs --> Storage[EqualLogic + Avid]
    OOB[OpenGear + KVM] --> CoreSwitch

</details>

Security & SOC Node
<details open> <summary><em>Details</em></summary>

Panasonic Toughbook running SELKS + Suricata provides real-time monitoring, intrusion detection, and ELK integration.

SaltStack orchestrates dynamic VM placement, firewall adjustments, and honeypot activation across Proxmox and Qubes OS domains.

LLM-driven analytics interpret logs, anticipate threats, and reconfigure the network in real time.

graph TD
    Logs[Network & System Logs] --> LLM[LLM Analytics]
    LLM --> SaltStack[Dynamic Orchestration]
    SaltStack --> Qubes[AppVMs & Honeypots]
    SaltStack --> Proxmox[Storage VMs & Containers]

</details> ```

