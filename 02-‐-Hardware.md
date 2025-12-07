# SOC_Replay Hardware Inventory

---

## 🏢 Physical Rack Components

SOC_Replay leverages enterprise-grade hardware for reliability, performance, and reproducibility.

| Device | Role | Key Specs | Notes |
|--------|------|-----------|-------|
| 💻 **Dell R710** | Hypervisor Host | Dual Intel Xeon, 96–128GB RAM, RAID-enabled local storage | Hosts Qubes OS and virtualized lab workloads |
| 💾 **Dual EqualLogic FS7610 + Avid Chassis** | Storage Array | iSCSI targets, multi-LUN, high IOPS | Integrated with Proxmox VE; provides VM storage and backups |
| 🔀 **Dell X1052P Core Switch** | Core Networking | 48-port Gigabit, Layer 2/3, PoE | Handles VLANs, routing, and segmentation |
| 🛡️ **Cisco ASA + SonicWall** | Firewall / Perimeter | Stateful firewall, VPN support | ASA for classic policy enforcement, SonicWall for DPI experiments |
| 🖧 **OpenGear CM4148 + KVM** | Out-of-Band Management | Serial-over-LAN, remote KVM | Remote console access to servers and storage |
| 👁️ **Panasonic Toughbook (SOC)** | IDS / SOC Console | SELKS OS, Suricata IDS/IPS | Monitors and aggregates alerts from the lab environment |

---

## 🖥️ Virtual Machines (Hosted on Dell R710)

| VM Name | Role | VLAN / Zone | State | Notes |
|---------|------|------------|-------|------|
| VM1 | Application / Service Host | VLAN 10 / Lab | Running | Typical lab workload, HTTP/SSH apps |
| VM2 | Application / Service Host | VLAN 10 / Lab | Running | Redundant or separate service for testing |
| Honeypot | Low-interaction attacker trap | VLAN 20 / Honeypot | Armed | Collects attack traffic for analysis |
| Tar Pit | Attacker slowdown environment | VLAN 30 / Honeypot | Armed | Slows malicious traffic for monitoring |
| LLM Agent | Orchestration & Automation | VLAN 10 / Lab | Active | Triggers VLAN shifts, honeypot activation, alerting |

---

## 🔧 Additional Infrastructure

- **Cabling & Rack Layout**  
  - Labeled front/back patch panels (Iwillink 24-Port RJ45)  
  - Short Cat5e patch cables for minimal latency and organized cabling  

- **Power & Cooling**  
  - Redundant PDUs with monitoring  
  - Rack-mounted fans and airflow management  

- **Backup & Redundancy**  
  - Storage snapshots and replication  
  - Off-site backup for critical VM images  

---

## ✅ Notes

- All devices are documented with serial numbers and firmware versions in `/wiki-assets/hardware-list.csv`  
- Hardware selection prioritizes reliability, enterprise features, and compatibility with Qubes OS and Proxmox VE  
- This inventory ensures reproducibility and serves as a reference for lab expansion or replication
