# SOC_Replay Wiki

<img width="1024" height="373" alt="SOC_Replay logo" src="https://github.com/user-attachments/assets/e039cf91-6e0c-4182-807c-1a5c6d35e06b" />

SOC_Replay is a segmented cybersecurity research lab for controlled threat simulation, honeypot observation, telemetry collection, and automation experiments. The lab combines enterprise-style hardware, virtualized workloads, firewall-enforced trust zones, IDS/IPS monitoring, and policy-driven orchestration patterns.

This wiki is the operating map for the project: it explains what exists, how the pieces fit together, how experiments should be run, and where the supporting repository documentation lives.

## Start Here

| Path | Best first stop |
| --- | --- |
| New reader | [Architecture](01-Architecture) |
| Lab operator | [Operations Runbook](11-Operations-Runbook) |
| Security reviewer | [Security Model](07-Security-Model) |
| Network reviewer | [Network Topology](04-Network-Topology) |
| Firewall policy work | [Firewall Policy Reference](12-Firewall-Policy-Reference) |
| Experiment planning | [Experiment Lifecycle](13-Experiment-Lifecycle) |

## Documentation Map

| Page | What it answers |
| --- | --- |
| [01 - Architecture](01-Architecture) | What problem SOC_Replay solves and how the lab is structured |
| [02 - Hardware](02-Hardware) | Which physical and virtual components make up the lab |
| [03 - Software Stack](03-Software-Stack) | Which platforms, services, and tools support the lab |
| [04 - Network Topology](04-Network-Topology) | How VLANs, trust zones, firewalls, and monitoring paths fit together |
| [05 - CI/CD and Automation](05-CI-CD-Automation) | What is automated now and what the target automation model should become |
| [06 - Monitoring and Telemetry](06-Monitoring-Telemetry) | Which logs, metrics, and alerts support research and response |
| [07 - Security Model](07-Security-Model) | How isolation, access control, and response guardrails are enforced |
| [08 - Use Cases](08-Use-Cases) | Practical ways to use the lab for research, learning, and demos |
| [09 - Roadmap](09-Roadmap) | Prioritized improvements and future build-out ideas |
| [10 - Appendix](10-Appendix) | References, repository paths, glossary, and maintenance notes |
| [11 - Operations Runbook](11-Operations-Runbook) | Repeatable operator workflows for starting, changing, and restoring the lab |
| [12 - Firewall Policy Reference](12-Firewall-Policy-Reference) | How to use the ASA, SonicWall, NAT, ACL, VPN, IDS, and hardening docs |
| [13 - Experiment Lifecycle](13-Experiment-Lifecycle) | A repeatable pattern for planning, running, capturing, and publishing experiments |

## Repository Assessment

The repository already has a useful documentation base:

- A clear top-level README and numbered architecture pages.
- Hardware, software, network, security, monitoring, use-case, roadmap, and appendix coverage.
- Visual assets in `assets/diagrams` and `assets/photos`.
- Detailed firewall policy examples in `docs/infra/lab-firewall-policies`.
- Placeholder guidance for future scripts and playbooks in `docs/infra`.

The wiki needed a cleanup pass:

- Several pages had encoding artifacts such as `â€™`, `ðŸ`, and broken symbols.
- Page names used nonstandard dash characters that made URLs harder to read.
- The wiki did not expose the deeper firewall policy documentation.
- The existing pages described the lab well, but they did not give operators a repeatable runbook.
- CI/CD and automation language needed clearer separation between current documentation and target implementation.

This version cleans the page text, normalizes navigation, adds a sidebar, and introduces operational reference pages.

## Current Lab Themes

```mermaid
graph TD
    A["SOC_Replay"] --> B["Segmented Trust Zones"]
    A --> C["Controlled Experiments"]
    A --> D["Telemetry and SOC Monitoring"]
    A --> E["Automation Patterns"]

    B --> F["Containment"]
    C --> G["Repeatability"]
    D --> H["Evidence"]
    E --> I["Fast Recovery"]
```

## Maintenance Notes

- Keep wiki pages concise and operator-focused.
- Keep deep configuration examples in the main repository under `docs/infra`.
- Update this wiki when hardware, VLANs, lab services, or experiment workflows change.
- Do not publish real secrets, public IP addresses, private keys, production credentials, or live management endpoints.
