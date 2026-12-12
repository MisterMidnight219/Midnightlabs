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

## Builder's reflection

*David, reflecting on the storage project in December 2026 (edited from his interview).*

Index Prime held up my independent work for nearly a year. I kept trying to build other systems, but I kept running into the same limitation. Nothing you build actually matters if nobody can recall it. I could store things on a local drive, but eventually I realized that storage needed to be a system of its own.

I started out trying to turn an old office computer into a NAS. At the time I didn't really understand how important storage was. It's easy to put on your networking hat and think everything is fine as long as things can communicate within scope. Then you put on your cybersecurity hat, come back to your own work and go, “Oh, so I guess we just live in a safe neighborhood around here, huh, past me?”

Eventually I invested in a dedicated storage machine, and it felt like a backed-up pipe had suddenly begun to flow.

At a previous job, someone accidentally deleted a Windows user account. The administrator was able to restore it easily. Seeing that made me appreciate what a good recovery strategy can do.

When I looked at my own failure models, I realized restoring a virtual machine snapshot wasn't going to be enough. I'm still revising my backup strategy. Eventually I'd like to combine configuration-file backups with infrastructure as code (IaC), so I have more than one way to recover a system.

## How to check storage and recovery — planned

- Test the disks and record their baseline health before expanding the pool.
- Check that expansion completes, the pool is healthy, the scrub passes and monitoring includes the new disks.
- Verify independent encrypted copies and restore prerequisites without exposing the configuration.
- Restore onto an approved, compatible and isolated target; test both service and data recovery.

This reconstruction uses the dated internal expansion and configuration recovery records. Disk identifiers, capacity inventory, storage layout, archive hashes, custody locations and live-system commands stay private.
