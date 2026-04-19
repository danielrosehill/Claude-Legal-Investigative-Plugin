# Document Analysis Workspace

## Purpose

This workspace supports systematic review of a document corpus — contracts, filings, disclosures, correspondence, or a mixed set. The focus is on producing consistent, citation-grounded analyses and, where needed, redacted versions for disclosure.

## Workspace facts

- CORPUS:
- JURISDICTION:
- CONFIDENTIALITY:

## Directory layout

```
input/          # documents to be analysed (read-only from the plugin's perspective)
analyses/       # per-document analysis memos
output/         # redacted copies prepared for disclosure
aliases/        # alias mappings for consistent redaction
schemas/        # redaction pattern schemas
context/        # corpus-level context: parties, glossary, defined terms
exports/        # consolidated review reports
logs/           # redaction and analysis operation logs
```

## Plugin primitives

- `/legal-investigative:analyze-document` — produce a memo for a single document (→ `analyses/`)
- `/legal-investigative:redact-content` — redact a document or batch with consistent aliases (→ `output/`)
- `/legal-investigative:generate-brief --type=document-review` — consolidated review report
- `/legal-investigative:log-evidence` — when a document is being logged as evidence rather than merely analysed

## Workflow

1. **Intake** — drop documents into `input/`. Do not modify them.
2. **Context** — capture the corpus-level context (parties, defined terms, glossary) in `context/`.
3. **Per-document analysis** — run `/legal-investigative:analyze-document` for each document. Memos land in `analyses/`.
4. **Redaction** (optional) — run `/legal-investigative:redact-content` to produce disclosure-ready copies under `output/`. Keep the alias mapping under `aliases/`.
5. **Consolidated report** — run `/legal-investigative:generate-brief --type=document-review` once enough analyses are in place.

## Working rules

- Source documents in `input/` are immutable.
- Every analysis memo states which document it covers, its hash, and the date of analysis.
- Redaction mapping files in `aliases/` are sensitive — if the workspace is a public repo, keep `aliases/` in `.gitignore`.
- Cite statutes, cases, and defined terms precisely. Mark uncertain citations `[verify]`.
