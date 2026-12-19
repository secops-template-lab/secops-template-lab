# Incident triage

_See Figure 6 in the paid playbook for the diagram._

Before the individual cases, apply the ladder. It resolves a surprising share of tickets without any further tooling, because it stops the engineer from starting in the wrong layer.

1. **Is the traffic reaching the firewall at all?** If there is no session and no log, the answer is upstream: routing, switching, the client's own stack, or the wrong address.
2. **Is the firewall permitting it?** Rule, zone, application, order, profile.
3. **Is the firewall forwarding it?** Route, NAT, egress interface, next hop.
4. **Is the return path working?** Asymmetry, NAT on the return, upstream routing.
5. **Is the application behaving?** Server, TLS, MTU, application dependency.
6. **Is the device healthy?** CPU, sessions, disk, HA.

> warning: Never infer a root cause from a single log field. `action allow` does not mean the flow worked; `Application: incomplete` does not mean the firewall is broken; a reset does not identify who sent it. Each of those is a symptom with at least two plausible causes, and the case that follows exists to separate them.

## Case index

| Case | Symptom |
| --- | --- |
| TS-01 | No traffic logs for a flow |
| TS-02 | Policy deny (explicit or implicit) |
| TS-03 | Allowed but the application is unavailable |
| TS-04 | Application identified as incomplete |
| TS-05 | TCP reset of unknown origin |
| TS-06 | Sessions aged out |
| TS-07 | Asymmetric routing and missing return traffic |
| TS-08 | Source NAT wrong or missing |
| TS-09 | Destination NAT to the wrong server |
| TS-10 | Interface down or ARP failure |
| TS-11 | CRC errors and packet loss |
| TS-12 | MTU and fragmentation |
| TS-13 | Management interface unreachable |
| TS-14 | SSH access fails |
| TS-15 | Management plane CPU high |
| TS-16 | Data plane CPU high |
| TS-17 | Session table exhaustion |
| TS-18 | Commit fails |
| TS-19 | HA peer unavailable or not synchronized |
| TS-20 | Suspected administrative compromise |
| TS-21 | Log forwarding stops |
| TS-22 | SNMP polling or traps fail |
| TS-23 | IPsec tunnel down |
| TS-24 | Licence or certificate expiry |
