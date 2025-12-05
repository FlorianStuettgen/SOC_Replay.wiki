# EvoSec-Lab Appendix

---

## 📚 Overview

The Appendix provides **supporting documentation, references, and supplementary information** for EvoSec-Lab. It includes hardware details, software versions, configuration notes, and external references to aid reproducibility and portfolio presentation.

---

## 🏷️ Hardware Reference

| Device | Model / Specs | Notes |
|--------|---------------|-------|
| Dell R710 | Dual Intel Xeon, 96–128GB RAM, RAID | Hypervisor host for lab VMs |
| EqualLogic FS7610 + Avid Chassis | iSCSI storage array | Proxmox VE-managed LUNs |
| Dell X1052P | 48-port Gigabit L2/L3 switch | VLAN segmentation and trunking |
| Cisco ASA | Firewall | Perimeter security and IDS feed |
| SonicWall | Firewall / DPI | Deep packet inspection and policy enforcement |
| OpenGear CM4148 + KVM | Out-of-band management | Serial-over-LAN and remote console access |
| Panasonic Toughbook (SOC) | SELKS + Suricata | Monitoring and log aggregation |

---

## 🖥️ Software Versions

| Software | Version | Notes |
|----------|--------|------|
| Qubes OS | 4.2 | Hypervisor for secure VM compartmentalization |
| Proxmox VE | 8.x | Virtualization and storage orchestration |
| SELKS | 8.x | Security monitoring console |
| Suricata IDS/IPS | 7.x | Real-time threat detection |
| Ansible | 8.x | Configuration management & automation |
| Terraform | 1.x | Infrastructure provisioning |
| Docker / Podman | Latest | Container experimentation |
| Prometheus | 2.x | Metrics collection |
| Grafana | 10.x | Dashboards & alerting |
| ELK Stack | 8.x | Centralized log aggregation |

---

## 📄 Configuration Notes

- **VLAN Assignments**: Documented in `/wiki-assets/vlan-map.csv`  
- **Trust Zone Colors**: Blue (Management), Green (Core), Yellow (DMZ), Orange (Lab), Red (Honeypot), Black (Guest)  
- **Dynamic VLAN Orchestration**: Controlled via LLM agent using real-time metrics  
- **Patch & Backup Schedule**: Maintained via CI/CD pipelines and scheduled snapshots  

---

## 📦 Assets & Resources

- **Diagrams**: `/assets/diagram.svg` (architecture and topology)  
- **Scripts**: `/wiki-assets/automation-scripts/` (Ansible, Terraform, IaC)  
- **Logs & Metrics**: `/wiki-assets/logs/` (historical telemetry and IDS logs)  
- **Hardware Inventory**: `/wiki-assets/hardware-list.csv`  
- **VLAN Map**: `/wiki-assets/vlan-map.csv`  

---

## 🔗 References

1. [Qubes OS Documentation](https://www.qubes-os.org/doc/)  
2. [Proxmox VE Administration Guide](https://pve.proxmox.com/pve-docs/)  
3. [SELKS Project](https://www.stamus-networks.com/open-source/selks/)  
4. [Suricata IDS/IPS](https://suricata.io/)  
5. [Ansible Documentation](https://docs.ansible.com/)  
6. [Terraform Documentation](https://www.terraform.io/docs/)  
7. [Mermaid Live Editor](https://mermaid.live/)  

---

## ✅ Notes

- This appendix is intended as a **comprehensive reference** for anyone replicating or reviewing EvoSec-Lab.  
- All assets, scripts, and documentation are version-controlled and organized for **easy portfolio presentation**.  
- Updates to hardware, software, or
