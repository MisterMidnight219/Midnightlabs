# Index Prime — storage expansion and backup recovery

**Evidence class:** Reconstruction of operational evidence, 2026-09-10–12.  
**Status:** Storage expansion and configuration archive integrity were verified. An isolated restore still needs testing.

## Expanding the storage pool

The TrueNAS/ZFS records document an in-place RAIDZ2 expansion using the supported process. The new disks passed extended health tests before joining the pool. After expansion, the pool was online with no known data errors, and its scrub (an integrity check across stored data) finished with zero errors.

The disk-health evaluator was updated to cover the new media. The records show a syntax check, a clean run and a test of the alert path using synthetic data. Previously recorded transport counters were kept for monitoring rather than treated as proof of a drive failure.

Redundancy helps when disks fail. It doesn't give you an independent backup.

## Why backups failed

Historical hypervisor logs showed that whole-workload archives had accumulated on the compute host's own filesystem until the backup writers ran out of space. That explained the wider backup failure separately from errors affecting individual guests.

Later storage and campaign records describe a separate NFS backup destination, verified archive integrity, enabled periodic snapshots and a scheduled guest-backup job. Subsequent completion records show that backups reached their destination. They don't establish that every expected file or disk is covered or that a restore works.

## Protecting the storage configuration itself

The native configuration export was encrypted before being stored independently. Streaming decryption produced the original digest, and retrieving an encrypted copy independently produced the expected ciphertext digest. That verified the archive's integrity and custody at the time, not its current freshness or the ability to recover a working service.

## How to check storage and recovery — planned

- Test the disks and record their baseline health before expanding the pool.
- Check that expansion completes, the pool is healthy, the scrub passes and monitoring includes the new disks.
- Verify independent encrypted copies and restore prerequisites without exposing the configuration.
- Restore onto an approved, compatible and isolated target; test both service and data recovery.

This reconstruction uses the dated internal expansion and configuration recovery records. Disk identifiers, capacity inventory, storage layout, archive hashes, custody locations and live-system commands stay private.
