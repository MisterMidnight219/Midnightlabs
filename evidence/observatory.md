# Observatory — service degradation and fault isolation

**Evidence class:** Reconstruction of operational evidence; historical checkpoint, 2026-11-24.  
**Status:** The immediate startup failure is explained. Full recovery still needs to be verified.

The Observatory had a working [September baseline](../infrastructure/observability/AUDIT-2026-09-21.md). After a later reboot, some services started again and others did not. The earlier audit couldn't establish what was happening this time.

## What happened

The investigation compared scrape history, boot logs, service readiness and startup errors. Metrics collection came back, but some other components failed to start. The logs showed why: the workloads tried to start before a network dependency was ready. That dependency eventually became available, but its arrival wasn't proof that the applications recovered.

The operator reported a possible upstream outage. The available records didn't independently confirm it, so the immediate startup problem is understood but the underlying cause is still open.

There's another important distinction here: the last successful metrics scrape isn't necessarily the last log the system received. The records don't establish whether logs were buffered, replayed or permanently lost, or whether an operator actually received an alert.

## How to check recovery — planned

1. Save the boot logs, service records and telemetry before intervening, where practical.
2. Check dependencies separately from application health and establish a known recovery point.
3. Reproduce the delayed dependency in an approved, isolated test and watch how the workloads recover.
4. Check service readiness, fresh logs, expected metrics and actual alert delivery independently.
5. Record anything that can't be verified and stop or escalate rather than assume recovery.

The September [public source matrix](../infrastructure/observability/SOURCE-MATRIX.md) describes the earlier baseline. The November investigation and recovery record are reconstructed here without the original logs, private environment details or access procedures. The incident remains open.
