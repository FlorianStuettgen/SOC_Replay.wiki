# 05 - CI/CD and Automation

Automation in SOC_Replay should make the lab easier to reproduce, safer to change, and faster to recover. This page defines the target workflow and the guardrails for moving from documented manual procedures to tested automation.

## Automation Scope

| Area | Automation candidates | Risk level |
| --- | --- | --- |
| Documentation | Link checks, Markdown linting, page generation | Low |
| VM lifecycle | Template creation, provisioning, snapshots, teardown | Medium |
| Monitoring | Dashboard exports, alert rules, log collection | Medium |
| Firewall policy | ACL validation, NAT review, config backup | High |
| Network topology | VLAN creation, trunk changes, route changes | High |
| Response actions | VM isolation, honeypot activation, tar pit routing | Highest |

High-risk automation should require review, test evidence, and a rollback path.

## Recommended Pipeline Model

```mermaid
graph TD
    A["Proposed change"] --> B["Static validation"]
    B --> C["Lab dry run"]
    C --> D["Snapshot / backup"]
    D --> E["Apply to scoped target"]
    E --> F["Verify telemetry"]
    F --> G["Document result"]
```

## CI Checks to Add First

Start with checks that cannot harm the lab:

- Markdown linting for wiki and `docs/`.
- Link validation for internal wiki links and repository paths.
- Secret scanning for committed credentials, tokens, SNMP communities, and VPN keys.
- Syntax checks for Ansible, Terraform, shell, and firewall snippets where practical.
- Diagram rendering checks for Mermaid and SVG assets.

These checks give quick feedback without touching infrastructure.

## Promotion Path

| Stage | Description | Exit criteria |
| --- | --- | --- |
| Manual runbook | Human follows documented steps | Steps are complete and reproducible |
| Local script | Script performs a narrow task with placeholders | Script has dry-run behavior and no embedded secrets |
| Lab playbook | Idempotent automation runs in an isolated segment | Logs and rollback evidence are captured |
| Reviewed deployment | Changes are proposed through version control | Approval, backup, validation, and rollback are documented |
| Event-driven response | Telemetry can trigger a bounded action | Manual override, rate limits, and safety checks exist |

## Event-Driven Automation Guardrails

Any automation that can isolate hosts, change VLANs, alter firewall rules, or activate decoys should include:

- A clear trigger condition.
- A maximum action scope.
- A cooldown or rate limit.
- A dry-run mode.
- A manual approval option for high-impact changes.
- Pre-change backup or snapshot behavior.
- Post-change validation.
- Human-readable audit logs.

## GitHub Workflow

Use GitHub for documentation and policy review:

1. Make a small change.
2. Commit with a focused message.
3. Run local checks where available.
4. Push to the wiki or repository.
5. Record any lab validation evidence in the related wiki page or repository docs.

For the main repository, prefer pull requests for policy or automation changes. For wiki-only edits, use small direct commits so page history remains useful.

## Current Repository Notes

The repository includes:

- `docs/infra/scripts/README.md` for script guidance.
- `docs/infra/lab-playbooks/README.md` for playbook guidance.
- `docs/infra/lab-firewall-policies/` for firewall policy examples.
- Numbered documentation pages under `docs/` that mirror the wiki structure.

Several infra directories are intentionally documented as examples or placeholders. Treat them as a foundation for future tested automation, not as ready-to-run production tooling.

## Related Pages

- [Software Stack](03-Software-Stack)
- [Operations Runbook](11-Operations-Runbook)
- [Experiment Lifecycle](13-Experiment-Lifecycle)
