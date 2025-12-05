# EvoSec-Lab Architecture Overview

<div align="center">
  <img src="/assets/diagram.svg" alt="EvoSec-Lab Architecture Diagram" width="90%" style="border-radius: 12px; box-shadow: 0 6px 20px rgba(0,0,0,0.25);" />
</div>

---

## 🔹 Architecture Summary

EvoSec-Lab’s architecture is designed around **modular trust zones, dynamic orchestration, and layered monitoring**, allowing for:

- **Secure isolation** of applications, honeypots, and management systems  
- **Real-time orchestration** of VLANs and VM placement  
- **Comprehensive visibility** via SOC and telemetry pipelines  
- **Automated, policy-driven responses** through an LLM agent  

---

## 🏢 Physical Rack & Infrastructure

| Component | Role | State | Notes |
|-----------|------|-------|-------|
| 💻 **Dell R710** | Qubes OS Hypervisor | Active | Hosts app and lab VMs |
| 💾 **Dual EqualLogic FS7610 + Avid Chassis** | Storage (Proxmox VE) | Active | High-performance iSCSI targets for VMs |
| 🔀 **Dell X1052P Core Switch** | Core networking | Active | VLAN trunking, L2/L3 switching |
| 🛡️ **Cisco ASA + SonicWall** | Firewall / Perimeter | Active | IDS/IPS traffic feeds to SOC |
| 🖧 **OpenGear CM4148 + KVM** | Out-of-Band Management | Ready | Serial-over-LAN, remote console |
| 👁️ **Panasonic Toughbook (SOC)** | IDS / SOC | Monitoring | SELKS + Suricata, real-time log ingestion |

---

## 🖥️ Virtual Infrastructure

### **VLAN 10: App VMs (Lab Zone)**
- **VM1 & VM2**: Application and services  
- **State**: Running  
- **Purpose**: Simulate production workloads for testing

### **VLAN 20: Honeypots (Honeypot Zone)**
- **Honeypot VM**: Low-interaction trap  
- **State**: Armed  
- **Purpose**: Collect attacker behavior and telemetry

### **VLAN 30: Tar Pits (Honeypot Zone)**
- **Tar Pit VM**: Connection slowdown for attackers  
- **State**: Armed  

### **LLM Control / Automation Plane**
- **LLM Agent VM**: Ingests logs, triggers VLAN shifts, orchestrates honeypots  
- **Purpose**: Adaptive threat response and orchestration

---

## 🔒 Trust Zones

| Zone | Color | Purpose |
|------|-------|---------|
| Management | 🔵 Blue | Admins, out-of-band management |
| Core | 🟢 Green | Core networking and storage services |
| DMZ | 🟡 Yellow | Externally facing services with limited access |
| Lab | 🟠 Orange | Application and service testing |
| Honeypot | 🔴 Red | Isolated attacker traps |
| Guest | ⚫ Black | Temporary / visitor access |

---

## 🔗 Traffic Flow Highlights

- **Compute → Storage**: R710 hypervisor communicates with EqualLogic for VM storage I/O  
- **VM → Core Switch**: VLAN traffic flows to central switch for routing and segmentation  
- **Honeypot → SOC**: Attack traffic captured and analyzed in real-time  
- **Firewall → SOC**: IDS feed and policy enforcement events logged  
- **OOB → Hardware**: Remote console access to R710 and storage  
- **LLM → Hypervisor / SOC**: Orchestrates dynamic VLAN shifts, activates honeypots

---

## ⚡ Dynamic Orchestration

- **VLAN reassignment** at millisecond scale  
- **LLM-driven triggers** based on real-time events  
- **Automated responses** include:
  - Isolating compromised VMs  
  - Activating honeypots / tar pits  
  - Adjusting traffic routing and VLAN memberships  

---

## 📝 Rendering the Diagram

- Use the SVG `/assets/diagram.svg` for static pages  
- For interactive editing, paste the Mermaid code into [Mermaid Live Editor](https://mermaid.live/) or [MermaidCharts.com](https://mermaidcharts.com/)  
- Supports icons, dynamic animations, and color-coded trust zones

---
