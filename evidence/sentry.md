# Sentry — automating backups

**Evidence class:** Reconstruction of operational evidence, 2026-11-30.  
**Status:** Recorded manual tasks succeeded. Scheduling, retention and an isolated restore still need testing.

The November review checked the deployed automation, Ansible/Semaphore task records and archive metadata from separate observations. Several tasks successfully collected and verified network configuration backups. Another found an encrypted archive that already existed, verified it and skipped publishing a duplicate. Guest-backup tasks also completed successfully.

The records still include earlier failures. A later successful run doesn't erase them, and a successful task isn't the same as knowing that the archive can restore the service.

## What can be verified

- Configuration backups can be automated without storing the sensitive files in Git.
- A completed task and an intact archive are separate checks from a working restore.
- Skipping a duplicate is useful only if the existing file has been checked.
- Finding an archive with read-only access doesn't prove that a new backup was taken.

## What to test next — planned

1. Agree on the scope, expected files and independent recovery requirements.
2. Run an approved collection against synthetic or recoverable data. Record the result and check its integrity without publishing raw logs.
3. Check repeat runs, stale or missing files, custody, retention and whether the scheduler works.
4. Restore in an approved, isolated environment and check that the recovered system actually works.

The November records establish successful manual runs, not dependable unattended operation or complete restore coverage. See [Index Prime](index.md) for the storage and archive integrity work. Automation identities, access mechanisms, schedules, destinations, task IDs and archive contents stay private.
