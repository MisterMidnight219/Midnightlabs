# WireGuard — tracing a remote-access problem

**Evidence class:** Historical investigation and reconstruction from a dated weekly technical summary, 2026-11-29 and 2026-12-05.  
**Status:** Client recovery was reported. The test still needs to be independently repeated, and persistence needs checking.

A November engineering record describes a review of VPN and DNS scope. The December 11 weekly publication draft reports a later approved client-access test that isolated a DNS-policy mismatch. The mismatch was corrected, and the client could access the service. The draft also records a failed configuration change that was rolled back before a corrected change was made.

The weekly summary says the original transcripts were inspected. They weren't available to review independently for this case study, so the reported recovery should not be mistaken for a fresh verification.

Reboot persistence, behavior on another client network and comprehensive denied-access tests still need checking. The later report doesn't close every part of the November investigation.

## How to isolate and verify the problem — planned

In a disposable or explicitly approved test environment:

1. Check whether the tunnel connects, then test permitted address reachability, DNS resolution and application access separately.
2. Compare known-working cases with requests that should be denied. Check that an unrelated working service still works.
3. Record the first layer where the test fails. If evidence or permission is missing, stop or escalate.
4. Test recovery from the same client's perspective before closing the incident.

Peer configuration, endpoints, routes, access policies, identities, namespaces and live service relationships stay private.
