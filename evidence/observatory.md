# Observatory — service degradation and fault isolation

**Evidence class:** Reconstruction of operational evidence; historical checkpoint, 2026-11-24.  
**Status:** The immediate startup failure is explained. Full recovery still needs to be verified.

The Observatory had a working [September baseline](../infrastructure/observability/AUDIT-2026-09-21.md). After a later reboot, some services started again and others did not. The earlier audit couldn't establish what was happening this time.

## What happened

The investigation compared scrape history, boot logs, service readiness and startup errors. Metrics collection came back, but some other components failed to start. The logs showed why: the workloads tried to start before a network dependency was ready. That dependency eventually became available, but its arrival wasn't proof that the applications recovered.

The operator reported a possible upstream outage. The available records didn't independently confirm it, so the immediate startup problem is understood but the underlying cause is still open.

There's another important distinction here: the last successful metrics scrape isn't necessarily the last log the system received. The records don't establish whether logs were buffered, replayed or permanently lost, or whether an operator actually received an alert.

## Builder's reflection

*David, reflecting on the investigation in December 2026 (edited from his interview).*

With Thanksgiving approaching, I knew I'd have a hard time relaxing until I fixed it. But the bigger issue was that my lack of documentation was starting to catch up with me.

Once I started building Ansible administration workflows, a lot of blind spots became painfully visible. Those workflows needed to know about startup dependencies, custom collectors and configuration changes. I needed to consolidate that information to avoid rediscovering my own work.

I'm not sure I'd ever consider one of my bigger projects finished. As technology changes, and as my skills and understanding of how systems fit together change, I'm constantly asking myself: Does this do something I'm already doing, but better? While I hate throwing away work, I hate more being married to something that you've outgrown.

## How to check recovery — planned

1. Save the boot logs, service records and telemetry before intervening, where practical.
2. Check dependencies separately from application health and establish a known recovery point.
3. Reproduce the delayed dependency in an approved, isolated test and watch how the workloads recover.
4. Check service readiness, fresh logs, expected metrics and actual alert delivery independently.
5. Record anything that can't be verified and stop or escalate rather than assume recovery.

The September [public source matrix](../infrastructure/observability/SOURCE-MATRIX.md) describes the earlier baseline. The November investigation and recovery record are reconstructed here without the original logs, private environment details or access procedures. The incident remains open.
