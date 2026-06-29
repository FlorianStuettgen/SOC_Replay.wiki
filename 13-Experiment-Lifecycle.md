# 13 - Experiment Lifecycle

SOC_Replay experiments should be repeatable. A good experiment has a clear objective, bounded scope, captured telemetry, and a written result.

## Lifecycle Overview

```mermaid
graph TD
    A["Plan"] --> B["Prepare"]
    B --> C["Run"]
    C --> D["Observe"]
    D --> E["Analyze"]
    E --> F["Recover"]
    F --> G["Document"]
    G --> A
```

## 1. Plan

Define:

- Research question or operational goal.
- Target systems, zones, and services.
- Expected traffic paths.
- Allowed and denied behavior.
- Required telemetry.
- Success criteria.
- Stop conditions.

Example objective:

> Verify that a lab web service can reach the internet through approved firewall policy while remaining unable to access management interfaces.

## 2. Prepare

Before running:

- Snapshot target VMs.
- Export firewall and switch configuration if network policy will change.
- Confirm monitoring and time synchronization.
- Confirm out-of-band access for risky topology work.
- Create an experiment note with scope and expected results.
- Verify that no real secrets are present in test scripts or sample configs.

## 3. Run

During the experiment:

- Change one major variable at a time.
- Keep a timestamped activity log.
- Avoid manual changes that are not recorded.
- Preserve test commands and traffic generators used.
- Stop if traffic crosses an unintended trust boundary.

## 4. Observe

Collect evidence from:

- Firewall logs.
- IDS/IPS alerts.
- Packet captures.
- VM logs.
- Service logs.
- Dashboard screenshots or exports.
- Automation logs.

Use synchronized timestamps wherever possible.

## 5. Analyze

Answer:

- Did expected allowed traffic work?
- Did expected denied traffic fail safely?
- Were alerts generated as expected?
- Did any telemetry source miss important events?
- Did the experiment alter system state unexpectedly?
- Should a firewall rule, IDS rule, dashboard, or runbook be updated?

## 6. Recover

After the experiment:

- Revert temporary firewall rules.
- Restore or delete temporary VMs.
- Revert honeypots and tar pits to known-good snapshots.
- Stop packet captures.
- Confirm monitoring returned to normal.
- Preserve only the artifacts needed for documentation or follow-up.

## 7. Document

Each experiment note should include:

| Field | Description |
| --- | --- |
| Title | Short name for the experiment |
| Date | When the experiment ran |
| Objective | What question the experiment answered |
| Scope | Systems, zones, VLANs, and services involved |
| Baseline | Starting configuration and assumptions |
| Steps | Actions performed |
| Evidence | Logs, screenshots, captures, dashboard exports |
| Result | Pass, fail, partial, or inconclusive |
| Follow-up | Rules, docs, monitoring, or automation to update |
| Sanitization | What was redacted before sharing |

## Experiment Note Template

```markdown
# Experiment: <name>

## Objective

## Scope

## Baseline

## Steps

## Evidence

## Result

## Follow-up

## Sanitization Notes
```

## Good Experiment Habits

- Prefer small experiments with clear outcomes.
- Keep destructive tests in isolated zones.
- Record both successes and failures.
- Treat failed expectations as useful findings.
- Use sanitized samples for public sharing.
- Update the wiki when an experiment changes how the lab should be operated.

## Related Pages

- [Use Cases](08-Use-Cases)
- [Operations Runbook](11-Operations-Runbook)
- [Monitoring and Telemetry](06-Monitoring-Telemetry)
