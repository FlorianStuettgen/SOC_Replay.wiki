# 11 - Operations Runbook

This runbook gives SOC_Replay a repeatable operating rhythm. Use it before experiments, before topology changes, and after incidents.

## Pre-Experiment Checklist

| Check | Done when |
| --- | --- |
| Objective defined | The experiment has a written question or goal |
| Scope defined | Target VMs, VLANs, firewall rules, and monitoring systems are named |
| Snapshot available | A known-good VM or config backup exists |
| Monitoring active | Logs, alerts, and dashboards are receiving current data |
| Time sync checked | Systems share a reliable time source |
| Rollback path known | Operator knows how to revert VM, firewall, or switch state |
| Sensitive data plan set | Captures and screenshots will be sanitized before publication |

## Start-of-Day Lab Health

1. Confirm management and out-of-band access.
2. Review firewall, switch, storage, and hypervisor health.
3. Check storage capacity and snapshot status.
4. Confirm SOC console logging is active.
5. Review overnight alerts or failed jobs.
6. Note any hardware, cabling, or topology changes.

## Change Workflow

Use this workflow for firewall, VLAN, VM, storage, and automation changes.

1. State the reason for the change.
2. Identify affected systems and zones.
3. Export or snapshot the current state.
4. Define expected traffic or service behavior.
5. Apply the smallest safe change.
6. Validate behavior through logs, metrics, or test traffic.
7. Record the result and attach evidence.
8. Roll back if validation fails.

## Firewall or VLAN Change Checklist

- Backup current firewall and switch configuration.
- Confirm out-of-band access.
- Confirm the management path will not be removed.
- Record affected interfaces, VLAN IDs, ACLs, NAT rules, and routes.
- Test expected allowed traffic.
- Test expected denied traffic.
- Verify logs arrive in the SOC monitoring plane.
- Update wiki or repository notes if the topology changed.

## VM Lifecycle Checklist

| Action | Required notes |
| --- | --- |
| Create VM | Purpose, owner, template, zone, exposed services |
| Snapshot VM | Snapshot name, reason, date, expected rollback point |
| Move VM between zones | Source zone, target zone, reason, firewall impact |
| Destroy VM | Confirmation that logs and artifacts were preserved |
| Restore VM | Snapshot used, validation results, remaining risks |

## Incident Response Quick Path

1. Triage the alert and affected zone.
2. Preserve logs, dashboard snapshots, and packet captures.
3. Isolate the affected workload if it can threaten trusted zones.
4. Avoid deleting evidence until it is reviewed.
5. Rebuild or revert affected experimental workloads.
6. Document root cause and follow-up actions.
7. Update firewall rules, IDS rules, dashboards, or runbooks as needed.

## Backup and Recovery

Minimum backup targets:

- Firewall configuration.
- Switch configuration.
- VM snapshots or templates.
- Monitoring configuration.
- Documentation and policy files.

Recovery validation:

- Management access works.
- Core switching and routing are stable.
- SOC logs are arriving.
- Lab workloads can be restored from a known-good baseline.
- Firewall rules match documented expectations.

## Publication Review

Before making docs, screenshots, configs, or logs public:

- Replace real secrets with placeholders.
- Remove live public IPs and management endpoints.
- Redact raw credentials and tokens.
- Check screenshots for browser bars, hostnames, serials, or private paths.
- Prefer diagrams and sanitized samples over raw operational exports.

## Related Pages

- [Experiment Lifecycle](13-Experiment-Lifecycle)
- [Security Model](07-Security-Model)
- [Monitoring and Telemetry](06-Monitoring-Telemetry)
