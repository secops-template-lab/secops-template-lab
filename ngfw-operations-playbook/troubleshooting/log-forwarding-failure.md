# Log forwarding stops

**Symptom.** The collector receives nothing from the firewall, while the firewall still shows logs being generated locally.

## Ask first

- Which log types are missing: all, or one?
- Was the service route, collector certificate or address changed recently?
- Is the collector reachable from the management interface?
- Did log volume change sharply just before it stopped?

## Likely causes

1. Service route unreachable for the syslog destination.
2. Collector refusing the connection (ACL, wrong port).
3. TLS validation failure after a certificate change.
4. Forwarding profile detached from the rule or zone.
5. Collector overwhelmed and dropping.

## Read-only checks

```
> show logging-status
> show system services
> show jobs all
```

GUI: `Device > Server Profiles > Syslog`, `Device > Setup > Services > Service Route Configuration`, `Objects > Log Forwarding`.

## Decision

Service route first, then collector reachability, then TLS, then profile attachment, then volume. A forwarding profile that exists is not evidence that the collector received anything.

## Stop

Do not disable forwarding for other log types to isolate the problem during an incident; you will lose the evidence you need for the incident itself.

_Full case (TS-21) in the paid playbook adds evidence requirements, stop conditions and post-recovery verification._
