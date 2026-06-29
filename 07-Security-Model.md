# 07 - Security Model

SOC_Replay is intentionally built around containment. The lab is meant to support risky research patterns, but those patterns should remain isolated, monitored, and reversible.

## Security Objectives

- Protect management, storage, and core infrastructure from experimental workloads.
- Prevent honeypot and tar pit activity from becoming a path into trusted zones.
- Keep administrative access limited, authenticated, and logged.
- Make firewall, VLAN, and automation changes reviewable.
- Preserve evidence without exposing sensitive data.

## Defense Layers

| Layer | Controls | Notes |
| --- | --- | --- |
| Physical | Rack organization, labeled cabling, out-of-band management | Supports recovery and auditability |
| Network | VLANs, ACLs, NAT boundaries, DMZ separation | Primary containment boundary |
| Host | VM templates, patching, minimal services, snapshots | Keeps workloads recoverable |
| Application | Service allowlists, test credentials, logging | Reduces unknown exposure |
| Monitoring | IDS/IPS, firewall logs, dashboard alerts | Provides detection and evidence |
| Process | Change control, backups, peer review, rollback plans | Prevents accidental unsafe drift |

## Trust Rules

| Rule | Expected behavior |
| --- | --- |
| Management is privileged | Only known admin sources should reach management interfaces |
| Lab systems are untrusted by default | Allow only the services needed for the experiment |
| Honeypots are isolated | Never allow honeypots to initiate traffic into trusted zones |
| Monitoring receives data | Monitoring systems collect logs and metrics without granting broad admin paths |
| Guest is lowest trust | Guest systems should not reach lab, core, storage, or management by default |
| Automation is bounded | Automated actions must have scope limits, logs, and rollback paths |

## Access Control

Recommended access practices:

- Use unique admin accounts where supported.
- Use MFA for management portals where possible.
- Prefer SSH/HTTPS over legacy management protocols.
- Restrict management access to a dedicated management network.
- Disable unused interfaces and services.
- Rotate lab credentials after demos, incidents, or shared sessions.
- Keep credentials out of public documentation and repository history.

## Firewall and Segmentation Controls

Firewall rules should be written with a clear owner and purpose. Each rule should answer:

- What source is allowed?
- What destination is allowed?
- Which protocol or service is required?
- Why is the rule needed?
- When should it be reviewed or removed?
- What log evidence proves it is working?

See [Firewall Policy Reference](12-Firewall-Policy-Reference) for the repository's ASA and SonicWall documentation map.

## Honeypot and Tar Pit Safety

Honeypot and tar pit environments require extra caution:

- Use isolated VLANs.
- Log inbound and outbound activity.
- Deny access into management, core, storage, and trusted lab systems.
- Avoid storing sensitive data on decoy systems.
- Reset or rebuild from known-good snapshots after experiments.
- Review collected artifacts before sharing them publicly.

## Automation Safety

Automation that changes security state must be treated as privileged:

- Use dry-run mode where practical.
- Require manual approval for high-impact changes.
- Keep action logs with trigger, target, result, and rollback status.
- Limit automation credentials to the smallest required scope.
- Test response playbooks in an isolated zone first.
- Rate-limit automated responses to avoid loops.

## Incident Response Pattern

1. Confirm the alert and affected zone.
2. Preserve relevant logs and packet captures.
3. Isolate the affected workload if needed.
4. Export current firewall, switch, and VM state.
5. Revert or rebuild from a known-good baseline.
6. Document timeline, root cause, and remediation.
7. Update rules, runbooks, or dashboards if the incident exposed a gap.

## Public Documentation Rules

Do not publish:

- Real passwords, API keys, SSH keys, VPN pre-shared keys, or SNMP communities.
- Public IP addresses tied to live infrastructure.
- Private management URLs.
- Raw packet captures with sensitive third-party data.
- Serial numbers or asset tags if they create unnecessary exposure.

Use examples, placeholders, and diagrams that explain the design without exposing operational secrets.

## Related Pages

- [Network Topology](04-Network-Topology)
- [Monitoring and Telemetry](06-Monitoring-Telemetry)
- [Operations Runbook](11-Operations-Runbook)
