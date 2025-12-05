# Lab Overview & Physical Platform

This page details the hardware, software, and operational foundations of **EvoSec-Lab**, emphasizing enterprise-grade architecture and operational rigor.

<details open>
<summary><em>Component list, specifications, and operational status</em></summary>

| Component        | Specification                            | Description                                                                 | Status |
|-----------------|-----------------------------------------|----------------------------------------------------------------------------|--------|
| **Compute Node (R710)**   | Dell R710, dual Xeon, 128GB RAM | Runs **Qubes OS** as the primary experimental hypervisor for multi-domain security isolation. | 🟦 Secure & Isolated |
| **Primary Storage (EqualLogic + Avid Bay)** | Dual EqualLogic FS7610 + Avid 18-bay chassis | Runs **Proxmox VE** for storage-centric VMs and orchestration. | 🟩 Operational & Stable |
| **Core Switch**  | Dell X1052P — 52-port VLAN trunking | Layer 2 central switch managing VLAN segmentation, PoE, and traffic. | 🟩 Active |
| **Perimeter Firewall** | Cisco ASA 5510/5515-X + SonicWall SRA 4200 | Security boundary with adaptive firewalling, VPN, intrusion prevention. | 🟩 Hardened & Secure |
| **SOC Node**     | Panasonic Toughbook → SELKS + Suricata | IDS/IPS, ELK stack integration, and DPI analysis. | 🟧 Live DPI Active |
| **Out-of-Band Management** | OpenGear CM4148 + Rack KVM + HP TFT5600 | Remote access, serial console switching, KVM-over-IP. | 🟩 Always Accessible |
| **Patch Panels & Cabling** | Standard 24/48-port panels | Structured cabling for connectivity, redundancy, and isolation. | 🟩 Fully Installed |
| **Lab Workstation** | Desktop PC + monitors | Administrative orchestration and monitoring of the lab environment. | 🟩 Operational |
| **Honeypot Nodes** | Virtualized in Qubes OS AppVMs | Attack surface simulation for IDS/IPS validation. | 🟧 Active |

</details>

---

## **Compute & Storage**

```mermaid
flowchart LR
    R710[Qubes OS - Dell R710] --> AppVMs[Management / Lab / Honeypots / Guest]
    EqualLogic[Proxmox VE - Storage Cluster] --> VMs[Storage VMs & Containers]
    R710 --> EqualLogic
