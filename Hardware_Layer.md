# Hardware Layer

## Physical Rack & Infrastructure
The EvoSec-Lab rack houses all enterprise-grade hardware used for compute, storage, networking, and monitoring.

### Rack Diagram
<div align="center">
  <img src="/assets/photos/test2.jpeg" alt="Enterprise Rack" width="90%" style="border-radius: 12px; box-shadow: 0 6px 20px rgba(0,0,0,0.25);"/>
</div>

### Components Overview

| Component        | Model / Specs                            | Function / Role                                                                 | State |
|-----------------|-----------------------------------------|-------------------------------------------------------------------------------|-------|
| **Compute Node (R710)**   | Dell R710, dual Xeon, 128GB RAM | Hosts Qubes OS for multi-domain isolation (AppVMs, Lab, Honeypots, Guest) | 🟦 Active |
| **Primary Storage (EqualLogic + Avid Bay)** | Dual EqualLogic FS7610 + Avid 18-bay | Hosts Proxmox VE, containerized storage VMs, orchestration services | 🟩 Active |
| **Core Switch**  | Dell X1052P — 52-port VLAN trunking | Layer 2 central switch managing VLANs, PoE, and high throughput | 🟩 Active |
| **Firewall** | Cisco ASA + SonicWall | Perimeter security, VPN, zone-based filtering | 🟩 Active |
| **SOC Node**     | Panasonic Toughbook → SELKS + Suricata | Real-time monitoring, IDS/IPS, ELK stack integration | 🟧 Monitoring |
| **OOB Management** | OpenGear CM4148 + KVM | Remote console and management access to all rack devices | 🟩 Ready |
| **Patch Panels & Cabling** | Standard 24/48-port | Structured cabling for redundancy and isolation | 🟩 Installed |

### Notes
- All hardware is physically isolated to prevent cross-contamination between experimental and production networks.
- The dual-hypervisor approach separates **compute workloads** (Qubes OS) from **storage orchestration** (Proxmox VE) for maximum security.
- Out-of-band access ensures you can manage the lab even during simulated network failures.

---

[⬅ Back to Home](Home)
[➡ Virtualization & Qubes OS](Virtualization_Qubes_OS)
