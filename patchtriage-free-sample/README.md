# PatchTriage — free sample

**What this is.** 100 of the most recent entries from the CISA Known
Exploited Vulnerabilities (KEV) catalog, each joined with NVD data (CVSS, CWE,
references, affected version ranges) and with endoflife.date (is the affected
product cycle already end-of-life?). One row per CVE.

- Source catalog: KEV 2026.12.11, build 2026-12-14T22:50:59 (UTC)
- Records in this sample: 100 (the full feed has 1826)
- KEV date_added range in this sample: 2026-09-27 → 2026-12-11
- Priority bands here: {"critical": 3, "high": 89, "medium": 8}

This is a subset of a paid product, released so you can check the shape and
quality of the data before buying. It is not a trial period and it does not
expire.

## Files

| File | What it is |
|---|---|
| `patchtriage_sample_100.jsonl` | one JSON object per line, full record |
| `patchtriage_sample_100.csv` | flat columns for Excel / Sheets / pandas |
| `schema/record.schema.json` | JSON Schema 1.0.0 for the JSONL records |
| `changes.json` | the diff file for this build (see below) |
| `manifest.json` | record count, SHA-256 per file, upstream notices |
| `NOTICES.md` | licence obligations you must keep |

`changes.json` in this sample is the real diff of the build it was cut from:
`added` / `removed` / `changed` lists plus field-level changes. For this build
the KEV catalog had not moved since the previous one, so it says
`no_change: true`. A paid edition ships the same file with actual movement.

## The fields that matter

| Field | Meaning |
|---|---|
| `affected_versions`, `affected_detail` | versions/CVE ranges NVD lists as affected |
| `fixed_versions`, `fixed_versions_basis` | fixed version **derived** from the NVD range upper bound (`nvd_range_upper_bound`), or empty with `unknown` |
| `KEV` | date added, due date, required action, known ransomware use, verbatim from CISA |
| `EOL` | matched endoflife.date product, cycle, status (`eol` / `supported`) |
| `patch_status` | `patch_available` / `upgrade_required` / `unknown` |
| `priority_score`, `priority_band`, `priority_reasons` | PatchTriage's own score and the arithmetic behind it |
| `confidence` | `medium` when at least one derivation was needed, else `low` |
| `source_url`, `source_license` | where each record came from and under what licence |

## Honest limits

- Not a scanner. It does not know your assets.
- `fixed_versions` is derived from NVD ranges, not confirmed by the vendor's
  PSIRT. Across the full build, 1,084 of 1,826 records have one.
- EOL resolves for 676 of 1,826 records (37%) because endoflife.date covers 490
  products.
- No EPSS (see `NOTICES.md`).
- Product-to-CVE mapping is curated plus normalised prefix matching; a wrong
  match is possible. Every record carries `source_url` so you can check the
  original.

## Read it in one line

```bash
python3 - <<'PY'
import json
rows=[json.loads(l) for l in open('patchtriage_sample_100.jsonl')]
for r in sorted(rows,key=lambda r:-r['priority_score'])[:5]:
    print(r['priority_score'], r['cve_id'], r['vendor'], r['product'], r['patch_status'])
PY
```

Full edition: https://secopstemplatelab.gumroad.com
Questions: reply to your Gumroad receipt.
