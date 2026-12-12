# 🌑 MidnightLabs

**A living record of cybersecurity, infrastructure building, and proof-of-work learning.**

> "You'll know us by the lab light."

MidnightLabs connects formal cybersecurity education, hands-on systems work, and clear documentation. The repository began in 2025 as a lab journal for networking fundamentals, Packet Tracer, Windows Server, and Active Directory. It now serves as the foundation for a larger locally controlled home-lab ecosystem.

The early work remains here deliberately. It shows the starting point, the mistakes, and the mental models that later shaped how MidnightLabs approaches real infrastructure.

---

## Technical Evidence — Start Here

For recruiters and technical interviewers, the [technical evidence index](./evidence/README.md) connects independently operated lab work to concrete engineering competencies. It distinguishes dated implementation evidence, reconstructed incidents, planned acceptance tests, and unresolved findings.

| Competency | Recommended reading |
|---|---|
| Incident triage and fault isolation | [Observatory service degradation](./evidence/observatory.md) |
| Network operations and configuration recovery | [Midgar](./evidence/midgar.md) |
| Storage and recovery assurance | [Index Prime](./evidence/index.md) |
| Automation and backup verification | [Sentry](./evidence/sentry.md) |
| Least privilege and AI-assisted engineering | [AIDA](./evidence/aida.md) |
| Remote-access investigation | [WireGuard — reported recovery](./evidence/wireguard.md) |

For earlier training artifacts, continue to the Foundation Era below. For design work rather than implementation claims, read the [Bridge architecture](./architecture/BRIDGE.md). The [weekly technical logs](./logs/weekly/2026/) remain a separate chronological record.

---

## Current Direction

MidnightLabs is evolving from isolated classroom labs into a persistent systems environment built around six roles:

| System | Role | Status |
|---|---|---|
| **Midgar** | OPNsense gateway, routing, segmentation, and policy enforcement | Active development |
| **Ellie** | Proxmox compute and virtualization host | Active development |
| **Index Prime** | TrueNAS/ZFS persistence, storage, and planned centralized log retention | Active development |
| **[The Observatory](./infrastructure/observability/)** | Central metrics, logs, policy evaluation, recovery evidence, and dashboards | Operational baseline documented |
| **The Bridge** | Planned approval-gated infrastructure change plane | [Architecture formalized](./architecture/BRIDGE.md) |
| **AIDA** | Planned investigation and orchestration layer with human-approved actions | Research and architecture |

The operating principle is simple:

> **Observable over magical. Conquerable over convenient.**

Systems should be locally controllable, understandable, recoverable, and capable of producing evidence about their own behavior.

---

## Foundation Era — 2025

The first MidnightLabs build cycle focused on network fundamentals and a small simulated enterprise environment.

### Enterprise simulation

- Windows Server 2019 domain controller
- Active Directory Domain Services
- DNS and DHCP configuration
- Windows client domain onboarding
- PowerShell user-provisioning experiments
- Kali Linux prepared for future security exercises

Start with the [Foundation Era index](./FOUNDATION-ERA.md) or [Domain Dawn — From VM Chaos to Order](./Lab-journal/Entry1-InitialSetup.md).

### Networking foundations

- [Physical Mode Orientation](./Lab-journal/Entry1.1-RackSimulation.md)
- [Network Representations](./Lab-journal/Entry1.2-NetworkRepresentations.md)
- [Core Network Design Principles](./Lab-journal/Entry1.3NetworkCharacteristics.md)
- [Navigating Cisco IOS](./Lab-journal/Entry1.4Navigating%20The%20IOS.md)
- [MidnightLabs Glossary](./Glossary.md)

These entries are retained as historical learning artifacts. They document the reasoning that preceded the current physical lab; they are not presented as the final state of the environment.

---

## What the Repository Proves

MidnightLabs is designed to capture more than completed configurations. Each substantial project should eventually answer:

1. What problem were we solving?
2. What constraints shaped the design?
3. What did we build?
4. Where did it fail?
5. How did we recover?
6. What changed in our operating doctrine?
7. What evidence supports the result?
8. Can another person reproduce, control, or benefit from it?

That structure turns individual labs into a record of systems thinking.

---

## Project Status

| Project | Evidence currently published | Status |
|---|---|---|
| Foundation networking labs | Journal entries and screenshots | Complete historical series |
| EnterpriseSim v1 | AD, DNS, DHCP, client onboarding, and PowerShell screenshots | Foundation build documented |
| [Midgar](./evidence/midgar.md) | Configuration preservation and scoped observation summary | Historical verification; restore acceptance open |
| [The Observatory](./infrastructure/observability/) | Sanitized central configuration, source matrix, audit, HA app, rules, and dashboard | Operational baseline documented |
| [The Bridge](./architecture/BRIDGE.md) | Public architecture, safety boundaries, adapter model, and phased plan | Planned |
| [Index Prime](./evidence/index.md) | Storage and archive-integrity summary | Historical verification; isolated restore open |
| [Sentry](./evidence/sentry.md) | Preservation-task verification | Historical manual execution; scheduling and restore open |
| [WireGuard](./evidence/wireguard.md) | Remote-access fault isolation summary | Reported recovery; acceptance open |
| Red/blue simulations | Placeholder exercises retained for future development | Planned |
| [AIDA](./evidence/aida.md) | Scoped capability qualification and authorization design | Partial qualification; broader acceptance open |

Files under [configs](./configs/) and [incidents](./incidents/) currently include early placeholders. They remain visible as part of the original repository history but should not be interpreted as completed production artifacts.

---

## Documentation, Security, and Authorship

Public documentation is sanitized before publication. Real credentials, VPN material, public addresses, serial numbers, and sensitive management details do not belong in this repository.

Some Foundation Era screenshots contain intentionally disposable training credentials or private lab addressing. These are historical simulation artifacts and must never be reused as operational credentials.

- [MidnightLabs Public Documentation Standard](./PUBLICATION-STANDARD.md)
- [MidnightLabs Voice and Authorship Standard](./VOICE-STANDARD.md)

---

## MidnightLabs Doctrine

The current lab is guided by a growing set of principles:

- **Truth before appearance** — document the system that exists.
- **Explicit intent** — every meaningful change should have a reason.
- **Traceability** — decisions, failures, and recoveries should leave evidence.
- **Rollback is law** — preserve a known path back.
- **Protect the management lifeline** — administrative access should survive ordinary mistakes.
- **Persistent memory before intelligence** — logging and provenance precede agentic action.
- **Human approval for consequential actions** — automation should not outrun accountability.
- **Preserve authorship** — augment the builder's voice without replacing their judgment.
- **Build for transfer** — ask whether the work can increase someone else's control over technology.

Read the original [Midnight Manifesto](./Manifesto.md) for the philosophy that started the project.

---

## About the Builder

MidnightLabs is built by **David / Mister Midnight**, a U.S. military veteran and cybersecurity student developing practical capability across networking, infrastructure, defensive security, and AI-assisted systems investigation.

- [LinkedIn](https://www.linkedin.com/in/david-dunbar-605a70242)
- YouTube publishing is in development

---

> "You'll know us by the lab light."  
> — Mr. Midnight
