# GUI navigation map

**What it is.** The web interface groups work into eight areas: Dashboard, ACC, Monitor, Policies, Objects, Network, Device, and (on Panorama) Panorama.

**Why it matters.** In an incident, a wrong menu costs minutes and can cause a change in the wrong context. The map below is intentionally short: it is the set of paths used by every procedure in this book.

| Area | What you go there for |
| --- | --- |
| Dashboard | System health, resource graphs, HA state, licensing, software version, update status |
| ACC | Application, threat and URL visibility across the timeframe you select |
| Monitor | Logs (Traffic, Threat, System, Config, Authentication), Session Browser, Packet Capture, App Scope |
| Policies | Security, NAT, Decryption, Authentication, DoS Protection, QoS, Policy Optimizer |
| Objects | Addresses, Address Groups, Services, Applications, Security Profiles, Log Forwarding, Server Profiles, Certificates |
| Network | Interfaces, Zones, Virtual Routers, Virtual Wires, VLANs, IPSec Tunnels, GlobalProtect, DHCP, DNS Proxy |
| Device | Administrators, Admin Roles, Setup, Operations, Licenses, Software, Content Updates, HA, Log Settings, Server Profiles, Support |
| Panorama | Device Groups, Templates, Template Stacks, Managed Devices, Log Collectors (Panorama only) |

**How to verify.** The quickest way to confirm you are in the right context is the breadcrumb at the top of the page and the vsys/device-group selector on the left panel. Both are visible on every screen.

**Common mistakes.**
- Editing an object in the Shared scope when the rule references a vsys-local object.
- Reading a Dashboard widget that is cached and compares it against a live CLI value.
- Looking for log forwarding profiles under Device instead of Objects.

## 1.10 SSH and CLI access

**What it is.** The CLI is available on the management interface and, if permitted, on data-plane interfaces with a management profile. It has an operational mode (`>`) and a configuration mode (`#`).

**Why it matters.** Several of the most useful checks (global counters, forwarding lookup, HA diagnostics) have no complete GUI equivalent. The CLI is also the only practical way to collect evidence in a form you can paste into an incident record.

**Where you see it.** `Device > Setup > Management > Management Interface Settings` and the interface `Management Profile` control access; `Device > Administrators` controls who may use it.

**How to verify (read-only).**

```
> show system info
> show admins
```

Use `?` at any prompt to list the commands or arguments valid at that position. Use `show cli-format` (where available) or tab completion rather than guessing syntax.

**Common mistakes.**
- Granting CLI access from any source IP because "the GUI is already restricted".
- Leaving an interactive session open on a jump host after the work is done.
- Assuming the CLI session timeout matches the GUI timeout.

## 1.11 Operational mode versus configuration mode

**What it is.** Operational mode runs show/request/test/debug commands. Configuration mode edits the candidate configuration with `set`, `edit`, `delete`, `rename`, `move`, `copy` and is entered with `configure`.

**Why it matters.** Operational commands cannot break the configuration; configuration commands change it. During an incident, the safe rule is: stay in operational mode until you know what you are changing and have an approved change record.

**How to verify.**

```
> configure

_Menu labels follow PAN-OS 11.1 and later. Volume 03 of the paid playbook adds the object and policy paths used in each procedure._
