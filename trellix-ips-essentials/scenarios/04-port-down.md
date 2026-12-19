# Scenario: Monitoring port down or in the wrong mode

**When to use it.** A port shows down or in an unexpected mode, and throughput on that segment is zero or asymmetric.

**Symptom.** Physical Ports shows the port down, or up but with no counters; users report slowness or an outage.

**Severity in production.** High to Critical depending on the segment and on the configured fail mode.

## Read-only checks, in order

1. Physical Ports: state, mode and speed per port pair.
2. `show eventlog 20` for link state changes with timestamps.
3. Interface counters where the build provides them (`show intf`).
4. Peer device logs and port state.
5. Bypass state and, for an HA pair, the peer's port state.

## Decision path

- Both sides down → cable, optic or power first.
- One side down → peer device port configuration.
- Up but no traffic → confirm the traffic path before touching the port.
- Mode mismatch → correct it in a window; changing mode can interrupt traffic.
- HA pair → check the peer before changing anything.

## Least disruptive action

Cable or optic replacement in a window; configuration change only with approval and a validation test.

## Approval and stop condition

- **Approval:** Port disable/enable, mode change or cable change: approved change.
- **Stop:** The change would remove redundancy or interrupt a business-critical segment outside the window.

## Rollback

Restore the previous cabling and mode.

## Validation (both halves)

- **Service:** Traffic restored and verified from both ends.
- **Inspection:** Known traffic produces alerts; the segment actually traverses the Sensor.

## Evidence to keep

Port screenshots, event log, counter deltas, cabling photos.

## Reference

show eventlog; Connect the cables for in-line mode.

---

Documentation-verified; not independently lab-tested. Part of the Trellix IPS Essentials free starter kit by SecOps Template Lab.
