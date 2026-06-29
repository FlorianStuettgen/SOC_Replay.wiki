# 08 - Use Cases

SOC_Replay supports practical security research, operational testing, and portfolio demonstrations. The most useful use cases are the ones that produce repeatable evidence: a plan, telemetry, result notes, and follow-up changes.

## Use Case Summary

| Use case | Goal | Evidence to collect |
| --- | --- | --- |
| Network segmentation validation | Prove that zones are isolated as designed | Firewall logs, packet captures, route checks |
| Honeypot observation | Capture attacker interaction safely | Honeypot logs, IDS alerts, timeline notes |
| Tar pit behavior study | Slow suspicious traffic and measure impact | Connection duration, source behavior, resource impact |
| IDS/IPS tuning | Improve detection quality | Rule changes, false positives, true positives |
| Firewall policy testing | Validate NAT, ACL, VPN, and logging controls | Config diff, rule hit counts, test traffic results |
| VM recovery drill | Practice snapshot and restore operations | Recovery time, validation checklist, lessons learned |
| Automation dry run | Test scripts or playbooks without live impact | Dry-run logs, expected vs actual changes |
| SOC demo | Show end-to-end detection and response | Dashboard screenshots, alert timeline, response notes |

## Example Experiment: Segmentation Validation

Objective: verify that lab workloads cannot reach management or core services except through approved paths.

Steps:

1. Record current VLAN, firewall, and route configuration.
2. Start a controlled test VM in the lab zone.
3. Attempt only approved connectivity tests.
4. Confirm denied traffic is logged.
5. Verify no unexpected route exists to management or storage.
6. Save results in experiment notes.

Success criteria:

- Allowed traffic works only where expected.
- Denied traffic is visible in firewall or IDS logs.
- No lab workload can reach management interfaces.

## Example Experiment: Honeypot Observation

Objective: observe suspicious traffic without exposing core infrastructure.

Steps:

1. Revert honeypot VM to a known-good snapshot.
2. Confirm isolated VLAN placement.
3. Enable logging and packet capture.
4. Start decoy services.
5. Monitor inbound sessions.
6. Export logs and rebuild or revert the honeypot after the test.

Success criteria:

- Honeypot receives only intended exposure.
- Outbound traffic is denied or tightly controlled.
- Captured artifacts are stored safely and reviewed before sharing.

## Example Experiment: IDS/IPS Rule Tuning

Objective: improve alert quality for lab and DMZ traffic.

Steps:

1. Capture a baseline of normal lab traffic.
2. Run a benign test that should trigger a known rule.
3. Review alert severity, metadata, and false positive risk.
4. Adjust or document rule behavior.
5. Re-run the test and save before/after results.

Success criteria:

- Expected activity triggers expected alerts.
- False positives are documented or reduced.
- Rule changes are versioned.

## Example Experiment: Automation Dry Run

Objective: validate that a script or playbook can report intended changes before touching infrastructure.

Steps:

1. Run lint and syntax checks.
2. Run in dry-run mode against an isolated target or mock inventory.
3. Review expected changes.
4. Confirm no secrets or live-only addresses are embedded.
5. Document rollback requirements before any live test.

Success criteria:

- Dry-run output is understandable.
- No unexpected live change occurs.
- The rollback path is documented.

## Education and Portfolio Use

SOC_Replay can be used to demonstrate:

- Enterprise-style network segmentation.
- Firewall rule design and review.
- SOC monitoring and alert workflows.
- Honeypot and deception concepts.
- Infrastructure documentation discipline.
- Change-control and rollback thinking.

For public demos, prefer sanitized diagrams, screenshots, and mock addresses.

## Related Pages

- [Experiment Lifecycle](13-Experiment-Lifecycle)
- [Monitoring and Telemetry](06-Monitoring-Telemetry)
- [Firewall Policy Reference](12-Firewall-Policy-Reference)
