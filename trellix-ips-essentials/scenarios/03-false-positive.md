# Scenario: Suspected false positive

**When to use it.** A legitimate business flow alerts, or is blocked, and someone asks for an exception.

**Symptom.** A high-severity signature fires on traffic the application team describes as normal.

**Severity in production.** Medium, but High when the signature is blocking a business service.

## Read-only checks, in order

1. Open the alert in the Attack Log; read Summary, Matched Signature, Layer 7 and Reference.
2. Export or view the packet capture.
3. Correlate with application, WAF, proxy and endpoint logs for the same flow and time.
4. Check what changed in the application or its version.
5. Confirm the response: blocking or alerting.

## Decision path

- Business flow confirmed benign and the signature is generic → narrow exception with an owner and an expiry.
- Blocking causes an outage → detection-only for that signature in a change window, plus a compensating control.
- Signature matches clearly unrelated traffic → vendor case with captures.
- Cannot confirm benign → do not create an exception; escalate.

## Least disruptive action

Narrow ignore rule or detection-only for one signature. Never a global policy change for one flow.

## Approval and stop condition

- **Approval:** Exception creation: security owner approval, recorded with reason and expiry date.
- **Stop:** The only workable scope is any-to-any, or a whole subnet.

## Rollback

Remove the exception; alerts return.

## Validation (both halves)

- **Service:** The business flow works.
- **Inspection:** Other signatures still fire on the same segment.

## Evidence to keep

Capture, application logs, exception definition, approval, expiry and review date.

## Reference

Manage Ignore Rules; Alert details; Sensor response actions.

---

Documentation-verified; not independently lab-tested. Part of the Trellix IPS Essentials free starter kit by SecOps Template Lab.
