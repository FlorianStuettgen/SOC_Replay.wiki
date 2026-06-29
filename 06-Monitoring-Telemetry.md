# 06 - Monitoring and Telemetry

Monitoring is the evidence layer of SOC_Replay. Every experiment, response action, and topology change should leave enough telemetry to explain what happened and to reproduce the outcome.

## Monitoring Objectives

- Detect suspicious activity across lab, DMZ, honeypot, and guest zones.
- Confirm that segmentation and firewall policies behave as intended.
- Capture baseline performance before experiments.
- Preserve event timelines for analysis and demos.
- Feed automation only with trustworthy, bounded signals.

## Telemetry Sources

| Source | Examples | Primary use |
| --- | --- | --- |
| Firewalls | ACL hits, NAT events, VPN logs, denied traffic | Policy validation and perimeter visibility |
| IDS/IPS | Suricata alerts, SELKS dashboards, rule matches | Threat detection and packet-level investigation |
| Switches | Port status, VLAN changes, trunk state, errors | Network health and segmentation validation |
| Hypervisors | VM lifecycle, CPU, memory, storage, snapshots | Capacity tracking and recovery evidence |
| Workloads | Syslog, application logs, service status | Experiment results and troubleshooting |
| Honeypots | Connections, commands, payload metadata | Adversary behavior research |
| Automation | Trigger, action, target, operator, result | Change traceability and safety review |

## Data Flow

```mermaid
graph LR
    FW["Firewalls"] --> SIEM["Log aggregation / SIEM"]
    IDS["IDS / IPS"] --> SIEM
    VM["VMs and services"] --> SIEM
    SW["Switch and storage"] --> Metrics["Metrics store"]
    Metrics --> Grafana["Dashboards"]
    SIEM --> Review["SOC review"]
    Review --> Docs["Experiment notes"]
```

## Baselines

Before a major experiment, capture:

- Expected active VMs and services.
- Current firewall and switch configuration export.
- Current IDS ruleset or ruleset version.
- Dashboard snapshot for CPU, memory, storage, and network utilization.
- Known-good packet path for target traffic.
- Time synchronization status across monitoring systems.

## Dashboards

Recommended dashboard views:

| Dashboard | Key panels |
| --- | --- |
| Lab health | VM uptime, CPU, memory, storage, service checks |
| Network | VLAN traffic, trunk errors, interface utilization, packet drops |
| Security | IDS alerts, firewall denies, VPN activity, suspicious egress |
| Honeypot | Source counts, ports, sessions, payload categories, time trends |
| Automation | Trigger counts, action outcomes, rollback events, failed checks |

## Alerting

Alerts should be meaningful and actionable. Avoid alerting on every raw event.

Useful alert patterns:

- Management access attempt from an unexpected source.
- Honeypot outbound traffic attempt.
- Firewall deny spike on a sensitive boundary.
- IDS high-severity alert in the lab or DMZ zone.
- Storage capacity or snapshot failure.
- Automation action failure or repeated trigger loop.

Every high-impact alert should include a runbook link.

## Retention and Evidence

| Data type | Suggested handling |
| --- | --- |
| Raw packet captures | Keep only when needed; scrub sensitive data before sharing |
| IDS alerts | Retain enough history for trend analysis and rule tuning |
| Firewall logs | Preserve around experiments, incidents, and topology changes |
| Dashboard exports | Attach to experiment notes or demos |
| Automation logs | Keep with change-control records |

## Quality Checks

After changing monitoring:

- Confirm logs arrive from each expected zone.
- Generate a benign test event and verify alert routing.
- Check dashboard timestamps and time zones.
- Verify retention settings.
- Confirm that monitoring systems do not create new trust paths back into protected zones.

## Related Pages

- [Operations Runbook](11-Operations-Runbook)
- [Experiment Lifecycle](13-Experiment-Lifecycle)
- [Security Model](07-Security-Model)
