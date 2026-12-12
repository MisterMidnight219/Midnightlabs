# Observatory — service degradation and fault isolation

**Evidence class:** Reconstruction of operational evidence; historical checkpoint, 2026-11-24.  
**Status:** Immediate failure mechanism corroborated; recovery acceptance open.

The centralized metrics and logging platform had a documented [September operational baseline](../infrastructure/observability/AUDIT-2026-09-21.md). That baseline is not evidence of continued availability after a later reboot.

## Investigation

Retained scrape history, boot records, service readiness, and workload startup errors were compared. Metrics collection resumed but several other components failed to initialize. The evidence established an ordering failure: a required network prerequisite was not available when workloads attempted to start. Availability of the dependency later did not, by itself, establish application recovery.

The startup records corroborated the immediate failure mechanism. An upstream outage explanation was reported by the operator but not independently verified; it is not presented as root cause. A successful scrape timestamp is not the last log-ingestion timestamp. The records did not establish buffering, replay, permanent loss, or alert receipt.

## Transferable verification checklist — planned

1. Preserve boot, service and telemetry evidence before intervention where practical.
2. Check dependency readiness separately from application health; establish a known recovery point.
3. In an approved isolated window, reproduce delayed prerequisite availability and verify controlled recovery.
4. Verify component readiness, fresh representative logs, expected metric coverage, and actual operator notification independently.
5. Document evidence gaps and stop or escalate when recovery cannot be demonstrated.

The September [public source matrix](../infrastructure/observability/SOURCE-MATRIX.md) describes the baseline. November findings are reconstructed from a dated private investigation and recovery-verification record; no raw runtime logs, environment details, or deployment access procedures are included. These are engineering findings, not a claim that the underlying incident is closed.
