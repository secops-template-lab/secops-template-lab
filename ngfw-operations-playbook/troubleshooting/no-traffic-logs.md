# No traffic logs for a failing flow

**Symptom.** A user cannot reach an application. The traffic log shows nothing for the source/destination pair, even with a wide filter.

**Ask first.** Which exact client address? Which destination does the client resolve? Is the firewall the client's gateway for that destination? Does the client see a timeout or a refusal? Is the correct vsys selected?

**Likely causes, in order.** Traffic never reaches the firewall; the client is using a different destination; logging is disabled on the matching rule; the flow is handled by another vsys or HA peer; the filter is wrong.

**Read-only checks.**

```
> show session all filter source 192.0.2.10 destination 198.51.100.20
> show counter global filter delta yes severity drop
> show logging-status
```

**Decision.** No session and a capture at ingress shows nothing → the problem is upstream. Packets arrive but no session → look at the drop counters. Session exists but no log → logging option on the rule, then log forwarding.

**Stop.** Stop and escalate if packets arrive, no drop counter increments and no session is created: that pattern needs a support case, not more changes.
