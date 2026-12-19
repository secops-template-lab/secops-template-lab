# SecOps Template Lab — Free Field Kits

Practical, documentation-verified security operations material you can open in the middle of a shift, not a product tour. This repository holds the **free samples** from SecOps Template Lab: five field kits for MCP server security, Palo Alto NGFW operations, Trellix IPS, patch prioritisation, and a four-page command cheat sheet.

Paid editions (full reports, playbooks, workbooks and datasets) are on Gumroad:
**https://secopstemplatelab.gumroad.com**

---

## What is in this repository

| Kit | What you get here, free | Folder | Paid edition |
| --- | --- | --- | --- |
| **MCP Server Security Audit 2026** | Static scan of 20 widely used open-source MCP servers (3,194 files, 45 findings, 11 of 13 Critical/High alerts were false positives on review), the 12-point pre-install gate, and a 5-line CI gate. Markdown + PDF. | [`mcp-audit/`](mcp-audit/) | [Full 12-page report — $9](https://secopstemplatelab.gumroad.com/l/mcp-audit-2026-full-report) |
| **Palo Alto NGFW Operations & Troubleshooting Playbook** | 24 read-only CLI commands, GUI navigation map, daily health-check workbook (XLSX), incident triage ladder, five troubleshooting notes, a filled sample change plan (PDF), synthetic traffic logs, and the official reference list. | [`ngfw-operations-playbook/`](ngfw-operations-playbook/) | [Full playbook — $29](https://secopstemplatelab.gumroad.com/l/ngfw-operations-playbook) |
| **Trellix IPS Essentials** | Sensor CLI/GUI references, daily health-check workbook, five troubleshooting scenarios, 40 synthetic policy records, 100 synthetic attack events, an offline inspector demo, and a 4-minute audio preview. | [`trellix-ips-essentials/`](trellix-ips-essentials/) | [Full toolkit — $19](https://secopstemplatelab.gumroad.com/l/trellix-ips-toolkit) |
| **PatchTriage free sample** | 100 recent CISA KEV entries joined with NVD (CVSS, CWE, affected ranges) and endoflife.date — one row per CVE, as JSONL and CSV, with a JSON Schema. | [`patchtriage-free-sample/`](patchtriage-free-sample/) | [PatchTriage Starter — $19](https://secopstemplatelab.gumroad.com/l/patchtriage-starter) |
| **AI & SecOps Quick Cheat Sheet 2026** | Four A4 pages: the MCP pre-install gate, 16 NGFW read-only commands, the IPS sensor fields worth memorising, and a symptom → first command table. | [`ai-secops-cheat-sheet-2026/`](ai-secops-cheat-sheet-2026/) | [Cheat sheet — $0+ (free, pay what you want)](https://secopstemplatelab.gumroad.com/l/ai-secops-quick-cheat-sheet-2026) |

The Gumroad free listings mirror these files, so you can also grab them from the product pages: [MCP free sample](https://secopstemplatelab.gumroad.com/l/mcp-audit-2026-free-sample) · [NGFW starter kit](https://secopstemplatelab.gumroad.com/l/ngfw-operations-starter-kit) · [Trellix essentials](https://secopstemplatelab.gumroad.com/l/trellix-ips-essentials-free) · [PatchTriage free sample](https://secopstemplatelab.gumroad.com/l/patchtriage-free-sample).

---

## Where to start

- **Rolling out MCP servers?** Read [`mcp-audit/MCP_Server_Security_Audit_2026_Free_Sample.md`](mcp-audit/MCP_Server_Security_Audit_2026_Free_Sample.md). Apply the 12-point gate before a server goes into a company AI client, and add the five-line CI gate if the repository holds MCP server code.
- **A firewall ticket just landed?** Start with [`ngfw-operations-playbook/troubleshooting/`](ngfw-operations-playbook/troubleshooting/), pick the symptom, and follow the read-only checks in order. The [`quick-reference/incident-triage.md`](ngfw-operations-playbook/quick-reference/incident-triage.md) ladder tells you when to stop and escalate.
- **IPS sensor looks wrong?** [`trellix-ips-essentials/scenarios/`](trellix-ips-essentials/scenarios/) covers a disconnected sensor, a signature deployment failure, false positives, a port down, and an unexpected bypass.
- **Building tonight's patch list?** The [`patchtriage-free-sample/`](patchtriage-free-sample/) data shows the record shape, the priority bands and the fields that explain the score. Try `patchtriage_sample_100.jsonl` first.
- **Need the right command right now?** Print the [`AI & SecOps Quick Cheat Sheet 2026`](ai-secops-cheat-sheet-2026/AI_SecOps_Quick_Cheat_Sheet_2026.pdf) on one double-sided A4 sheet.

---

## How the material is built

- **Documentation-verified, not lab-tested.** Commands, menu labels and field names were read from official public vendor documentation in December 2026. Nothing here was executed against a live device or production system while it was written. Confirm syntax on your own release before you script or automate anything.
- **Synthetic data only.** Every address is an RFC 5737 documentation range (`192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24`, `2001:db8::/32`), every domain is a reserved example domain, and every organisation, host and event is fictional. No customer, employer or personal data is included.
- **Public source only.** The MCP audit cloned public GitHub repositories at a fixed commit and scanned them offline. No live servers or endpoints were touched, and no client data was used.
- **Snapshot dates matter.** The MCP audit is a 2026-12-16 snapshot; the Trellix and NGFW material was verified against documentation on 15 December 2026; PatchTriage was built from the CISA KEV catalog of 2026-12-11. Re-check versions and vendor advisories before relying on a version-specific statement.

## Formats

Markdown · PDF · Excel (XLSX) · CSV / JSONL · HTML · MP3. Everything opens offline; no account and no email gate is required.

## Licence and reuse

Each kit keeps its own licence inside its folder — read it before reusing anything:

- `trellix-ips-essentials/LICENSE` — MIT (free starter kit)
- `ngfw-operations-playbook/LICENSE` — free for internal evaluation and use inside one organisation; no redistribution or resale
- `mcp-audit/` — you may share the free sample unmodified with attribution; do not resell it
- `patchtriage-free-sample/NOTICES.md` — upstream licence obligations for NVD, CISA KEV, CVE and endoflife.date
- `ai-secops-cheat-sheet-2026/` — personal and internal team use; do not resell or redistribute the file

No paid-edition files are included in this repository. Paid editions carry their own licence and are sold only through Gumroad.

## Independent work and disclaimer

This is independently developed educational and operational material from **SecOps Template Lab**. It is not affiliated with, sponsored by, or endorsed by Palo Alto Networks, Trellix, McAfee, CISA, NVD, or any other vendor or organisation named. Product names and trademarks belong to their respective owners and are used only for accurate descriptive identification.

Nothing here is legal, compliance, audit or risk-acceptance advice. You are responsible for validating every procedure against your own hardware, software version, licences and change-approval process before use in production.

## Corrections

Corrections are welcome as issues: include the file, the release or version you checked, and the official source that supports the correction. Do not paste real configuration, addresses, hostnames, captures, credentials or personal data into an issue.

---

**SecOps Template Lab** · Store: https://secopstemplatelab.gumroad.com · YouTube: [@SecOpsTemplateLab](https://www.youtube.com/@SecOpsTemplateLab)
