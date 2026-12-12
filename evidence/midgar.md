# Midgar — protecting and recovering configuration

**Evidence class:** Reconstruction of operational evidence, 2026-09-11 and 2026-11-26–27.  
**Status:** The archive and restricted read-only access were verified at the time. An isolated restore still needs testing.

## Configuration recovery

After a storage rebuild, the OPNsense backup process needed attention. Having a backup job configured did not mean there was a usable copy elsewhere. The September record documents repair of the backup workflow, encrypted export and restrictions on the account responsible for the backup.

Integrity checks compared the encrypted copies. Decrypting the archive produced the same digest as the original configuration revision, and a copy was verified outside the appliance itself. That's evidence that the archive was preserved correctly, not that it has been restored to another appliance.

## Testing restricted access

A November checkpoint recorded tests of a separate read-only observer. It could perform approved observations, and requests outside its permissions were denied. Those tests don't establish unrestricted administrative access, full firewall coverage, or what happens during a rollback or reboot.

## How to verify the next step — planned

- Check that recovery access works independently, and save a known-good configuration before changing policy.
- Check the actual backup file, its integrity and its approved storage location instead of relying on the job definition.
- Test both permitted and denied operations with a dedicated identity in an isolated environment.
- Restore onto a compatible disposable appliance, test its behavior with synthetic data, and record rollback and acceptance results before promoting it.

The reviewed records support configuration protection, network operations and permission testing. A separate incident involving recovery of VLAN management access needs its own dated evidence before it can be described here. Exact settings, network design, identities and recovery artifacts are kept private.
