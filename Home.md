# Wiki Page: Home

# EvoSec-Lab Wiki Home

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
> EvoSec-Lab is engineered with **enterprise-grade precision**. Every component, workflow, and automation process is fully documented.  
> Sensitive credentials and full network details are **sanitized** to ensure operational security.

---

## **Welcome**

EvoSec-Lab is a **fully isolated, production-grade lab environment** designed to simulate real-world enterprise networks, storage, and security operations. It integrates:

- Enterprise hardware and storage systems  
- Multi-hypervisor compute and orchestration  
- Full network segmentation and VLAN architecture  
- Security operations, SOC monitoring, and IDS/IPS testing  
- Automation with SaltStack and LLM-driven orchestration

The lab is **100% solo-operated**, demonstrating complete ownership of end-to-end infrastructure, from hardware integration to software deployment, network configuration, and operational automation.

---

## **Visual Overview**

```mermaid
flowchart LR
    Rack[Enterprise Rack] --> Compute[Compute Nodes]
    Rack --> Storage[Storage Cluster]
    Rack --> Network[Core & Perimeter Network]
    Rack --> SOC[SOC Node & Monitoring]
    Compute --> VM[Virtual Workloads & Honeypots]
    Storage --> VM
    Network --> VM
