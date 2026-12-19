# MCP Server Security Audit 2026 — Free Sample

A static source scan of 20 widely used open-source MCP servers, with manual verification of the highest-severity alerts, the 20-repo grade table, the 12-point pre-install gate, and a five-line CI check.

- **Read online:** [`MCP_Server_Security_Audit_2026_Free_Sample.md`](MCP_Server_Security_Audit_2026_Free_Sample.md)
- **PDF:** [`MCP_Server_Security_Audit_2026_Free_Sample.pdf`](MCP_Server_Security_Audit_2026_Free_Sample.pdf)

## Key numbers

| Metric | Value |
| --- | --- |
| Repositories scanned | 20 (17 code-gradeable, 3 Go/Rust not graded) |
| Files scanned | 3,194 |
| Total findings | 45 (C 2 · H 11 · M 17 · L 15) |
| CRITICAL/HIGH checked by hand | 13 → 11 false positives, 1 real, 1 partial |
| Verified grades | A 13 · B 4 · – 3 |
| Most widespread real pattern | unpinned `npx -y` / `uvx …@latest` — 6 findings in 4 repos |

## Limits

Go (2) and Rust (1) repositories were not code-graded. No dependency CVE scan. Popularity-weighted sample — do not generalise the ratios. Snapshot: 2026-12-16 commits. Static analysis only; no live servers or endpoints were touched.

## Full report

The full 12-page report (20-repo scan table, top 10 findings with file:line, triage ledger, reproduction commands, CI snippets) is on Gumroad:
**https://secopstemplatelab.gumroad.com/l/mcp-audit-2026-full-report ($9)**

## Licence

Free sample: share unmodified with attribution; no resale. Full report: one-organisation internal evaluation licence. © 2026 SecOps Template Lab.
