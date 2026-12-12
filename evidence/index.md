# Index Prime — storage expansion and recovery assurance

**Evidence class:** Reconstruction of operational evidence, 2026-09-10–12.  
**Status:** Storage expansion and configuration archive integrity verified at the checkpoint; isolated recovery pending.

## Storage qualification

The TrueNAS/ZFS record describes an in-place RAIDZ2 expansion using the supported workflow. Newly admitted disks completed extended health tests. After expansion the pool reported online, no known data errors, and a completed scrub with zero errors. The health evaluator was updated for the admitted media; syntax, clean execution, and a synthetic alert-path check were recorded. Historical transport counters remained monitoring evidence rather than a stated failure.

Redundancy and integrity checking do not create an independent backup.

## Backup failure and recovery design

Historical hypervisor logs documented a separate capacity-related backup failure: whole-workload archives accumulated on the compute host's own filesystem until writers encountered exhaustion. That systemic cause was distinguished from individual guest errors. The subsequent dated storage and campaign records document a separately provisioned NFS backup target, successful archive integrity checks, enabled periodic snapshots, and a scheduled guest-backup job. Later completion records corroborate backup delivery, not full restoration or coverage.

## Configuration preservation

The native configuration export was encrypted before independent custody. Streaming decryption reproduced the original digest, and independently retrieved ciphertext reproduced the stored digest. These observations establish archive integrity and custody at that date. They do not demonstrate service restoration or current backup freshness.

## Transferable verification checklist — planned

- Qualify media and preserve baseline health before expansion.
- Verify completed expansion, pool health, scrub and monitoring coverage.
- Verify independent encrypted archive copies and restore prerequisites without exposing configuration content.
- Restore to an approved isolated compatible target and test service and data recovery before claiming recovery assurance.

No disk identifiers, capacity inventory, storage layout, archive hashes, custody locations, or commands from the live system are reproduced. The dated internal expansion and configuration recovery records support this reconstruction.
