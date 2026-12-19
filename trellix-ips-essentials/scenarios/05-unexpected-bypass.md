# Scenario: Unexpected bypass (traffic flows, inspection does not)

**When to use it.** Traffic passes but no alerts appear for a segment that should be inspected.

**Symptom.** No business complaint at all — which is exactly why this one is dangerous.

**Severity in production.** Critical for security, invisible for business.

## Read-only checks, in order

1. Port state and failover/bypass indicators.
2. `status` and `show sensor health`.
3. `show eventlog 20` and the fault log.
4. External fail-open kit status and SNMP trap history.
5. Whether an administrator disabled a port or moved a cable.

## Decision path

- Bypass caused by a Sensor failure → recover the Sensor, confirm inspection resumes automatically.
- Bypass caused by a human action → restore the configuration with approval.
- Kit lost heartbeat → hardware and power investigation on the kit.
- Mechanism unclear → treat as an active gap and escalate.

## Least disruptive action

Restore inspection. Do not leave the segment bypassed until the next business day.

## Approval and stop condition

- **Approval:** Restoring the inline path: emergency change approval if there is business-impact risk.
- **Stop:** Restoring inspection would interrupt a business-critical flow and no window exists — escalate with a written risk acceptance.

## Rollback

If restoring inspection breaks traffic, revert and re-open the case; keep the gap documented.

## Validation (both halves)

- **Service:** Traffic unaffected.
- **Inspection:** Alerts appear for known traffic; counters move; the gap window is recorded.

## Evidence to keep

Timeline of the gap, mechanism, configuration, administrator actions, evidence of missing alerts.

## Reference

Fail-open or fail-closed functionality; Types of fail-open; Evaluation of fail-open modes.

---

Documentation-verified; not independently lab-tested. Part of the Trellix IPS Essentials free starter kit by SecOps Template Lab.
