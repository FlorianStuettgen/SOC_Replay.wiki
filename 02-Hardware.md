# 02 - Hardware

SOC_Replay uses repurposed enterprise hardware to create a realistic lab environment for virtualization, storage, network segmentation, firewall policy testing, and SOC-style monitoring.

## Physical Inventory

| Component | Role | Notes |
| --- | --- | --- |
| Dell PowerEdge R710 | Compute / hypervisor host | Hosts virtual lab workloads and supports snapshot-based testing patterns |
| EqualLogic FS7610 storage with Avid chassis | Storage | Provides shared storage concepts for VM images, backups, and iSCSI-style workflows |
| Dell X1052P switch | Core switching | Provides VLAN segmentation, trunking, and lab routing/switching experiments |
| Cisco ASA 5510 / 5515-X | Firewall | Supports classic firewall, NAT, VPN, ACL, logging, and policy testing |
| SonicWall SRA 4200 | Firewall / security appliance | Used for remote access, DPI-oriented experiments, and comparative policy workflows |
| OpenGear CM4148 | Out-of-band management | Provides serial management and remote recovery access for infrastructure |
| KVM console | Local management | Gives direct access for maintenance and recovery workflows |
| Panasonic Toughbook | SOC console | Runs or supports monitoring workflows such as SELKS and Suricata analysis |
| Patch panels and labeled cabling | Physical organization | Keeps management, core, lab, and monitoring links auditable |

## Virtual Inventory

| Workload type | Zone | Purpose |
| --- | --- | --- |
| Lab service VMs | Lab | Application testing, workload simulation, and service validation |
| Honeypot VMs | Honeypot | Controlled adversary interaction and behavior capture |
| Tar pit VMs | Honeypot / isolation | Slow suspicious traffic and increase observation time |
| Monitoring nodes | SOC / management | Log aggregation, IDS review, dashboards, and packet analysis |
| Automation nodes | Lab / management | Configuration management, orchestration, and scheduled tasks |
| Optional container hosts | Lab | Lightweight service and microservice experiments |

## Rack and Cabling Guidance

- Label both ends of every cable with source, destination, VLAN purpose, and date changed.
- Keep management and out-of-band cabling visually distinct from lab and experiment cabling.
- Document switch port assignments whenever VLANs or trunks change.
- Keep unused ports disabled where possible.
- Store before/after photos when doing major rack or cabling work.

## Power, Backup, and Recovery

- Use monitored or clearly labeled power distribution where available.
- Keep firewall, switch, and storage configuration backups after every major change.
- Snapshot VMs before experiments that may alter routing, firewall policies, or host state.
- Confirm out-of-band access before performing risky network changes.
- Keep a known-good recovery path for the SOC console and management network.

## Maintenance Checklist

| Interval | Checks |
| --- | --- |
| Before experiments | Confirm snapshots, logging, time sync, and management access |
| Weekly | Review storage capacity, hardware alerts, backup status, and cabling changes |
| Monthly | Export firewall and switch configs, review firmware status, and refresh diagrams |
| After incidents | Preserve logs, export affected configs, record timeline, and document remediation |

## Related Assets

- [Repository photos](https://github.com/FlorianStuettgen/SOC_Replay/tree/main/assets/photos)
- [Architecture diagrams](https://github.com/FlorianStuettgen/SOC_Replay/tree/main/assets/diagrams)
- [Firewall policy reference](12-Firewall-Policy-Reference)
