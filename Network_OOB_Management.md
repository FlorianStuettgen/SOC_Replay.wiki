# Network & Out-of-Band (OOB) Management

---

## **Overview**
This page details the lab’s **network topology**, VLAN segmentation, firewall setup, and out-of-band (OOB) access. It highlights how traffic flows between VMs, trust zones, and security appliances, ensuring operational visibility and control.

---

## **Core Network Components**

| Component        | Model / Specs                             | Purpose & Description                                      | Status          |
|-----------------|-------------------------------------------|------------------------------------------------------------|----------------|
| Core Switch      | Dell X1052P — 52-port, VLAN-capable       | Centralized Layer 2 switching for all lab VLANs, PoE support | 🟢 Active       |
| Firewalls        | Cisco ASA + SonicWall                     | Multi-zone perimeter security, VPN termination, IDS/IPS feeds | 🟡 Active       |
| Patch Panels     | 24/48-port structured cabling             | Organized cabling for redundancy and isolation             | 🟢 Fully Installed |
| Out-of-Band Mgmt | OpenGear CM4148 + Rack KVM                | Remote access to all rack devices, serial console switching | 🟢 Always Accessible |

---

## **VLAN Architecture & Trust Zones**

| VLAN             | Trust Zone       | Purpose / Workload                                        |
|-----------------|-----------------|----------------------------------------------------------|
| VLAN 10          | Lab Zone        | Application VMs (Qubes OS)                               |
| VLAN 20          | Honeypot Zone   | Honeypot AppVMs                                         |
| VLAN 30          | Honeypot Zone   | Tar Pit AppVMs                                          |
| Management VLAN  | Management Zone | R710 Hypervisor, OOB devices                             |
| Core VLAN        | Core Zone       | EqualLogic, CoreSwitch                                    |
| DMZ VLAN         | DMZ Zone        | External testing & controlled exposure                  |
| Guest VLAN       | Guest Zone      | Untrusted / experimental systems                         |

- VLANs are enforced at the Core Switch and dynamically reassigned by the **LLM orchestration plane** based on IDS/IPS triggers.

---

## **Out-of-Band Management (OOB)**

- **OpenGear CM4148 + KVM** provides **remote console access** to all rack devices.  
- Ensures **operational continuity** during network failures.  
- Integrated with SaltStack and LLM automation to **trigger remote reboots or configuration updates** on demand.

---

## **Traffic & Flow Overview**

<div align="center">
  <img src="/assets/photos/flow-diagram.svg" alt="Network Traffic Flows" width="100%"/>
</div>

**Legend:**
- **Solid Arrows** → Normal network traffic flows.  
- **Dashed Arrows** → LLM-triggered or dynamic flows.  
- **Colors** → Trust zones as defined above.  
- **Animation** → Optional to show active flow and orchestration events.

**Example Flows:**
1. AppVM → Core Switch → Firewall → External DMZ.  
2. Honeypot/Tar Pit → SOC node (SELKS + Suricata).  
3. LLM Orchestration → R710 / AppVMs for VLAN reassignment.  
4. OOB → Any device → Configuration / Recovery commands.

---

## **Best Practices & Operational Notes**

- All network devices are **fully documented and mapped** in the lab topology diagram.  
- VLANs are **segmented by trust** to minimize risk exposure.  
- Out-of-Band management ensures **fail-safe access**, even if primary network fails.  
- LLM automation dynamically adapts VLANs and security policies **in real-time**, based on traffic analysis and IDS/IPS alerts.

---

## **Next Steps**

1. Create the **Security & SOC Node** page for monitoring, IDS/IPS, and log analytics.  
2. Integrate **Mermaid or SVG diagrams** to visualize flows and trust boundaries for easier comprehension.  
3. Cross-link to **Virtualization_Qubes_OS** and **Home** pages for seamless Wiki navigation.
