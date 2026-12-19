# Scenario: Sensor is disconnected from the Manager

**When to use it.** Device status shows no trust, or alerts stop arriving from one Sensor.

**Symptom.** `status` reports one or more channels down; the Manager shows the device without a sync state.

**Severity in production.** High. Inspection may still be running locally — do not assume it stopped, and do not assume it is running.

## Read-only checks, in order

1. `status` → trust, alert/log/auth channels, `Last Error`.
2. `show` → Manager IP and channel ports.
3. `checkmanagerconnectivity` → trust, IP connection, channel states, Manager port reachability.
4. `show sensor health` → which component is unhealthy.
5. `show eventlog 20` → recent link or trust events.
6. `show netstat` → management port sessions to the Manager.

## Decision path

- `Last Error` shows a key mismatch → correct the shared secret on both sides. Do not reset channels first.
- Trust yes, one channel down, all ports OPEN → documented channel reinitialization (disruptive).
- Manager ports closed → network, ACL or routing problem. Fix the path, not the Sensor.
- `show` shows the wrong Manager IP → correct it, then proceed per vendor guidance.
- Sensor health not good → follow the health scenario before touching connectivity.

## Least disruptive action

Correct the configuration mismatch (shared secret, Manager IP). Channel resets only after the network path is proven healthy.

## Approval and stop condition

- **Approval:** Channel reset or reboot: approved change, named approver, business validation test.
- **Stop:** Two channel resets fail, or both members of an HA pair are affected.

## Rollback

If a channel reset worsens state, stop and escalate. A reboot is the next step only with approval.

## Validation (both halves)

- **Service:** Alerts arrive in the Attack Log with fresh timestamps; deployment works again.
- **Inspection:** Real traffic produces alerts, and port counters move.

## Evidence to keep

All CLI outputs with timestamps, network path evidence, every change made and who approved it.

## Reference

Sensor-Manager Connectivity Issues; checkmanagerconnectivity; status.

---

Documentation-verified; not independently lab-tested. Part of the Trellix IPS Essentials free starter kit by SecOps Template Lab.
