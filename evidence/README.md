# Technical evidence index

**Reviewed:** 2026-12-11  
**Artifact type:** Technical summary only; no first-person interpretation.

MidnightLabs is an independent infrastructure lab, not commercial employment. This index connects dated engineering records to competencies; it is not a certification of employer experience, present runtime state, or individual execution of every command. Existing public material remains canonical for its published scope. New case summaries are sanitized reconstructions from dated internal engineering records; raw supporting material is withheld and is not independently inspectable by public readers.

## Evidence map and claim reconciliation

The independent-project section of the supplied master résumé was checked against published material and dated internal records. The following boundaries apply:

| Claim area | Disposition |
|---|---|
| OPNsense, VLANs, managed switching, routing, firewall policy and WireGuard — [Midgar](midgar.md), [WireGuard](wireguard.md) | Corroborated as lab technologies; individual policy and routing outcomes are not blanket acceptance. The WireGuard client recovery is reported in a separate weekly candidate, not independently replayed. |
| Proxmox, Linux (Debian/Ubuntu), Docker, LXC, SSH, systemd and virtual networking — [Observatory](../infrastructure/observability/), [Sentry](sentry.md) | Corroborated by November baseline and engineering checkpoints. The exact November VM/LXC inventory total was not reconciled; no new inventory count is published. |
| TrueNAS SCALE, ZFS, NFS, snapshots and scheduled Proxmox backups — [Index Prime](index.md) | Dated storage records and campaign ledger establish configured snapshot/backup jobs and successful recorded guest backups. Backup manifest coverage, independent restoration and current freshness remain open. |
| Ansible, Semaphore, Bash and Python; automated read-only health check — [Sentry](sentry.md) | Automation and scripting corroborated by Sentry records, the storage evaluator and published observability source implementation. The specific automated read-only health-check run cited in the résumé was not independently located. |
| Grafana, Prometheus, Loki, Alloy and September monitoring metrics | Verified in the [September audit](../infrastructure/observability/AUDIT-2026-09-21.md): eight monitored nodes, sixteen healthy targets, 33 alert rules and 17 dashboard panels. These are historical measurement results, not live status. |
| Active Directory, organizational units, delegated RBAC, DNS, authentication and remediation | [Domain Dawn](../Lab-journal/Entry1-InitialSetup.md) supports AD, an OU, DNS/DHCP setup and domain onboarding in simulation. Delegated RBAC and least-privilege remediation results require separate supporting evidence. |
| Incident triage, RCA, controlled remediation, records and runbooks — [Observatory investigation](observatory.md), [AIDA](aida.md), [Bridge design](../architecture/BRIDGE.md) | Dated case evidence and existing publication history corroborate these practices for the independent lab. Scope and outstanding findings are recorded in each case. |

Employment, credentials, clearance, education and employer-specific competencies or accomplishment metrics are outside the portfolio's evidentiary scope.

## Reading the evidence

- **Operational evidence:** dated implemented behavior recorded by the lab; a reconstruction is explicitly labeled when source artifacts are private.
- **Training evidence / Historical:** isolated exercises or earlier phases, not present architecture.
- **Planned:** verification steps or designs not yet demonstrated.

The owner retains responsibility for approvals and the underlying engineering record. AI tools assisted investigation, documentation, and synthesis; individual execution is attributed only where the records distinguish it. This consolidation was AI-assisted and awaits owner review. It does not claim unaided execution, current runtime access, or an independent external audit.

Future weekly entries can link the relevant case and record the new date, evidence class, observed outcome, and open acceptance gate rather than duplicate case content. Follow the [publication standard](../PUBLICATION-STANDARD.md) and [authorship standard](../VOICE-STANDARD.md).