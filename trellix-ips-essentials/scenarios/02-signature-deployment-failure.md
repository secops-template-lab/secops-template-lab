# Scenario: Signature or configuration deployment fails

**When to use it.** Deploy Pending Changes fails, stays at Sync required, or a background task reports Failed.

**Symptom.** Device status does not reach Synchronized; the fault log or task detail carries an error string.

**Severity in production.** High. Protection content is not what was approved.

## Read-only checks, in order

1. Background Tasks: task ID, retry count, exact error text.
2. Faults log for the device.
3. `status` and `show sensor health` — is the Sensor healthy enough to accept content?
4. `show` — Manager and Sensor versions.
5. Pending change list — what else is queued?
6. Whether the same version succeeded on an identical model.

## Decision path

- Device not trusted → sensor disconnected scenario first.
- Manager/Sensor version mismatch → align versions per the compatibility rule (Manager at least as new as the Sensor).
- Health degraded → health scenario first.
- Error names a reason code (for example Reason 42) → record it verbatim, check the vendor KB, and do not generalise a private case resolution.
- Everything healthy → open a vendor case with the task log. Do not loop the deployment.

## Least disruptive action

Fix the precondition and deploy once, watched. Two failures on the same device is a stop sign, not a retry signal.

## Approval and stop condition

- **Approval:** Deployment is a standard change; a repeat after failure needs review.
- **Stop:** Two failed attempts, or any failure that leaves an HA pair on mismatched versions.

## Rollback

Keep the previous approved content; confirm the Sensor still inspects on it.

## Validation (both halves)

- **Service:** Status Synchronized, no new critical faults, traffic normal.
- **Inspection:** Alerts continue and the deployed signature version is visible in `status`.

## Evidence to keep

Exact error text, task ID, retry count, per-device version table.

## Reference

Deploy pending changes to a device; Signature sets; Utilization of the Trellix Knowledge Base (Reason 42).

---

Documentation-verified; not independently lab-tested. Part of the Trellix IPS Essentials free starter kit by SecOps Template Lab.
