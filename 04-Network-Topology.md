# 04 - Network Topology

SOC_Replay uses segmented networking to keep research workloads, management paths, monitoring traffic, and decoy systems separate. The topology is designed around clear trust zones rather than a flat lab LAN.

## Topology Goals

- Isolate experiments from management and core infrastructure.
- Keep honeypot and tar pit traffic observable but contained.
- Route all relevant security events toward the SOC monitoring plane.
- Preserve a reliable out-of-band recovery path.
- Make VLAN, firewall, and routing changes auditable.

## Zone Summary

| Zone | Example VLAN | Purpose | Notes |
| --- | --- | --- | --- |
| Management | Management-specific | Admin workstations, hardware management, out-of-band access | Highest protection; limit source networks |
| Core | Core-specific | Switch, routing, storage, and critical infrastructure | Keep stable; avoid experiment churn |
| DMZ | DMZ-specific | Externally exposed or semi-trusted services | Tight inbound and outbound policy |
| Lab | VLAN 10 in existing wiki examples | Application workloads and simulations | Snapshot before risky experiments |
| Honeypot | VLAN 20 in existing wiki examples | Decoy services and attacker interaction | Full logging and no trust back to core |
| Tar pit | VLAN 30 in existing wiki examples | Slow suspicious traffic for observation | Treat as hostile-adjacent |
| Guest | Guest-specific | Temporary or low-trust access | No access to core or management |

VLAN IDs in public documentation should be treated as lab examples unless they are verified against current switch and firewall configuration exports.

## Traffic Flow

```mermaid
graph LR
    Internet["Internet / external test traffic"] --> FW["Cisco ASA / SonicWall"]
    FW --> DMZ["DMZ zone"]
    FW --> Core["Core switch"]
    Core --> Lab["Lab VLAN"]
    Core --> Honey["Honeypot / tar pit VLANs"]
    Core --> Storage["Storage"]
    MGMT["Management / OOB"] --> Core
    FW --> SOC["SOC monitoring"]
    Lab --> SOC
    Honey --> SOC
```

## Control Boundaries

| Boundary | Default posture | Reason |
| --- | --- | --- |
| Guest to any internal zone | Deny unless explicitly approved | Guest access should never become a pivot path |
| Lab to core | Deny by default, allow scoped services only | Lab workloads are experimental |
| Lab to internet | Allow only required protocols through firewall policy | Reduces uncontrolled egress |
| Honeypot to internal zones | Deny | Honeypots assume adversarial interaction |
| Management to infrastructure | Allow from known admin sources only | Protects control plane |
| Monitoring collectors from zones | Allow log and telemetry flows | Required for evidence and alerting |

## Firewall and Routing Notes

The repository includes detailed ASA and SonicWall examples under:

- `docs/infra/lab-firewall-policies/`
- `docs/infra/lab-firewall-policies/Universal Lab Base Policy.md`

Those documents are templates and references. Before applying anything to live hardware:

- Replace placeholder addresses, credentials, SNMP communities, and keys.
- Verify interface names and VLAN IDs against the current lab.
- Back up firewall and switch configuration.
- Confirm out-of-band access.
- Test in a non-critical zone first.

## Monitoring Paths

Security visibility should include:

- Firewall logs and NAT events.
- IDS/IPS alerts.
- Switch and VLAN changes.
- Honeypot and tar pit connections.
- VM and service logs.
- Automation events, especially isolation or remediation actions.

Monitoring traffic should be reliable and one-way where practical: systems can send logs to the SOC plane, but monitored systems should not gain administrative access back into the SOC or management plane.

## Change Control

For every topology change, record:

- Reason for change.
- Affected interfaces, VLANs, routes, ACLs, and NAT rules.
- Expected traffic behavior.
- Validation evidence.
- Rollback path.
- Date, operator, and related experiment or issue.

The [Operations Runbook](11-Operations-Runbook) includes a reusable change workflow.

## Related Pages

- [Security Model](07-Security-Model)
- [Firewall Policy Reference](12-Firewall-Policy-Reference)
- [Monitoring and Telemetry](06-Monitoring-Telemetry)
