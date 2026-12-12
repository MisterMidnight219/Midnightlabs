# Midgar — configuration preservation and recovery assurance

**Evidence class:** Reconstruction of operational evidence, 2026-09-11 and 2026-11-26–27.  
**Status:** Archive integrity and scoped observation verified historically; isolated restoration not demonstrated.

## Configuration recovery

The OPNsense backup process was examined after a storage rebuild. A configured backup workflow was not equivalent to a usable remote backup. The dated record describes controlled repair of the preservation workflow, verification of encrypted capture, and restrictions on the service identity.

Validation compared ciphertext integrity across independent copies, checked that the stored export was encrypted, and reproduced the source revision's digest after decryption. The resulting archive was verified outside the source appliance. No isolated appliance restoration was recorded.

## Scope control

A later checkpoint documented a separately scoped read-only appliance observer. Approved observations succeeded and unauthorized requests were denied during that qualification. These findings do not establish unrestricted administrative access, broad firewall coverage, or successful rollback/reboot testing.

## Transferable procedure — planned acceptance

- Establish independently verified recovery access and preserve a known-good configuration before changing policy.
- Confirm backup completion with artifact integrity and approved custody checks, not merely a scheduled-job definition.
- Test allowed and denied operations under a dedicated identity in an isolated environment.
- Restore a compatible disposable appliance, verify intended behavior against synthetic test cases, and record rollback and acceptance before promotion.

The evidence supports network operations, configuration protection and permission testing. A distinct VLAN-management-access recovery narrative is not supported by the reviewed records; it requires its own dated evidence. Exact appliance settings, network design, identity details and recovery artifacts are intentionally withheld.
