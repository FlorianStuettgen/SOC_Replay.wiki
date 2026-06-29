# 09 - Roadmap

This roadmap keeps SOC_Replay focused on safety, repeatability, and evidence quality. It uses priority bands instead of fixed dates so the page stays useful as the lab evolves.

## Current Priorities

| Priority | Work item | Outcome |
| --- | --- | --- |
| High | Keep wiki and repository docs aligned | Readers can move between wiki overview and detailed repository references |
| High | Add documentation checks | Broken links, secrets, and Markdown issues are caught earlier |
| High | Export and back up firewall and switch configs | Network changes become reversible |
| High | Establish experiment note template | Every experiment captures objective, scope, evidence, and results |
| Medium | Document dashboard baselines | Monitoring changes are easier to validate |

## Near-Term Improvements

- Add a sanitized VLAN and asset inventory table.
- Add a reusable experiment report template.
- Add link-checking and Markdown linting for docs.
- Add secret scanning to the repository workflow.
- Export representative dashboard screenshots for the wiki.
- Add topology diagrams that distinguish current state from target architecture.
- Convert selected firewall policy examples into reviewed lab procedures.

## Automation Improvements

| Improvement | Benefit | Guardrail |
| --- | --- | --- |
| Markdown and link checks | Improves documentation quality | No infrastructure access |
| Script dry-run support | Shows expected changes safely | No live writes by default |
| Config backup scripts | Improves recovery | Store sanitized copies only |
| Ansible syntax validation | Reduces playbook errors | Run against test inventory first |
| Firewall rule review workflow | Makes policy changes auditable | Require config backup and rollback |
| Event-driven isolation prototype | Tests response automation | Limit to an isolated lab segment |

## Monitoring Improvements

- Define required telemetry for each trust zone.
- Add dashboard views for lab health, security alerts, and automation actions.
- Track alert quality with false positive and true positive notes.
- Document retention expectations for logs, packet captures, and dashboard exports.
- Add runbook links to high-impact alerts.

## Security Improvements

- Review management access paths and remove unnecessary services.
- Make ACL ownership and purpose explicit.
- Rotate or replace any shared lab credentials.
- Confirm honeypot outbound controls.
- Add a public documentation review checklist for sensitive data.

## Longer-Term Ideas

- Multi-site or remote lab simulation.
- Kubernetes or container orchestration experiments.
- Advanced deception scenarios with multiple honeypot profiles.
- Red-team/blue-team scenario packages.
- Disaster recovery drills across VM, storage, firewall, and monitoring layers.
- Sanitized public case studies based on lab experiments.

## Done Criteria

A roadmap item is considered complete when it has:

- A documented change.
- Validation evidence.
- Rollback or recovery notes where relevant.
- Updated wiki or repository references.
- No exposed secrets or sensitive infrastructure details.

## Related Pages

- [Operations Runbook](11-Operations-Runbook)
- [Experiment Lifecycle](13-Experiment-Lifecycle)
- [CI/CD and Automation](05-CI-CD-Automation)
