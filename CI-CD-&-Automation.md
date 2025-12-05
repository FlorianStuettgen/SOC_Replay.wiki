# EvoSec-Lab CI/CD & Automation

---

## ⚙️ Overview

EvoSec-Lab employs a **fully automated, infrastructure-as-code (IaC) driven environment** to streamline deployment, orchestration, and management. The automation layer is tightly integrated with the **LLM agent**, enabling dynamic, real-time responses across the lab.

---

## 🧩 Automation Architecture

| Component | Role | Notes |
|-----------|------|------|
| **LLM Agent** | Real-time orchestration | Reads logs, triggers VLAN shifts, activates/deactivates honeypots and tar pits |
| **Ansible** | Configuration management | Automates VM setup, software installation, and network configuration |
| **Terraform** | Infrastructure provisioning | Declarative management of virtualized resources and networking |
| **GitHub Actions / CI Pipelines** | Continuous deployment | Automates lab updates, VM provisioning, and service orchestration |
| **Cron / Scheduler VMs** | Routine tasks | Handles backups, snapshot rotations, and scheduled tests |
| **Prometheus + Grafana** | Observability & alerting | Metrics-driven triggers feed into the LLM orchestration plane |

---

## 🚀 Deployment Workflow

1. **Code & IaC Changes**  
   - Changes pushed to Git repository trigger CI/CD pipelines.
2. **Build & Validation**  
   - VMs and containers are provisioned using Ansible and Terraform.  
   - Linting, validation, and configuration checks executed automatically.
3. **Dynamic Orchestration**  
   - LLM agent monitors logs and metrics.  
   - VLAN shifts or honeypot activations triggered if anomalies detected.
4. **Monitoring & Feedback**  
   - Prometheus/Grafana dashboards display real-time health metrics.  
   - Alerts and logs are fed into SOC for analysis.

---

## 🔄 Continuous Integration / Continuous Deployment

- **CI Pipeline**:
  - Lints IaC templates  
  - Validates VM/container configurations  
  - Runs automated test scenarios  
- **CD Pipeline**:
  - Applies configuration changes to Qubes OS & Proxmox VMs  
  - Deploys or updates lab applications  
  - Orchestrates VLAN and security zone updates dynamically

---

## 🧠 LLM-Driven Automation

- **Dynamic VLAN Reassignment**: Moves VMs between zones at millisecond scale.  
- **Honeypot & Tar Pit Control**: Automatic activation based on detected threats.  
- **Real-Time Remediation**: Adjusts firewall rules or isolates compromised nodes.  
- **Policy Enforcement**: Ensures compliance with zero-trust and lab segmentation rules.

---

## 📋 Benefits

- **Speed & Repeatability**: Infrastructure and VMs deployed consistently in minutes.  
- **Security & Containment**: Automated responses reduce human error and reaction time.  
- **Observability & Feedback**: Metrics-driven actions provide visibility into system state.  
- **Portfolio-Grade Showcase**: Demonstrates cutting-edge lab automation practices for prospective employers or collaborators.

---

## 💡 Notes

- Pipelines are **modular** to support experimentation and future expansion.  
- IaC scripts are version-controlled and documented for reproducibility.  
- LLM integration allows **adaptive, AI-driven orchestration** beyond standard static automation.
