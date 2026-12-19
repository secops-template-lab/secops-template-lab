# MCP Server Security Audit 2026 — Free Sample

**Static scan of 20 widely used open-source MCP servers: 45 findings, 11 of 13 Critical/High alerts were false positives, and the pre-install gate that follows.**

SecOps Template Lab · December 2026 · Free sample (v1.0)
Full report: 12 pages · 20-repo grade table · top 10 findings with file:line · reproduction commands

> Scope: public GitHub source code only, cloned at a fixed commit and scanned offline with `mcp-vet 0.3.1` (MIT, zero dependencies). No live servers, no remote endpoints, no credentials, no client data. Cost: $0.

---

## 1. At a glance

| Metric | Value |
|---|---|
| Repositories scanned | 20 (17 code-gradeable, 3 unsupported language) |
| Source files scanned | 3,194 |
| Total findings | 45 — CRITICAL 2 · HIGH 11 · MEDIUM 17 · LOW 15 |
| Grade before manual review | A 10 · B 5 · C 1 · D 1 · not graded 3 |
| Grade after reading the code | **A 13 · B 4 · not graded 3** |
| CRITICAL/HIGH alerts checked by hand | 13 → **11 false positives, 1 real, 1 partial** |
| Most widespread real pattern | Unpinned `npx -y` / `uvx …@latest` execution — 6 findings in 4 repos |

**Three things to take away**

1. **A scanner verdict is not a finding.** Two repositories were flagged C and D by the tool. After opening the cited lines, both were clean: a PEM header check string and a type-only import had been matched as secrets and an unauthenticated HTTP server. CRITICAL/HIGH false-positive rate in this corpus: 85% (11 of 13).
2. **The real risk that repeats is the supply chain.** Four repositories ship client configs that download and run `@latest` on every start (`context7`, `drawio-mcp-server`, `mcp-playwright`, `mcp-redis`). A clean code review does not protect you from a compromised upstream release.
3. **Shell and REPL tools are a permission boundary, not a bug.** `serena` exposes `execute_shell_command` and an `exec`/`eval` REPL as first-class MCP tools. That is the product. Treat it with isolation and human approval, not a patch.

---

## 2. Findings by rule (what the scanner saw)

| Rule | What it matches | Hits | Severity | Repos | After reading the code |
|---|---|---:|---|---:|---|
| MCP001 | Shell / dynamic code execution | 17 | M 10 · L 7 | 3 | 6 runtime paths (`serena` 5, `mongodb` 1); 11 maintenance/build scripts |
| MCP012 | Hardcoded credentials | 8 | H 8 | 2 | 7 false positives; 1 real (`cloudflare`, committed Bearer token) |
| MCP006 | Unpinned dependency versions | 8 | L 8 | 2 | 4 `"*"` in a reference monorepo; 4 `>=` in `milvus` |
| MCP014 | Unpinned execution in client config | 6 | M 6 | 4 | All real — `@latest` fetched at every start |
| MCP004 | Unauthenticated network transport | 2 | H 2 | 2 | 1 false positive (`mongodb`); 1 partial (`milvus`, localhost-bound SSE) |
| MCP003 | Hardcoded secret | 2 | C 2 | 1 | Both false positives (PEM format check) |
| MCP002 | Tool-poisoning wording | 1 | H 1 | 1 | False positive (demo fixture text) |
| MCP005 | File read without path confinement | 1 | M 1 | 1 | Unconfirmed (`context7` admin package) |

**The two real findings (details masked here; file:line and reproduction steps are in the full report)**

- **Credential exposure — `cloudflare/mcp-server-cloudflare`.** A live-looking Bearer token string is committed inside a commented block of a demo front-end script. Not on the MCP tool path, but public exposure means the owner should rotate it.
- **Unauthenticated transport — `zilliztech/mcp-server-milvus`.** SSE / Streamable HTTP with no auth middleware. Bound to `localhost`, so not remotely exposed, but any local process (or a DNS-rebinding page) can reach it.

---

## 3. Verified grades — 20 repositories (snapshot 2026-12-16)

| # | Repository | Language | Grade |
|---:|---|---|:--:|
| 1 | modelcontextprotocol/servers | TS | A |
| 2 | github/github-mcp-server | Go | – |
| 3 | microsoft/playwright-mcp | TS | A |
| 4 | upstash/context7 | TS | A |
| 5 | supabase/mcp | TS | A |
| 6 | cloudflare/mcp-server-cloudflare | TS | **B** |
| 7 | mongodb-js/mongodb-mcp-server | TS | A |
| 8 | redis/mcp-redis | Py | A |
| 9 | stripe/ai | JS | A |
| 10 | grafana/mcp-grafana | Go | – |
| 11 | elastic/mcp-server-elasticsearch | Rust | – |
| 12 | zilliztech/mcp-server-milvus | Py | **B** |
| 13 | chroma-core/chroma-mcp | Py | A |
| 14 | executeautomation/mcp-playwright | TS | A |
| 15 | oraios/serena | Py | **B** |
| 16 | tavily-ai/tavily-mcp | TS | A |
| 17 | exa-labs/exa-mcp-server | TS | A |
| 18 | firecrawl/firecrawl-mcp-server | JS | A |
| 19 | lgazo/drawio-mcp-server | TS | **B** |
| 20 | barryyip0625/mcp-discord | TS | A |

Grades: **A** = Critical/High 0, Medium ≤ 2 · **B** = High 1–2 or Medium 3–5 · **C** = Critical 1 or High ≥ 3 · **D** = Critical ≥ 2 or a confirmed RCE/credential path · **–** = language not supported by the static analyzer (Go, Rust).

---

## 4. The 12-point pre-install gate

Use this before an MCP server goes into a company AI client (Claude Code, Copilot, Cursor, etc.).

**Supply chain**
- [ ] 1. Pin the exact version or commit — no `@latest`, no `npx -y`, no floating `uvx --from …@latest`.
- [ ] 2. Commit a lockfile and an SBOM; record the source URL and the commit you reviewed.
- [ ] 3. Check the publisher: recent commits, release cadence, issue response, signed release.
- [ ] 4. Thin wrapper servers (little own code) get one SCA pass over their real dependencies.

**Runtime and network**
- [ ] 5. Default to stdio. For HTTP use all three: loopback bind, Host/Origin validation (DNS rebinding), Bearer auth.
- [ ] 6. Give each server its own least-privilege credential; inject secrets only from env or a secret store.
- [ ] 7. File tools get an explicit allowed root; block `..` and symlink escapes.
- [ ] 8. Shell tools are off by default. If needed: container/VM isolation + outbound allowlist.

**Operations**
- [ ] 9. Review tool descriptions and schemas (diff) before every upgrade — tool poisoning lives there.
- [ ] 10. Destructive, outbound, or payment tools require a human approval gate and audit log.
- [ ] 11. Treat tool output and fetched content as data, never as instructions.
- [ ] 12. Inventory every configured server; re-scan monthly; remove what nobody uses.

---

## 5. CI gate — 5 lines that actually run

```yaml
# .github/workflows/mcp-vet.yml — only on repos that contain MCP server code
- run: pipx run --spec mcp-vet-scanner==0.3.1 mcp-vet . -f sarif -o mcp-vet.sarif --fail-on HIGH
- uses: github/codeql-action/upload-sarif@v3
  with: { sarif_file: mcp-vet.sarif }
  if: always()
# exit 1 = High or above found (block merge) · 2 = usage error · 0 = pass
```

- Pin the scanner version. A new rule must not break the build overnight.
- Start with `--fail-on CRITICAL` for two weeks, then tighten to HIGH.
- Expect false positives: high-priority alerts are a review request, not an automatic block. In our sample 85% of CRITICAL/HIGH alerts were false positives.

---

## 6. Why the scanner was wrong — five false-positive families

1. **Validation strings and error messages** — code that checks a secret's format gets flagged as the secret.
2. **Commented-out code** — not executed, but sometimes still holds a real token (in our case: yes — rotate it).
3. **Environment-variable placeholders** — `env(OPENAI_API_KEY)` read as a literal.
4. **Demo and mock fixtures** — sample prompts, dummy API keys.
5. **Context-free single-line matches** — a type-only `import` line read as an HTTP server.

If you do not triage, you will either block clean servers or ignore real ones. The full report includes the triage ledger (20 alerts checked by hand) and reproduction commands for every top-10 item.

---

## 7. Method, limits, honesty

- **Method:** `git clone --depth 1` at the commits listed in the full report (Appendix A) → `mcp-vet 0.3.1 --all` → manual code review of the 20 highest-severity alerts. 3,194 files; 9 code extensions plus JSON/YAML/TOML/MD/TXT.
- **Not done:** no live servers touched, no remote endpoints probed, no CVE/GHSA dependency scan, no exploit attempts, no responsible-disclosure reports sent.
- **Limits:** Go (2) and Rust (1) repositories were not code-graded. The 20 repos are a popularity-weighted sample, not a random one — do not generalize the ratios. Thin wrapper repos can show zero findings simply because there is little code to scan. Snapshot date: 2026-12-16.
- **Ethics:** only public source; findings are not published as disclosures; the audit ran offline at zero cost.

---

## 8. What is in the full report (12 pages)

- 20-repo scan table with C/H/M/L counts, machine grade, and verified grade
- Top 10 findings, each with repository, rule, file:line, impact, and reproduction command
- Triage ledger: 20 hand-checked alerts with the reason each was confirmed or rejected
- Threat-surface map (tool poisoning, supply chain, excessive permission, network exposure, credential exposure)
- CI snippet for GitHub Actions and GitLab CI
- Full 12-point defense checklist and v0.2 backlog (Go/Rust rule pack, tool-description diff, OSV/lockfile layer)

**Get the full report:** `https://secopstemplatelab.gumroad.com/l/mcp-audit-2026-full-report`

---

© 2026 SecOps Template Lab. You may share this free sample unmodified with attribution. Do not resell it. The full report is licensed for internal evaluation use by one organization; redistribution or resale requires a separate license.

*Built from public repositories only. No client, employer, or personal data was used.*
