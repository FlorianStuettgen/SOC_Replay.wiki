# 01 - Architecture

SOC_Replay is a cybersecurity research lab designed to emulate enterprise security operations in a controlled, observable, and repeatable environment. It brings together segmented networks, virtual workloads, honeypots, tar pits, IDS/IPS monitoring, firewall policy controls, and automation patterns for safe experimentation.

## Problem Statement

Many lab environments are useful for learning individual tools, but they often fall short when the goal is realistic security research. Common gaps include:

- Static networks that do not reflect changing enterprise conditions.
- Limited telemetry that makes experiments hard to reproduce.
- Manual setup and response steps that slow down testing.
- Weak separation between management, lab, decoy, and externally exposed systems.
- Documentation that describes components but does not explain how to operate the lab safely.

SOC_Replay addresses those gaps by treating the lab as an integrated system rather than a loose collection of devices.

## Architecture Pillars

| Pillar | Purpose | Result |
| --- | --- | --- |
| Modular trust zones | Separate management, core, DMZ, lab, guest, and honeypot activity | Reduced lateral movement and cleaner experiment boundaries |
| Dynamic orchestration | Use policy-driven automation to provision, isolate, and recover workloads | Faster setup, repeatable experiments, and safer response patterns |
| Layered monitoring | Collect telemetry from hosts, network devices, firewalls, IDS/IPS, and workloads | Better evidence for research, troubleshooting, and demos |
| Documented controls | Keep policies, runbooks, and reference material in version control | Easier review, change tracking, and handoff |

```mermaid
graph TD
    A["Research Goal"] --> B["Experiment Plan"]
    B --> C["Provision Lab Workloads"]
    C --> D["Apply Network and Firewall Controls"]
    D --> E["Collect Telemetry"]
    E --> F["Analyze Results"]
    F --> G["Update Rules, Docs, and Playbooks"]
    G --> B
```

## Trust Zone Model

SOC_Replay uses trust zones to define what each part of the environment is allowed to do. The zones are enforced through VLANs, firewall rules, host access controls, and monitoring boundaries.

| Zone | Role | Typical controls |
| --- | --- | --- |
| Management | Administration and out-of-band access | MFA where available, limited source networks, SSH/HTTPS only |
| Core | Switching, routing, storage, and critical services | Restricted access, change control, configuration backups |
| DMZ | Externally reachable or semi-trusted services | Tight ingress/egress rules, IDS visibility, limited trust |
| Lab | Test workloads, applications, and simulations | Snapshotting, scoped access, telemetry collection |
| Honeypot | Decoy services and attacker interaction | Full isolation, packet capture, central logging |
| Guest | Temporary or low-trust access | Minimal privileges and no access to core or management systems |

## Physical Layer

The physical layer provides the enterprise-like substrate for the lab:

- Dell R710 compute host for virtualized workloads.
- EqualLogic storage for shared VM and backup storage concepts.
- Dell X1052P switching for VLAN segmentation.
- Cisco ASA and SonicWall firewalls for policy enforcement and security experiments.
- OpenGear and KVM access for out-of-band management.
- Panasonic Toughbook SOC console running SELKS/Suricata-style monitoring workflows.

See [02 - Hardware](02-Hardware) for the inventory view.

## Virtual Layer

The virtual layer creates repeatable lab environments on top of the physical infrastructure:

- Lab VMs for services, applications, and attack/defense simulations.
- Honeypot VMs for controlled adversary interaction.
- Tar pit VMs for slowing and observing malicious traffic.
- Optional containerized services for lightweight experiments.
- Automation and monitoring nodes for orchestration, telemetry collection, and response.

## Control Plane

The control plane is the set of tools and workflows used to change the lab safely:

- Version-controlled documentation and policy examples.
- Infrastructure-as-code patterns for future provisioning work.
- GitHub-based documentation and review workflow.
- CI/CD concepts for validating configuration and playbook changes.
- Event-driven response patterns for isolation, alerting, and recovery.

The current repository includes documentation and conceptual placeholders for scripts and playbooks. Any production-ready automation should be tested in an isolated lab segment before it is allowed to change firewall, VLAN, or hypervisor state.

## Monitoring Plane

The monitoring plane provides the evidence layer for the whole lab:

- Firewall logs and rule hits.
- IDS/IPS alerts from Suricata/SELKS-style tooling.
- Host and VM resource metrics.
- Network flow and packet capture data.
- Honeypot and tar pit interaction logs.
- Change logs for policy and configuration updates.

Monitoring is not only for alerting. It is also how SOC_Replay turns an experiment into repeatable research.

## Design Principles

- Default to segmentation and least privilege.
- Keep management paths separate from experiment paths.
- Capture enough telemetry to reproduce findings.
- Treat every change as reversible through backups, snapshots, or documented rollback steps.
- Keep real secrets, public IP addresses, credentials, and sensitive topology details out of public documentation.
- Prefer clear runbooks over one-off manual changes.

## Related Pages

- [Network Topology](04-Network-Topology)
- [Security Model](07-Security-Model)
- [Operations Runbook](11-Operations-Runbook)
- [Experiment Lifecycle](13-Experiment-Lifecycle)
