# Palo Alto NGFW CLI Quick Reference

_Documentation-verified; not independently lab-tested. Confirm syntax on your release with `?` before scripting._

Twenty-four commands that answer most operational questions without changing anything. `R` = read-only, `D` = diagnostic load (may consume CPU, disk or expose data), `X` = disruptive and out of scope for this free kit.

## Identity and version

| Command | Class | What it answers | Notes |
| --- | --- | --- | --- |
| `show system info` | R | Model, serial, software version, uptime, content versions | An unexpected uptime is a finding before it is a curiosity |
| `show clock` | R | Device time, timezone, NTP synchronization | Log correlation depends on this |
| `request license info` | R | Active subscriptions and expiry | Licensing is not the same as support entitlement |
| `show system software status` | R | Installed and available software and content | A downloaded image that nobody approved is a finding |

## Health

| Command | Class | What it answers | Notes |
| --- | --- | --- | --- |
| `show system resources` | R | MP/DP CPU, memory, load average | Management plane load does not describe forwarding capacity |
| `show running resource-monitor` | R | Recent resource history | Use the trend, not the last line |
| `show system disk-space` | R | Partition usage | Watch the log partition first |
| `show system environmentals` | R | Temperature, fans, power supplies | A failed PSU is a support case, not a mystery |
| `show high-availability all` | R | HA role, peer state, link and sync state | Read it on both peers |
| `show high-availability path-monitoring` | R | Path monitoring state | Explains flapping failovers |
| `show jobs all` | R | Commit, push and update job results | Read the first error line, not the summary |
| `show logging-status` | R | Whether each log type is written and forwarded | Forwarding disabled is a silent evidence gap |

## Traffic and sessions

| Command | Class | What it answers | Notes |
| --- | --- | --- | --- |
| `show session info` | R | Session count, maximum, setup and teardown rates | "Sessions in full" non-zero means new sessions are refused |
| `show session all filter source <ip> destination <ip>` | R | Whether a specific flow is tracked | Keep the filter narrow on a busy device |
| `show session id <id>` | R | Detail for one session | The link between a log entry and the session |
| `show interface all` | R | Link state and negotiated speed | Up does not mean forwarding |
| `show counter interface all` | R | Per-interface errors | CRC errors increasing = physical layer |
| `show arp all` | R | Layer-2 resolution | Persistent incomplete entries point to L2, not policy |

## Policy, NAT and routing

| Command | Class | What it answers | Notes |
| --- | --- | --- | --- |
| `test security-policy-match ...` | R | Which rule matches a flow | Use the five-tuple from the log, not from the ticket |
| `show running security-policy` | R | Effective policy set | Treat the output as sensitive |
| `show running nat-policy` | R | Effective NAT rules and order | Order explains most NAT surprises |
| `show routing route` | R | Routing table per virtual router | The table is not the forwarding table |
| `test routing fib-lookup virtual-router <vr> ip <ip>` | R | Egress interface and next hop | Separates routing from policy |
| `show counter global filter delta yes severity drop` | D | What is being dropped and why | The counter name usually names the mechanism |

## How to read a command's output without over-reading it

1. **One field is not a conclusion.** `action allow` does not mean the flow worked; `Application: incomplete` does not mean the firewall is broken; a reset does not identify who sent it.
2. **Sample twice when the value is cumulative.** Error counters and global counters are cumulative; compare two samples a minute apart.
3. **Keep the timezone straight.** A correct log with a wrong timezone produces a wrong timeline.
4. **Record the command, the filter and the time.** An observation without them cannot be reproduced.

> warning: Use `?` at any prompt to confirm syntax before you script it. This reference is documentation-verified, not lab-tested on your release, and parameter availability differs between PAN-OS versions and platforms.
