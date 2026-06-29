# 03 - Software Stack

SOC_Replay combines security-focused virtualization, firewall platforms, monitoring tools, and automation patterns. The repository currently documents the target architecture and provides supporting policy examples; future automation should be promoted gradually through tested runbooks and version-controlled playbooks.

## Stack Overview

| Layer | Tools / platforms | Purpose |
| --- | --- | --- |
| Virtualization | Qubes OS, Proxmox VE, KVM/libvirt concepts | Isolated workloads, snapshots, VM lifecycle management |
| Operating systems | Debian, Ubuntu LTS, Fedora templates, SELKS | Stable service hosts, lab VMs, SOC monitoring |
| Network security | Cisco ASA, SonicWall, pfSense concepts, Open vSwitch | Segmentation, NAT, VPN, ACLs, packet inspection |
| Monitoring | SELKS, Suricata, Prometheus, Grafana, ELK, Nagios/Zabbix concepts | IDS/IPS, metrics, logs, dashboards, uptime checks |
| Automation | Ansible, Terraform, GitHub Actions, scheduled jobs | Repeatable provisioning, validation, deployment, and recovery |
| Analysis | Wireshark, tshark, dashboards, exported logs | Packet review, timeline reconstruction, research evidence |

## Virtualization

Qubes OS and Proxmox-oriented workflows give the lab two useful patterns:

- Security compartmentalization for isolated workloads and administrative tasks.
- Infrastructure-style VM management for snapshots, templates, storage, and recovery.

Recommended wiki practice:

- Document VM purpose, owner, zone, source template, and snapshot baseline.
- Record when a VM can safely be destroyed or reverted.
- Keep experiment VMs separate from management and monitoring systems.
- Avoid giving experimental workloads direct access to storage, firewall admin, or out-of-band management paths.

## Operating Systems

| System | Lab role | Documentation expectation |
| --- | --- | --- |
| Qubes templates | Base images for compartmentalized workloads | Track template source and update cadence |
| Debian / Ubuntu LTS | Common server workloads | Document installed services and exposed ports |
| Fedora templates | Desktop or application testing | Document purpose and trust level |
| SELKS | IDS/SOC monitoring | Track ruleset, log paths, and dashboard exports |

## Network and Security Services

SOC_Replay uses hardware and software controls together:

- Cisco ASA and SonicWall policy examples for firewall, NAT, VPN, IDS/IPS, and logging workflows.
- VLAN-aware switching for trust zone separation.
- Optional virtual routing or firewall nodes for experiments that should not alter the physical perimeter.
- Packet capture tooling for validating whether traffic is flowing only where intended.

See [Firewall Policy Reference](12-Firewall-Policy-Reference) for the detailed repository docs.

## Monitoring and Observability

The monitoring stack should answer four questions:

1. What happened?
2. Where did it happen?
3. Which zone or asset was affected?
4. What changed before, during, and after the event?

Expected telemetry sources:

- Firewall logs and ACL hits.
- IDS/IPS alerts.
- VM host metrics.
- Switch, storage, and management device health.
- Honeypot and tar pit interaction logs.
- Automation and change-control events.

## Automation Maturity

The repository currently has documentation and placeholder guidance for infrastructure scripts and playbooks. Treat automation in maturity levels:

| Level | Description | Promotion requirement |
| --- | --- | --- |
| Documented | Manual steps are captured in the wiki or `docs/infra` | Peer review and dry run |
| Scripted | A repeatable script exists with placeholders and no secrets | Test in an isolated VLAN |
| Playbooked | Ansible/Terraform-style workflow exists | Idempotency check and rollback plan |
| Pipeline-gated | CI validates syntax and policy before deployment | Logs, approvals, and recovery evidence |
| Event-driven | Telemetry can trigger controlled response actions | Strict guardrails and manual override |

## Secrets and Sensitive Data

Do not commit:

- Real passwords, tokens, API keys, SNMP communities, or VPN pre-shared keys.
- Public IPs tied to live infrastructure.
- Private topology details that would expose management access.
- Raw packet captures containing sensitive third-party data.

Use placeholders in public examples and store secrets in an appropriate vault or excluded local configuration.

## Related Pages

- [CI/CD and Automation](05-CI-CD-Automation)
- [Monitoring and Telemetry](06-Monitoring-Telemetry)
- [Operations Runbook](11-Operations-Runbook)
