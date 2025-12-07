# SOC_Replay Network Topology

---

## 🌐 Overview

SOC_Replay employs a **segmented, zero-trust inspired network architecture** designed for:

- Security research and honeypot deployment  
- Dynamic VLAN orchestration  
- Secure access control and monitoring  
- Multi-zone traffic analysis and policy enforcement  

The topology integrates **physical switches, firewalls, hypervisors, and virtualized VLANs** with real-time orchestration by an LLM agent.

---

## 🗂️ VLANs & Zones

| VLAN / Zone | Color | Purpose | Components |
|------------|-------|--------|------------|
| **VLAN 10: App VMs (Lab Zone)** | 🟠 Orange | Application testing, service hosting | VM1, VM2 |
| **VLAN 20: Honeypots (Honeypot Zone)** | 🔴 Red | Trap and observe malicious activity | Honeypot VM |
| **VLAN 30: Tar Pits (Honeypot Zone)** | 🔴 Red | Slow down attackers for analysis | Tar Pit VM |
| **Management Zone** | 🔵 Blue | Admin & out-of-band access | R710, OOB devices |
| **Core Zone** | 🟢 Green | Routing, storage, critical services | Core switch, EqualLogic |
| **DMZ Zone** | 🟡 Yellow | Externally facing services | Firewalls, optional DMZ servers |
| **Guest Zone** | ⚫ Black | Temporary or external access | Isolated guest VMs |

---

## 🔀 Core Networking Components

| Device | Role | Notes |
|--------|------|------|
| **Dell X1052P Core Switch** | L2/L3 Routing & VLAN Segmentation | Handles all inter-VLAN routing |
| **Cisco ASA + SonicWall** | Firewall & IDS Integration | Manages ingress/egress policies and IDS feed |
| **OpenGear CM4148 + KVM** | Out-of-Band Management | Remote console access for switches and servers |

---

## 🖧 Traffic Flow Highlights

- **App VMs → Core Switch**: VLAN traffic flows to switch, segregated by Lab VLAN  
- **Honeypots / Tar Pits → SOC**: All traffic mirrored to SOC for inspection  
- **Core Switch → Firewall**: Routed traffic passes through DMZ/firewall for inspection and logging  
- **Firewall → SOC**: IDS alerts, logs, and telemetry for threat monitoring  
- **OOB → Hardware**: Admin access to Dell R710, EqualLogic, and other devices for maintenance  
- **LLM → Hypervisors & SOC**: Dynamic orchestration, VLAN reassignment, and automated alerts

---

## 🧠 LLM-Driven Dynamic Orchestration

- Real-time VLAN shifting at millisecond scale for threat containment  
- Activation / deactivation of honeypots and tar pits based on detected events  
- Automated isolation of compromised VMs  
- Adaptive traffic management without human intervention  

---

## 🔒 Zero-Trust Principles

- Network segmentation with strict ACLs per zone  
- Monitoring and logging at every ingress/egress point  
- LLM agent enforces policy-driven changes dynamically  
- Guests and lab experiments strictly isolated from core and management zones  

---

## 📌 Visualization

Use the included **Mermaid diagram** (`/assets/diagram.svg`) to see:

- Physical rack layout  
- VLAN-to-VM mapping  
- Trust zones and traffic flows  
- LLM orchestration paths  

This topology allows SOC_Replay to operate **like an enterprise lab**, enabling secure, repeatable experimentation while providing rich observability and automation.
