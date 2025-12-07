# EvoSec-Lab Architecture Overview

EvoSec-Lab is a **modular, secure, and highly orchestrated research lab environment** designed to support advanced cybersecurity experimentation, threat simulation, and operational research. The architecture combines **physical hardware, virtualized workloads, layered trust zones, automated orchestration, and comprehensive monitoring** to create a platform that is both resilient and flexible.

---

## Architecture Summary

EvoSec-Lab’s architecture is built around **modular trust zones, dynamic orchestration, and layered monitoring**, which collectively enable:

- **Secure isolation** of applications, honeypots, and administrative systems.  
- **Real-time orchestration** of VLANs and VM placement for dynamic testing and threat response.  
- **Full visibility** into network, compute, and storage activity via SOC telemetry and logging pipelines.  
- **Automated, policy-driven responses** through an LLM Agent, integrated with AI/ML detection.  

**Design Principles:**

1. **Layered Security** – Components are grouped into trust zones to prevent lateral movement and enforce strict access control.  
2. **Dynamic Orchestration** – VLANs and VM placement can shift in real time based on events, threat detection, or experiments.  
3. **Observability** – Logs, telemetry, and alerts are collected continuously to enable situational awareness and reproducible analysis.  
4. **Automation** – The LLM Agent, together with AI/ML analysis and a Policy Engine, performs automated remediation and workload orchestration.  
5. **Scalability & Modularity** – The architecture is designed to easily add or remove compute, storage, or network components without affecting operational integrity.  

---

## Physical Infrastructure

EvoSec-Lab’s physical infrastructure is **enterprise-grade**, providing high availability, performance, and centralized control.

| Component | Role | State | Notes |
|-----------|------|-------|-------|
| **Dell R710** | Qubes OS Hypervisor | Active | Hosts virtual workloads, orchestration, and automation VMs |
| **Dual EqualLogic FS7610 + Avid Chassis** | Storage | Active | High-performance iSCSI targets, redundant configuration |
| **Dell X1052P Core Switch** | Core networking | Active | VLAN trunking, L2/L3 routing, high throughput |
| **Cisco ASA + SonicWall** | Firewall / Perimeter | Active | IDS/IPS integration, logging to SOC |
| **OpenGear CM4148 + KVM** | Out-of-Band Management | Ready | Serial-over-LAN, remote console, hardware recovery |
| **Panasonic Toughbook (SOC)** | SOC / IDS | Monitoring | SELKS + Suricata for real-time logging, alerts, and telemetry |

**Notes:**

- Physical components are organized into **trust zones** to enforce separation of concerns.  
- Storage and hypervisors are clustered for redundancy and high availability.  
- Core networking provides **VLAN-based isolation**, ensuring secure traffic flows across zones.  
- Out-of-band management ensures administrative access during failures or network outages.  

---

## Virtual Infrastructure

The lab’s **virtual infrastructure** is segregated into VLANs corresponding to their function and trust level.

### VLAN 10: Lab / App VMs
- **VM1 & VM2**: Simulate production applications and services.  
- **Purpose**: Provide realistic workloads for testing operational policies.  
- **State**: Running  

### VLAN 20: Honeypots
- **Honeypot VM**: Low-interaction traps to capture attacker behavior.  
- **Purpose**: Collect threat intelligence and telemetry.  
- **State**: Armed  

### VLAN 30: Tar Pits
- **Tar Pit VM**: Connection slowing service for malicious actors.  
- **Purpose**: Extend attacker dwell time for observation without exposing real assets.  
- **State**: Armed  

### LLM Control / Automation Plane
- **LLM Agent VM**: Ingests telemetry from all zones, triggers dynamic VLAN shifts, activates honeypots, and coordinates automated responses.  
- **Purpose**: Orchestration and policy-driven automation across the lab.  

---

## Trust Zones

EvoSec-Lab enforces **logical and physical separation** through trust zones. Each zone corresponds to a VLAN or hardware boundary.

| Zone | Color | Purpose |
|------|-------|---------|
| Management | 🔵 Blue | Admin access, out-of-band control, hypervisor management |
| Core | 🟢 Green | Core network and storage services, internal infrastructure |
| DMZ | 🟡 Yellow | External-facing services, controlled internet access |
| Lab | 🟠 Orange | Application VMs for testing and experimentation |
| Honeypot | 🔴 Red | Isolated attacker traps, tar pits |
| Guest | ⚫ Black | Temporary or visitor access, low trust |

**Key Points:**

- Zones enforce **least privilege access** between components.  
- VLANs map directly to zones for traffic segmentation.  
- Security policies are applied dynamically based on zone membership and orchestration rules.  

---

## Traffic Flow Highlights

Traffic flows are **categorized by purpose**:

- **Compute → Storage**: Hypervisor communicates with EqualLogic storage for VM I/O.  
- **VM → Core Switch**: VLAN traffic flows through the switch for segmentation and routing.  
- **Honeypot → SOC**: Malicious or suspicious traffic is collected and analyzed.  
- **Firewall → SOC**: IDS/IPS alerts and security events are logged.  
- **OOB → Hardware**: Out-of-band console access for recovery and management.  
- **LLM → Hypervisor / SOC**: Orchestrates VLAN shifts, activates honeypots, and triggers automated policy actions.  

**Notes:**

- Flows are clearly divided into **data plane** (compute/storage traffic), **control plane** (orchestration), and **monitoring plane** (alerts/telemetry).  
- Layered monitoring ensures no activity goes unobserved and allows automated responses to incidents.  

---

## Dynamic Orchestration

The EvoSec-Lab environment supports **real-time orchestration**:

- **Millisecond-scale VLAN reassignment**: Redirect workloads or isolate compromised systems.  
- **LLM-driven automation**: Reacts to telemetry, security events, or experimental triggers.  
- **Automated responses** include:
  - Isolating compromised VMs  
  - Activating honeypots or tar pits  
  - Adjusting network routing and VLAN memberships  

**Benefits:**

- Rapid experimentation and attack simulation without manual intervention.  
- Reduced response time and human error.  
- Reproducible workflows for research and testing.  

---

## Observability & SOC Integration

- SOC collects **logs and telemetry** from hypervisors, VMs, honeypots, and firewalls.  
- Real-time alerts feed into the **LLM Agent**, enabling automated orchestration.  
- Continuous monitoring ensures security and operational integrity, supporting both research and defensive experimentation.  

---

## Conclusion

EvoSec-Lab is a **layered, modular, and fully orchestrated security research environment**. Its design balances:

- Security and isolation  
- Automation and observability  
- Flexibility for research workloads and threat simulations  

By combining **trust zones, orchestration, dynamic VLAN management, and comprehensive SOC monitoring**, the architecture provides a **robust, resilient, and transparent lab platform** for advanced security research.

---

## Rendering the Diagram

- Use the SVG `/assets/diagram.svg` for static pages.  
- For interactive editing, paste the Mermaid code into [Mermaid Live Editor](https://mermaid.live/) or [MermaidCharts.com](https://mermaidcharts.com/).  
- Supports **layered trust zones, annotated flows, and callouts** for documentation clarity.
