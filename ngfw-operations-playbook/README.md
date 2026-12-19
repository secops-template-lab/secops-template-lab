# ngfw-operations-playbook

**SecOps Template Lab — an independent, documentation-verified operations reference for Palo Alto Networks NGFW (PAN-OS).**

This repository holds the free part of the *Palo Alto NGFW Operations & Troubleshooting Playbook*: the read-only command reference, a daily health-check workbook, five troubleshooting scenarios with decision trees, and synthetic log samples. It is written for the moment a production incident starts, not for a product tour.

- **Language:** English (en-US)
- **Scope:** PAN-OS 11.1, 11.2, 12.1, 12.2
- **Verification:** Documentation-verified against official public sources; **not** independently lab-tested
- **Data:** Synthetic only — documentation address ranges, reserved example domains, fictional organisations

## Who this is for

- Firewall administrators responsible for PA-Series and VM-Series devices
- Network security engineers writing policy, NAT and routing
- SOC analysts who receive firewall logs but do not own the configuration
- MSP and MSSP engineers operating several customer firewalls
- Auditors and change approvers who need evidence that a change was assessed and is reversible

## What you get here, free

| Item | Path | What it is |
| --- | --- | --- |
| CLI cheat sheet | `quick-reference/cli-cheatsheet.md` | 24 read-only commands with what each answers and where interpretation stops |
| GUI navigation map | `quick-reference/gui-navigation.md` | The eight interface areas and the paths used in every procedure |
| Daily health check | `quick-reference/daily-health-check.md` + `samples/daily-checklist.xlsx` | The check library and a workbook with validated status columns |
| Incident triage | `quick-reference/incident-triage.md` | The triage ladder and a case index |
| Troubleshooting notes | `troubleshooting/*.md` | Five symptom-first notes: no logs, policy deny, allowed but unreachable, HA status, log forwarding |
| Sample change plan | `samples/change-plan-sample.pdf` | A filled example of the change record, with rollback and stop conditions |
| Synthetic logs | `samples/synthetic-traffic-logs.csv` | 20 rows you can parse, filter and break without touching production |

## A worked example of the method

A user says the application is broken and the traffic log shows nothing for the flow.

1. Ask which exact client address, which destination the client resolved, and whether the client sees a timeout or a refusal.
2. Look for a session for that address pair; clear the global counters and read them with a drop-severity filter.
3. If no session exists and a capture at ingress shows no packets, the problem is upstream — not the firewall.
4. If packets arrive but no session is created, the drop counter names the mechanism.
5. If a session exists but there is no log, check the logging option on the rule, then log forwarding.
6. Stop and escalate if packets arrive, no drop counter increments and no session is created.

Every case in the paid playbook follows this shape: ask, check, decide, stop, and only then change.

## Supported and verified versions

| Branch | Status at publication (December 2026) | Covered here |
| --- | --- | --- |
| 12.2 | Current feature release | Yes |
| 12.1 | Supported | Yes |
| 11.2 | Supported | Yes |
| 11.1 | Supported | Yes |
| 11.0 and earlier | End of life | No |

Support dates come from the vendor's public End-of-Life Summary and change over time. Re-check them before you quote them.

## Official references

Every technical claim maps to a public source with an access date. See `references/official-documentation.md`. Primary sources are the vendor documentation library, the vendor security advisories, the vendor knowledge base, the CISA KEV catalogue, the FIRST EPSS API and NIST publications.

## The paid edition

The full playbook adds 19 more cases, 20 operational SOPs, 18 editable Excel workbooks, 7 Word templates, 10 synthetic datasets, an accessible HTML edition and a 25-source register.

Product page: https://secopstemplatelab.gumroad.com/l/ngfw-operations-playbook ($29)

## Independent work and disclaimer

This is an independently developed educational and operational reference. It is **not** affiliated with, sponsored by, or endorsed by Palo Alto Networks. Product names and trademarks belong to their respective owners and are used only for accurate descriptive identification.

Everything here is documentation-verified and not lab-tested. Validate every procedure against your hardware, software version, licences and operational requirements before use in production. See `DISCLAIMER.md`.

## Licence

Free for internal evaluation and use inside one organisation. Redistribution, resale and public reposting of the paid package are not permitted. See `LICENSE`.

## Contributions and corrections

Corrections are welcome as issues, especially where a command or menu path has changed in a supported release. Please include the release, the page or file, and the official source that supports the correction. Do not paste real configuration, addresses, hostnames or captures into an issue.

## Update history

See `CHANGELOG.md`.
