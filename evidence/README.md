# Technical evidence index

**Reviewed:** 2026-12-11  
**Artifact type:** Technical summary only; no first-person interpretation.

MidnightLabs is an independent infrastructure lab, not commercial employment. This page connects the lab work described in the master résumé with the technical records behind it.

The case studies reconstruct dated work from internal engineering records. They describe what was tested and what happened, with sensitive material removed. Where evidence is private, readers can't inspect the original records here. The existing public documentation remains the reference for what it covers.

## Connecting the résumé to the lab work

| Claim area | What the records show |
|---|---|
| OPNsense, VLANs, managed switching, routing, firewall policy and WireGuard — [Midgar](midgar.md), [WireGuard](wireguard.md) | The records support the use of these technologies, not every possible policy or routing outcome. WireGuard client recovery was reported in a weekly draft, but the test wasn't independently repeated. |
| Proxmox, Linux (Debian/Ubuntu), Docker, LXC, SSH, systemd and virtual networking — [Observatory](../infrastructure/observability/), [Sentry](sentry.md) | The November baseline and engineering records support these technologies. The exact VM/LXC inventory total hasn't been reconciled, so no new count is published. |
| TrueNAS SCALE, ZFS, NFS, snapshots and scheduled Proxmox backups — [Index Prime](index.md) | The storage records and campaign ledger show configured snapshot and backup jobs, along with completed guest backups. Full backup-manifest coverage, an independent restore and current freshness still need checking. |
| Ansible, Semaphore, Bash and Python; automated read-only health check — [Sentry](sentry.md) | Sentry records, the storage health evaluator and the published observability implementation support the automation and scripting work. The specific automated read-only health-check run in the résumé was not independently located. |
| Grafana, Prometheus, Loki, Alloy and September monitoring metrics | The [September audit](../infrastructure/observability/AUDIT-2026-09-21.md) confirms eight monitored nodes, sixteen healthy targets, 33 alert rules and 17 dashboard panels. Those numbers belong to that period, not the current running lab. |
| Active Directory, organizational units, delegated RBAC, DNS, authentication and remediation | [Domain Dawn](../Lab-journal/Entry1-InitialSetup.md) documents AD, an OU, DNS/DHCP setup and domain onboarding in a simulation. Delegated RBAC and least-privilege remediation results need their own supporting evidence. |
| Incident triage, RCA, controlled remediation, records and runbooks — [Observatory investigation](observatory.md), [AIDA](aida.md), [Bridge design](../architecture/BRIDGE.md) | The dated cases and publication history show these practices in the lab. Each case explains what was and wasn't verified. |

This index doesn't verify employment, credentials, clearance, education or employer-specific skills and metrics.

## How to read the evidence

- **Operational evidence:** implemented behavior recorded by the lab at a particular date. When the original records are private, the summary is labeled as a reconstruction.
- **Training evidence / Historical:** isolated exercises or earlier phases of the lab, not today's environment.
- **Planned:** designs or tests that haven't been demonstrated yet.

AI tools helped with investigation, documentation and synthesis, including this consolidation. The owner remains responsible for approvals and the engineering record. Individual execution is attributed only where the records distinguish who performed it. These pages are not a claim of unaided execution, current runtime access or an independent external audit.

Future weekly entries can link to an existing case, date the new result, label the evidence and explain what's still open. There's no need to retell the whole case every week.

See the [publication standard](../PUBLICATION-STANDARD.md) and [authorship standard](../VOICE-STANDARD.md).
