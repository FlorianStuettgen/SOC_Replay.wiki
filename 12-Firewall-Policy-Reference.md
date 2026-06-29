# 12 - Firewall Policy Reference

SOC_Replay includes detailed firewall policy examples in the main repository. This page explains how to use those references safely and where each topic lives.

## Repository Reference Map

| Topic | Repository document |
| --- | --- |
| Base policy overview | [`Universal Lab Base Policy.md`](https://github.com/FlorianStuettgen/SOC_Replay/blob/main/docs/infra/lab-firewall-policies/Universal%20Lab%20Base%20Policy.md) |
| Hostname, domain, and management access | [`01_Hostname_Management.md`](https://github.com/FlorianStuettgen/SOC_Replay/blob/main/docs/infra/lab-firewall-policies/01_Hostname_Management.md) |
| Interface segmentation and VLAN mapping | [`02_Interface_Segmentation.md`](https://github.com/FlorianStuettgen/SOC_Replay/blob/main/docs/infra/lab-firewall-policies/02_Interface_Segmentation.md) |
| NAT policy | [`03_NAT_Policy.md`](https://github.com/FlorianStuettgen/SOC_Replay/blob/main/docs/infra/lab-firewall-policies/03_NAT_Policy.md) |
| ACL and firewall rules | [`04_ACL_Firewall.md`](https://github.com/FlorianStuettgen/SOC_Replay/blob/main/docs/infra/lab-firewall-policies/04_ACL_Firewall.md) |
| VPN setup | [`05_VPN_Setup.md`](https://github.com/FlorianStuettgen/SOC_Replay/blob/main/docs/infra/lab-firewall-policies/05_VPN_Setup.md) |
| IPS/IDS | [`06_IPS_IDS.md`](https://github.com/FlorianStuettgen/SOC_Replay/blob/main/docs/infra/lab-firewall-policies/06_IPS_IDS.md) |
| Logging and monitoring | [`07_Logging_Monitoring.md`](https://github.com/FlorianStuettgen/SOC_Replay/blob/main/docs/infra/lab-firewall-policies/07_Logging_Monitoring.md) |
| Security hardening | [`08_Security_Hardening.md`](https://github.com/FlorianStuettgen/SOC_Replay/blob/main/docs/infra/lab-firewall-policies/08_Security_Hardening.md) |
| Change control | [`09_Change_Control.md`](https://github.com/FlorianStuettgen/SOC_Replay/blob/main/docs/infra/lab-firewall-policies/09_Change_Control.md) |

## Important Usage Notes

The firewall documents are examples and templates. Before using them against live hardware:

- Replace all placeholder credentials, keys, addresses, and communities.
- Confirm whether the target device is Cisco ASA, SonicWall, or another appliance.
- Verify interface names, security levels, VLAN IDs, and routing.
- Back up the current running configuration.
- Confirm out-of-band access.
- Apply changes in a scoped test window.
- Validate allowed and denied traffic.
- Save evidence and update the wiki if the lab topology changes.

## Policy Review Questions

Ask these questions for every firewall rule:

| Question | Why it matters |
| --- | --- |
| What is the source? | Prevents broad internal exposure |
| What is the destination? | Limits access to intended systems |
| Which service is required? | Avoids `any` where a narrow protocol would work |
| Who owns the rule? | Gives future reviewers a contact or rationale |
| What should be logged? | Creates validation and incident evidence |
| When should it expire? | Prevents temporary rules from becoming permanent |
| How is rollback performed? | Keeps changes reversible |

## Safe Change Pattern

1. Export current firewall configuration.
2. Record intended source, destination, service, and reason.
3. Add the smallest rule that satisfies the need.
4. Test allowed traffic.
5. Test denied traffic.
6. Confirm logs appear in the SOC view.
7. Record validation evidence.
8. Remove or revise the rule if behavior differs from expectation.

## NAT Guidance

NAT rules should be documented with:

- Original source and destination.
- Translated source and destination.
- Interface pair.
- Reason for translation.
- Rule order and interaction with NAT exemption rules.
- Validation method.

For VPN and management traffic, confirm NAT exemption behavior before testing connectivity.

## VPN Guidance

VPN examples must always be sanitized before publication. Do not publish:

- Peer public IPs tied to live infrastructure.
- Pre-shared keys.
- Certificate private keys.
- Real usernames.
- Internal production subnet details.

Document cipher choices, peer identity, allowed networks, logging, and rotation expectations.

## IDS/IPS and Logging Guidance

Firewall security services should feed the monitoring plane:

- Enable logging for denied traffic on sensitive boundaries.
- Forward firewall logs to the SOC collector.
- Track IDS/IPS signatures or ruleset versions.
- Review false positives before enabling blocking behavior.
- Preserve alert examples for experiment notes.

## Related Pages

- [Network Topology](04-Network-Topology)
- [Security Model](07-Security-Model)
- [Operations Runbook](11-Operations-Runbook)
