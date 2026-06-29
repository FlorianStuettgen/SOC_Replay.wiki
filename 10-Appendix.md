# 10 - Appendix

The appendix collects repository paths, glossary entries, reference links, and maintenance notes for SOC_Replay.

## Repository Paths

| Path | Purpose |
| --- | --- |
| `README.md` | Public project overview and wiki entry point |
| `docs/` | File-based documentation mirror and supporting pages |
| `docs/infra/lab-firewall-policies/` | ASA, SonicWall, NAT, ACL, VPN, IDS, logging, hardening, and change-control references |
| `docs/infra/lab-playbooks/` | Placeholder guidance for future playbooks |
| `docs/infra/scripts/` | Placeholder guidance for future scripts |
| `assets/diagrams/` | Architecture and topology diagrams |
| `assets/photos/` | Lab hardware and build photos |

## Glossary

| Term | Meaning |
| --- | --- |
| ACL | Access control list; firewall or router rule controlling traffic |
| CI/CD | Continuous integration and continuous deployment |
| DMZ | Semi-trusted network segment for exposed services |
| IDS/IPS | Intrusion detection / intrusion prevention system |
| IaC | Infrastructure as code |
| NAT | Network address translation |
| OOB | Out-of-band management |
| SELKS | Security monitoring distribution built around Suricata and related tooling |
| SOC | Security operations center |
| VLAN | Virtual LAN used for segmentation |

## Hardware Reference

| Device | Role |
| --- | --- |
| Dell R710 | Compute and virtualization host |
| EqualLogic FS7610 / Avid chassis | Storage concepts and VM backing storage |
| Dell X1052P | Core switch and VLAN segmentation |
| Cisco ASA 5510 / 5515-X | Firewall, NAT, VPN, and policy enforcement |
| SonicWall SRA 4200 | Security appliance and remote access experiments |
| OpenGear CM4148 | Out-of-band management |
| Panasonic Toughbook | SOC console and monitoring workstation |

## Documentation Standards

- Use plain ASCII filenames for wiki pages.
- Link wiki pages by slug, such as `[Security Model](07-Security-Model)`.
- Keep deep configuration examples in the repository, not duplicated across many wiki pages.
- Use placeholders for addresses, keys, communities, and credentials.
- Include validation and rollback notes for operational guidance.
- Mark examples clearly when they are not current live configuration.

## External References

- [Qubes OS Documentation](https://www.qubes-os.org/doc/)
- [Proxmox VE Documentation](https://pve.proxmox.com/pve-docs/)
- [SELKS Project](https://www.stamus-networks.com/open-source/selks/)
- [Suricata Documentation](https://docs.suricata.io/)
- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [Ansible Documentation](https://docs.ansible.com/)
- [Mermaid Documentation](https://mermaid.js.org/)

## Sensitive Data Checklist

Before publishing wiki or repository updates, check for:

- Passwords and tokens.
- VPN pre-shared keys.
- SSH private keys.
- SNMP community strings.
- Public IP addresses tied to live infrastructure.
- Unredacted packet captures.
- Private management URLs.
- Serial numbers or tags that do not need to be public.

## Related Pages

- [Home](Home)
- [Operations Runbook](11-Operations-Runbook)
- [Firewall Policy Reference](12-Firewall-Policy-Reference)
