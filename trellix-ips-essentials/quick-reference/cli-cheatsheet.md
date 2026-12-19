# Trellix IPS Sensor CLI Quick Reference

Verified command syntax for the NS-series Sensor command line, with the role that may run it, the output fields that matter and the next step when a field looks wrong. Documentation-verified for the 11.1.x line; not lab-tested.

## How to use this card

- Type `commands` for the full list available to your role, and `?` for help on any command.
- The prompt looks like `intruShell@<sensor-name>` on many builds; do not read the prompt as a version indicator.
- Commands marked DISRUPTIVE interrupt inspection, connectivity or both. They need an approved change, a named approver and a validation test.

| Class | Meaning | Who approves |
| --- | --- | --- |
| READ_ONLY | Shows state, changes nothing | No approval needed |
| DIAGNOSTIC | Runs a check that may add load | Team lead for production |
| CHANGE | Alters configuration, reversible | Change record |
| DISRUPTIVE | Interrupts channels, software or connectivity | Change approval plus business validation |

## Identity and configuration

```text
show
```

Prints sensor info, network config and Manager config. Read: System Name, System Uptime, System Type, Software Version, Hardware Version, MGMT port link status, IP address, netmask, default gateway, Manager IP and the channel ports.

| Field | Normal | Investigate when |
| --- | --- | --- |
| MGMT port Link Status | link up | link down: cabling, switch port, optics |
| Software Version | the version you deployed | unexpected version: interrupted upgrade |
| Manager IP addr | the current Manager | an old or decommissioned Manager address |
| Install / Alert / Logging TCP Port | 8501 / 8502 / 8503, or 8506 / 8507 / 8508 with CA-signed certificates | a port that does not match the certificate model in use |

Related: `show mgmtcfg`, `show mgmtport`, `show sbcfg`, `show doscfg` (DIAGNOSTIC, named in the vendor Sensor-Manager connectivity case).

## Health

```text
status
```

Prints system status, signature status, Manager communications, alert counters and, on newer builds, FIPS and SSH/console access state.

| Field | Normal | Next step if not |
| --- | --- | --- |
| System Initialized | yes | Wait for initialization; if it persists, `show sensor health` |
| System Health Status | good | `show sensor health` for the failing component |
| Layer 2 Status | normal (IDS/IPS) | Check port mode and bypass state |
| Installation Status | completed | Stuck "opening channel" means trust or network, not policy |
| Signature Version | the version deployed from the Manager | Signature deployment case |
| Trust Established | yes | Shared secret or certificate mismatch |
| Alert / Log / Authentication Channel | up | `checkmanagerconnectivity` |
| Last Error | empty | Read it literally: key mismatch is not a network fault |

```text
show sensor health
```

Per-component health strings. One bad component narrows the case; several bad just after a reboot usually means the Sensor is still initializing.

```text
checkmanagerconnectivity
```

Three blocks: trust, IP connection plus channel states, and Manager port reachability (install/alert/logging ports OPEN). Use it to separate trust problems from network problems.

## Events and interfaces

```text
show eventlog 20
show eventlog all
show netstat
show intf <interface>
```

- `show eventlog` shows timestamped Sensor events, for example link state changes. It is the fastest proof that a port flapped at the same moment the throughput dropped.
- `show netstat` shows the management-port socket table. Look for established sessions to the Manager on the expected ports, and for resets that suggest an intermediary idle timeout.
- `show intf` gives interface counters where the build provides it; confirm interface naming on your model.

## Allow and block hash lists

```text
show ab stats
```

Shows the status of the allow/block hash list push. The Manager pushes changes about every five minutes; a manual signature push is not required.

## Channels (DISRUPTIVE)

```text
disconnectalertandpktlogchannels
reconnectalertandpktlogchannels
```

Documented vendor guidance for a channel that is down while ports are open. Run them as a pair, in a change window, only after the network path is proven healthy. A key mismatch is not a channel problem: fix the key first.

## Trust and registration (CHANGE)

```text
set sensor name <name>
set manager ip <A.B.C.D>
set sensor ip <A.B.C.D> <mask>
set sensor gateway <A.B.C.D>
set sensor sharedsecretkey
show
```

The name and the shared secret must match the Manager entry exactly. The secret is 8 to 25 ASCII characters and case-sensitive. Finish with `show` and then `status` (trust established).

## Password and restart

```text
passwd
reboot
```

`passwd` is CHANGE. `reboot` is DISRUPTIVE: the Sensor leaves the datapath, the L2 link renegotiates and, depending on the peer devices, the interruption can last from seconds to more than a minute. A full reboot is mandatory after a software upgrade on NS-series Sensors when SSL decryption is enabled.

## Deinstall (DISRUPTIVE, last resort)

```text
deinstall
```

Removes the Sensor's Manager relationship. Required in the documented database restore procedure for configuration tables, followed by `set sensor sharedsecretkey` to re-establish trust. Never a troubleshooting step.

## Role availability (from the vendor role matrix)

| Command | Updater | Maintainer | ReadOnly | ReadWrite | Admin |
| --- | --- | --- | --- | --- | --- |
| commands | Y | Y | Y | Y | Y |
| checkmanagerconnectivity | N | N | N | N | Y |
| disconnectalertandpktlogchannels | N | Y | N | Y | Y |
| reconnectalertandpktlogchannels | N | Y | N | Y | Y |
| reboot | Y | Y | N | Y | Y |

## Ten-second triage

1. `status` — initialized, health, trust, channels, signature version.
2. `show` — Manager IP and port model.
3. `checkmanagerconnectivity` — trust versus network versus channel.
4. `show sensor health` — which component.
5. `show eventlog 20` — what happened, and when.

Record each output with a timestamp before you change anything.

## Sources

- status, show, show sensor health, show eventlog, show netstat, checkmanagerconnectivity, Role and CLI command matrix, IPS CLI enhancements. Full URLs are in the Official Source Register (Appendix A of the playbook).

Independent educational resource by SecOps Template Lab. Not affiliated with, sponsored by or endorsed by Trellix. Validate every command against your hardware, software version and licence before use.
