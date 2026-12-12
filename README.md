# 🌑 MidnightLabs

**An independent lab for exploring cybersecurity, building infrastructure and documenting how it works.**

> "You'll know us by the lab light."

MidnightLabs started in 2025 as a journal for networking fundamentals, Packet Tracer, Windows Server and Active Directory. The lab has grown from classroom simulations into a home-lab environment with services to build, maintain, monitor and recover.

The early entries are still here. They show where the work started, including the mistakes and the ideas that carried forward into the physical lab.

---

## Technical Evidence — Start Here

The [technical evidence index](./evidence/README.md) connects the work in the lab to the claims in the master résumé. If you're here to explore the portfolio, start with a problem you'd like to understand. The case studies show what happened, what the records support and what's still being tested.

| What to explore | Start here |
|---|---|
| Incident triage and fault isolation | [Observatory service degradation](./evidence/observatory.md) |
| Network operations and configuration recovery | [Midgar](./evidence/midgar.md) |
| Storage and backup recovery | [Index Prime](./evidence/index.md) |
| Automation and backup verification | [Sentry](./evidence/sentry.md) |
| Least privilege and AI-assisted engineering | [AIDA](./evidence/aida.md) |
| Remote-access troubleshooting | [WireGuard — reported recovery](./evidence/wireguard.md) |

The Foundation Era below covers the training labs. The [Bridge architecture](./architecture/BRIDGE.md) is a design, rather than a deployed system. The [weekly technical logs](./logs/weekly/2026/) keep a separate chronological record of the work.

---

## Current Direction

The lab is evolving from isolated exercises into an environment built around six roles:

| System | Role | Status |
|---|---|---|
| **Midgar** | OPNsense gateway for routing, segmentation and network policy | Active development |
| **Ellie** | Proxmox compute and virtualization host | Active development |
| **Index Prime** | TrueNAS/ZFS storage and persistent data, with centralized log retention planned | Active development |
| **[The Observatory](./infrastructure/observability/)** | Central metrics, logs, policy evaluation, recovery evidence and dashboards | Working baseline documented |
| **The Bridge** | Proposed way to make infrastructure changes with approval | [Architecture documented](./architecture/BRIDGE.md) |
| **AIDA** | Planned investigation and orchestration layer with human-approved actions | Research and architecture |

> **Observable over magical. Conquerable over convenient.**

The aim is to build systems that can be understood, controlled locally and recovered, with enough evidence to explain what they're doing.

---

## Foundation Era — 2025

The first build cycle covered networking fundamentals and a small simulated enterprise environment.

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

These are records of earlier learning and experiments, not a description of the lab's current setup.

---

## What the Repository Proves

A finished configuration tells only part of the story. The questions behind each substantial project are:

1. What problem needed solving?
2. What constraints shaped the design?
3. What was built?
4. Where did it fail?
5. How was it recovered?
6. What changed in the way the lab is operated?
7. What evidence supports the result?
8. Could someone else reproduce, control or benefit from it?

---

## Project Status

| Project | Evidence currently published | Status |
|---|---|---|
| Foundation networking labs | Journal entries and screenshots | Completed historical series |
| EnterpriseSim v1 | AD, DNS, DHCP, client onboarding and PowerShell screenshots | Foundation build documented |
| [Midgar](./evidence/midgar.md) | Configuration backup and restricted read-only access tests | Verified at the time; restore still needs testing |
| [The Observatory](./infrastructure/observability/) | Sanitized central configuration, source matrix, audit, HA app, rules and dashboard | Working baseline documented |
| [The Bridge](./architecture/BRIDGE.md) | Architecture, safety boundaries, adapter model and phased plan | Planned |
| [Index Prime](./evidence/index.md) | Storage and archive integrity | Verified at the time; isolated restore still needs testing |
| [Sentry](./evidence/sentry.md) | Automation and backup task records | Manual runs succeeded; scheduling and restore still need testing |
| [WireGuard](./evidence/wireguard.md) | Remote-access troubleshooting | Recovery reported; further testing needed |
| Red/blue simulations | Placeholders for future exercises | Planned |
| [AIDA](./evidence/aida.md) | Restricted permissions and authorization design | Some tests passed; broader access needs more testing |

The [configs](./configs/) and [incidents](./incidents/) directories still contain some early placeholders. They're part of the repository's history, not completed production work.

---

## Documentation, Security, and Authorship

Documentation is sanitized before publication. Real credentials, VPN material, public addresses, serial numbers and sensitive management details do not belong in this repository.

Some Foundation Era screenshots contain deliberately disposable training credentials or private lab addressing. These belong to historical simulations and must never be reused as operational credentials.

- [MidnightLabs Public Documentation Standard](./PUBLICATION-STANDARD.md)
- [MidnightLabs Voice and Authorship Standard](./VOICE-STANDARD.md)

---

## MidnightLabs Doctrine

A few principles guide how the lab is built and maintained:

- **Truth before appearance** — document the system that actually exists.
- **Explicit intent** — make changes for a reason.
- **Traceability** — leave a record of decisions, failures and recoveries.
- **Rollback is law** — keep a known way back.
- **Protect the management lifeline** — ordinary mistakes shouldn't cost administrative access.
- **Persistent memory before intelligence** — establish logging and provenance before agentic action.
- **Human approval for consequential actions** — automation doesn't remove accountability.
- **Preserve authorship** — improve the writing without replacing the builder's judgment.
- **Build for transfer** — ask whether the work gives someone else more control over technology.

Read the original [Midnight Manifesto](./Manifesto.md) for the philosophy behind the project.

---

## About the Builder

MidnightLabs is built by **David / Mister Midnight**, a U.S. military veteran and cybersecurity student working across networking, infrastructure, defensive security and AI-assisted systems investigation.

- [LinkedIn](https://www.linkedin.com/in/david-dunbar-605a70242)
- YouTube publishing is in development

---

> "You'll know us by the lab light."  
> — Mr. Midnight
