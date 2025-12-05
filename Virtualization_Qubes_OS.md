# Virtualization & Qubes OS Integration

---

## **Overview**
This page details how the lab’s compute layer is orchestrated using **Qubes OS** on the Dell R710 and **Proxmox VE** on the EqualLogic storage cluster. It highlights trust boundaries, AppVM responsibilities, and dynamic orchestration driven by the LLM plane.

---

## **Qubes OS VM Layer**

| VM / VLAN       | Zone         | Purpose / Workload                                        | State           |
|-----------------|-------------|----------------------------------------------------------|----------------|
| VM1 (App)       | Lab Zone    | General application hosting, experimental services      | Running        |
| VM2 (App)       | Lab Zone    | Additional app workloads, service redundancy            | Running        |
| Honeypot        | Honeypot    | Attract malicious traffic for monitoring and analysis   | Armed          |
| Tar Pit         | Honeypot    | Slow attacker interaction simulation                     | Armed          |

- **Isolation**: Each VM resides in its own AppVM, ensuring **strong security separation**.
- **Dynamic VLAN Assignment**: LLM-triggered orchestration can **reassign VMs to different VLANs** on millisecond timescales based on IDS/IPS logs.

---

## **Proxmox Storage Layer**

- Hosts storage-intensive containers and VMs.
- Provides **redundant iSCSI/NFS storage** to AppVMs on Qubes OS.
- Supports orchestration scripts that allow rapid deployment and migration of workloads.

---

## **Trust Zones & Network Flows**

<div align="center">
  <img src="/assets/photos/diagram.svg" alt="Trust Zones & Flows" width="100%"/>
</div>

| Trust Zone      | Color        | Purpose                                      |
|-----------------|-------------|---------------------------------------------|
| Management      | 🔵 Blue     | Administrative VMs, control plane           |
| Core            | 🟢 Green    | Main workloads, Qubes R710 & Proxmox nodes |
| Lab             | 🟠 Orange   | Experimental AppVMs                          |
| DMZ             | 🟡 Yellow   | Controlled exposure to testing VMs          |
| Honeypots       | 🔴 Red      | Attack simulation & IDS validation          |
| Guest           | ⚫ Black    | Untrusted or external workloads             |

---

## **LLM-Driven Automation**

- **Real-time Log Analysis**: IDS/IPS logs and traffic patterns are interpreted in milliseconds.  
- **Dynamic Orchestration**: VLAN assignments, VM activation, and honeypot deployment are automated based on threat detection.  
- **Observability Feedback**: SOC node receives monitoring alerts and updates the LLM plane, closing the automation loop.

---

## **Diagram Legend**

- **Solid Arrows** → Standard data or management flows.  
- **Dashed Arrows** → Dynamic or LLM-triggered flows.  
- **Colors** → Trust zones (as described above).  

---

## **Next Steps**

1. Build the **Network & OOB Management** page detailing core switch, firewall, and out-of-band access.  
2. Follow with **Security & SOC Node** for IDS/IPS flows and monitoring operations.  
3. Integrate all pages with cross-links for seamless Wiki navigation.
