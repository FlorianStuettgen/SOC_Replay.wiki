# EvoSec-Lab Wiki  
Advanced Homelab, Infrastructure, and Security Engineering Portfolio

<div align="center">
  <img src="/assets/photos/test2.jpeg" alt="Enterprise Rack Configuration" width="90%" style="border-radius: 12px; box-shadow: 0 6px 20px rgba(0,0,0,0.25);" />
</div>

---

## 🚀 Overview
Welcome to the **EvoSec-Lab** wiki — a fully documented, production-grade homelab and security engineering environment designed as a **portfolio showpiece**.

This wiki captures the architecture, configuration, automation, monitoring stack, security tooling, and engineering practices behind the lab.  
Its purpose is to provide:
- A high-fidelity reference for the full environment  
- A technical deep-dive for recruiters, engineers, and auditors  
- Documentation for reproducibility and continuous improvement  

---

## 🧩 What This Lab Demonstrates
This environment showcases competency across several domains:

### **Infrastructure Engineering**
- Proxmox VE cluster configuration  
- High-availability compute and storage  
- Router, switch, and VLAN architecture  
- Bastion access patterns  

### **Systems & Automation**
- Linux server provisioning and hardening  
- IaC patterns and GitOps workflows  
- Container orchestration & service composition  
- Backup and snapshot strategies  

### **Security Engineering**
- Network segmentation & zero-trust principles  
- Threat modeling of the lab environment  
- SIEM, logging, and telemetry integration  
- Identity, secrets, and privileged access patterns  

---

## 🏗️ Architectural Highlights
- **2-node Proxmox cluster** with dedicated management VLAN  
- Enterprise-grade rack with UPS, PDUs, and structured cabling  
- **Full network segmentation** with clear trust boundaries  
- Core, distribution, and access switching layout  
- Central authentication, monitoring, and backup services  

See:  
👉 [[Architecture Overview]]  
👉 [[Network Topology]]  
👉 [[Rack & Hardware Inventory]]

---

## 🔒 Security Stack
- Sysmon-for-Linux telemetry  
- Zeek / Suricata / Elastic ingestion  
- Hardened SSH access flows  
- Secrets management and vaulting approach  

See:  
👉 [[Security Architecture]]  
👉 [[Monitoring & Observability]]  
👉 [[Incident Response Playbooks]]

---

## 🛠️ Services & Applications
The lab hosts a number of production-style services, including:
- Reverse proxy & ingress  
- Containers & micro-services  
- Internal developer services  
- Data storage and archival systems  

See:  
👉 [[Services Overview]]  
👉 [[Automation & Infrastructure-as-Code]]  

---

## 📘 Documentation Index
| Category | Page |
|---------|------|
| **Architecture** | [[Architecture Overview]] · [[Network Topology]] · [[Rack & Hardware Inventory]] |
| **Security** | [[Security Architecture]] · [[Monitoring & Observability]] · [[IR Playbooks]] |
| **Systems** | [[Proxmox Cluster]] · [[Linux Servers]] · [[Automation & IaC]] |
| **Services** | [[Services Overview]] · [[Internal Applications]] |
| **Operations** | [[Backup Strategy]] · [[Maintenance Procedures]] |

---

## 📎 About This Repository
This lab is structured as a **professional showcase**, combining:
- Hands-on systems engineering  
- Practical security design  
- Real-world automation  
- Continuous documentation  

Everything in this wiki reflects **real configurations**, decisions, and engineering trade-offs.

---

## 📫 Contact
If you want to collaborate, discuss design, or ask technical questions:  
**LinkedIn:** *(Your LinkedIn URL)*  
**GitHub:** (this repo)

---

