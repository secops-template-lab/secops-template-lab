# Traffic is denied by policy

**Symptom.** The traffic log shows `action deny`, with rule `interzone-default` (implicit deny) or an explicit deny rule.

## Ask first

- Which rule name appears, and is it the implicit default or an explicit rule?
- Which zone pair does the log show, and is that what you assumed?
- Has anything changed in the policy in the last 24 hours?
- Is the destination zone the post-NAT zone?

## Likely causes

1. Wrong source or destination zone in the rule.
2. Application mismatch: the rule names the intended application, the session is identified as `ssl` or `incomplete`.
3. The rule sits below a broader deny.
4. The object was updated but the rule still references the old object.
5. Intrazone traffic hitting an explicit intrazone deny (intrazone is allowed by default unless a deny exists).

## Read-only checks

```
> test security-policy-match application ssl from trust to untrust source 192.0.2.10 destination 198.51.100.20 destination-port 443 protocol 6
> show running security-policy
```

Use the five-tuple from the log entry, not from the ticket.

## Decision

- The test returns the implicit deny: the rule does not cover the flow. Check zone, address, application and order in that sequence.
- The test returns an explicit deny: the deny is doing its job. The request needs a policy decision, not a workaround.
- The test returns the allow rule but the session is denied: the real flow differs from the request (port, application, decryption state).

## Stop

Stop if the fix would place a rule above a documented block, or above an emergency access rule.

_Full case (TS-02) in the paid playbook adds evidence requirements, approval rules, rollback and post-recovery verification._
