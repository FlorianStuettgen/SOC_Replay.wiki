# Security & SOC Node

---

## **Overview**
This page details the lab’s **Security Operations Center (SOC) node**, honeypot deployments, intrusion detection/prevention, and dynamic automation. It emphasizes how the lab identifies, analyzes, and reacts to threats in real time.

---

## **SOC Node Details**

| Component         | Model / Specs                        | Purpose & Description                                  | Status             |
|------------------|--------------------------------------|--------------------------------------------------------|------------------|
| SOC Node          | Panasonic Toughbook                   | Runs SELKS + Suricata for real-time monitoring and packet capture | 🟧 Active Monitoring |
| IDS/IPS           | Suricata + SELKS                      | Deep packet inspection, anomaly detection, logging     | 🟧 Active |
| Log Analysis      | ELK Stack                             | Aggregates network logs, provides dashboards and alerts | 🟧 Live |
| LLM Agent         | QubesOS VM / Python orchestration     | Analyzes logs, interprets IDS data, triggers VLAN changes or honeypot actions | 🟪 Active Orchestration |
| Honeypot Nodes    | QubesOS AppVMs                        | Simulate vulnerable systems to attract adversaries    | 🟧 Armed |
| Tar Pit Nodes     | QubesOS AppVMs                        | Slows down attackers, collects attack intelligence    | 🟧 Armed |

---

## **Honeypots & Tar Pits**

- **Honeypot AppVMs**  
  - Purpose: Trap attackers, generate IDS alerts, gather behavioral intelligence.  
  - State: Armed, dynamically activated/deactivated via LLM.

- **Tar Pit AppVMs**  
  - Purpose: Delay attacker progression, collect attack patterns, reduce risk to core workloads.  
  - State: Armed, controlled by orchestration plane.

- **Dynamic Activation:**  
  - LLM interprets IDS logs and orchestrates honeypot/tar pit activation in **ms-scale**.  
  - Responses include VLAN reassignment, AppVM state changes, and alert escalation.

---

## **Traffic Flow & Event Monitoring**

<div align="center">
  <img src="/assets/photos/soc-flow-diagram.svg" alt="SOC Traffic & Flows" width="100%"/>
</div>

**Key Flows:**
1. AppVM traffic → Core Switch → SOC for DPI and anomaly detection.  
2. Honeypot/Tar Pit → SOC node → LLM orchestration for threat response.  
3. SOC logs → R710 / LLM → Dynamic VLAN and AppVM adjustments.  
4. Alerts and dashboards → Admin via SOC console.

**Legend:**
- **Solid Arrows** → Standard traffic.  
- **Dashed Arrows** → LLM-triggered or dynamic security flows.  
- **Color Coding** → Trust zones (Management, Core, Lab, Honeypot).  
- **Animations** → Optional to visualize real-time traffic, detection, and response.

---

## **LLM Orchestration Plane**

- Analyzes **SELKS + Suricata logs** in real-time.  
- Decides on:
  - VLAN reassignment for AppVMs.  
  - Activation/deactivation of honeypots or tar pits.  
  - Automated firewall adjustments or alert escalations.  
- Integrates tightly with **Qubes OS VM network** and **Proxmox storage VMs** to maintain isolation and security.

---

## **Best Practices & Operational Notes**

- Always **segregate honeypots/tar pits** from critical workloads.  
- Regularly review IDS rules and SELKS alerts to ensure **relevance**.  
- Use **LLM orchestration logs** for post-event auditing.  
- Maintain **redundant SOC access** via Out-of-Band Management (OpenGear/KVM).

---

## **Next Steps**

1. Create the **Virtualization & Qubes OS Integration** page to document VM isolation, trust zones, and orchestration.  
2. Ensure diagrams are kept **up-to-date** as topology or orchestration logic evolves.  
3. Cross-link with **Network & OOB Management** and **Home** pages for seamless Wiki navigation.
