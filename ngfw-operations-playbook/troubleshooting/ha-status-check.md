# HA peer status check

**Symptom.** The peer is reachable, but configuration or session synchronization is not complete, and a failover would not be safe.

**Ask first.** Are HA1 and HA2 up? Did a commit succeed locally and fail on the peer? Did the peers run different versions at any point? Is the peer suspended after maintenance?

**Likely causes.** HA link failure; version mismatch; peer in a suspended state; a configuration the peer cannot commit (missing licence or feature); peer hardware fault.

**Read-only checks.**

```
> show high-availability all
> show high-availability path-monitoring
> show jobs all
```

Read the same commands on the peer.

**Decision.** Links down → physical or interface configuration. Links up, peer `initial` → negotiation settings. Links up, peer `tentative` → synchronization failing; read the peer's commit and system log. Version mismatch → finish the upgrade on both peers first.

**Stop.** Do not force a failover to "test" while the peers are not synchronized. The test will succeed in proving that failover is unsafe.
