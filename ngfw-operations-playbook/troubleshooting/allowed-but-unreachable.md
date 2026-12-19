# Policy allows the traffic but the application fails

**Symptom.** The traffic log shows `action allow` with the right rule, but the user still cannot work.

**Ask first.** Which direction has bytes? Does the server see the connection? Was NAT applied? Is the return path through the same firewall?

**Likely causes.** Missing return path; destination NAT pointing at the wrong server or port; source NAT not applied; server rejecting; MTU black hole.

**Read-only checks.**

```
> show session all filter source 192.0.2.10 destination 198.51.100.20
> test routing fib-lookup virtual-router default ip 192.0.2.10
```

Open the session and read `NAT Source`, `NAT Destination`, and bytes in each direction.

**Decision.** Bytes sent only and the server sees the connection → return path. Bytes sent only and the server sees nothing → NAT or routing. Bytes both ways but tiny → application layer (TLS, MTU, authentication).

**Stop.** Do not add a second NAT rule to compensate for a return-path problem; it hides the cause and creates a second one.
