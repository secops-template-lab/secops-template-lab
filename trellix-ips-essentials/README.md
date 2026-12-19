# Trellix IPS Essentials — Free Starter Kit

Practical, documentation-verified starting material for Trellix IPS (formerly McAfee Network Security Platform, NSP) operators. Built for the first hour of a shift, not for a certification exam.

**Documentation-verified; not independently lab-tested.** Every procedure was read from official Trellix documentation on 15 December 2026 and covers the 11.1.x line. None of it was executed against a live Manager or Sensor while it was written. Validate in your own environment.

## The customer problem

Most IPS teams do not fail because they lack documentation. They fail because the first ten minutes of a fault are spent looking for the right page, guessing which command answers the question, and rebooting something to see whether it helps. This kit removes that ten minutes.

## What is in the kit

| File | What it is | Why it helps |
| --- | --- | --- |
| `Daily_Health_Check.xlsx` | Daily, weekly and monthly check workbook with text status values | One row per device per day, ten minutes, evidence you can hand over |
| `quick-reference/CLI_Quick_Reference.pdf`, `.html`, `cli-cheatsheet.md` | Verified Sensor commands, role availability, fields that matter | Stops the guesswork between status, show and checkmanagerconnectivity |
| `quick-reference/IPS_GUI_Navigation_Reference.pdf`, `gui-navigation.md` | Manager pages by task, role and risk | Finds the page even when a label moved between releases |
| `scenarios/` | Five troubleshooting scenarios: disconnected sensor, signature deployment failure, false positive, port down, unexpected bypass | Read-only-first method, stop conditions and approval gates |
| `Synthetic_Policy_Sample.csv` | 40 synthetic policy records | Practise a policy review without touching production data |
| `Synthetic_Attack_Events.csv` | 100 synthetic attack events | Practise event triage on documentation ranges |
| `demo/offline-inspector-lite.html` | The analyzer engine running on the synthetic data | See how the paid review queue works before buying anything |
| `Audio_Preview.mp3` + transcript | 4 minutes 12 seconds, English, mono | Listen to the method on a commute |

## How to use it on a shift

1. Open `Daily_Health_Check.xlsx` and fill one row per device for the day. Status words: OK, WATCH, ACTION, NOT CHECKED.
2. For anything that is not OK, open the matching file in `scenarios/` and follow the read-only checks in order.
3. Use `CLI_Quick_Reference.pdf` at the console. Use `GUI_Navigation_Reference.pdf` when you need the page name for a change record.
4. Before any disruptive action, write the stop condition and get the approver's name. If you cannot name both, you are not ready to act.

## Verified version scope

| Component | Version verified for this edition |
| --- | --- |
| IPS Manager software | 11.1.7.168 |
| NS-series Sensor software | 11.1.5.167 |
| Signature set | 11.10.38.3 |
| Snort engine | 3.2.3 |

Menu labels, status strings and port numbers change between releases. If the screen in front of you does not match, check the release notes for your exact build before you act.

## Limitations, stated plainly

- No lab testing. No customer environment was used. All examples are synthetic.
- Documentation ranges only: RFC 5737 addresses (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`) and `example.com` hostnames.
- Signature identifiers (`SYN-xxxx`) and CVE values (`CVE-2099-*`) in the sample data are fictional placeholders and must never be read as real vulnerability identifiers.
- Accessibility: the HTML and workbook use headings, table headers, labelled controls and text status values. No screen-reader user has tested them yet, and no formal conformance claim is made.
- The audio is a machine-generated English narration. It is a reading of the written transcript, not a human recording.

## Official references

The sources behind every verified statement are listed in `references/official-sources.md`, with the documentation path and the date shown on each page.

## Audio

`Audio_Preview.mp3` is 4 minutes 12 seconds, 44.1 kHz, 128 kbps, mono, measured at -18.6 LUFS integrated and -1.1 dBTP true peak. `Audio_Preview_Transcript.txt` is the exact script.

## Licence

MIT for the free kit. See `LICENSE`. The paid toolkit has its own licence.

## Disclaimer

Independent educational and operational resource. Not affiliated with, sponsored by, or endorsed by Trellix. Product names and trademarks belong to their respective owners. See `DISCLAIMER.md`.
