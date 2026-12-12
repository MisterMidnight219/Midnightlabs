# AIDA — setting boundaries for AI-assisted engineering

**Evidence class:** Reconstruction of operational evidence and planned architecture, 2026-11-26 through 2026-12-08.  
**Status:** Restricted permissions worked during testing. Broader access and agent-level operation still need to be tested.

The engineering checkpoint records a supervised gateway that ran under a restricted identity with a protected runtime. Restart and reboot checks were recorded. Tests of a dedicated diagnostic scope checked allowed and denied operations, then verified initial revocation and restoration using fresh sessions. Later read-only checks confirmed that repository content could be retrieved and that its integrity matched at a pinned revision across separately observed contexts.

That establishes some of the infrastructure AIDA needs. It doesn't establish that an agent can independently operate the lab. Expanded permissions still need revocation testing, and broader access, independent shutdown and auditing, credential lifecycle and agent-level source use remain unverified.

## Where authority belongs

An agent can read documentation and use it to reason about a problem. Reading it doesn't grant permission to make a change. Human approval, reasoning, execution and verification are separate responsibilities.

The [Bridge architecture](../architecture/BRIDGE.md) describes an earlier design for controlled changes. Those responsibilities are still relevant, but the document describes a plan, not a deployed standalone execution plane.

## What to test next — planned

- Identify who or what receives access, define the permitted scope and expiry, and check that the owner can recover independently.
- Use disposable test data to try both allowed and denied operations, then check revocation in a fresh session.
- Verify results independently and record who actually ran the tests, including owner-run checks.
- Before expanding permissions, review dependency provenance, retrieval boundaries and whether attempted writes are rejected.

AI assisted the investigation and technical writing. The owner's approvals and actions are distinct from that assistance. Identity architecture, access paths, credentials, tool surfaces and private records are not published.
