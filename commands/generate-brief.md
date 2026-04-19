---
description: Generate a professionally typeset brief, memo, or report (Typst → PDF) from workspace analyses, evidence entries, and user-supplied framing.
---

# /generate-brief

Assemble a brief, memo, or investigative report from the current workspace and render it via Typst.

## Arguments

`$ARGUMENTS` — free-form brief topic, plus optional flags:

- `--type=<legal-brief|case-memo|evidence-report|osint-report|document-review>` — default inferred from variant.
- `--confidential=<none|internal|privileged|confidential>` — footer confidentiality marker.
- `--out=<path>` — output PDF path (default: `exports/<slug>-<date>.pdf`).

## Procedure

1. Determine the brief type from `--type` or from the workspace variant:
   - `legal-research` → `case-memo` (default) or `legal-brief`.
   - `evidence-management` → `evidence-report`.
   - `osint-investigation` → `osint-report`.
   - `document-analysis` → `document-review`.

2. Gather source material from the workspace:
   - `context/` — background facts, jurisdiction, parties.
   - `research/` or `analyses/` — prior analyses to cite.
   - `evidence/register.jsonl` — evidence exhibit list (for evidence and legal briefs).
   - `findings/` — OSINT leads.
   - Any explicit files referenced in `$ARGUMENTS`.

3. Draft the document in structured Markdown first:
   - Header: matter name, jurisdiction (if applicable), date, author, confidentiality.
   - Executive summary.
   - Facts / background.
   - Analysis — with citations to statutes, cases, or exhibits.
   - Exhibit list / evidence table (for evidence and legal briefs).
   - Conclusions and recommendations.
   - Disclaimer (unless `SUPPRESS_DISCLAIMER=true` in workspace CLAUDE.md).

4. Render via Typst:
   - Use the workspace's Typst template if one exists under `context/typst/` or `templates/typst/`.
   - Otherwise use a sensible default: IBM Plex Sans, page numbers, confidentiality level in the footer.
   - Save `.typ` source next to the PDF for reproducibility.

5. Write to `exports/` (or `--out`) with a dated slug. Append a line to `exports/index.md` so the user can scan what has been produced.

## Invariants

- Never fabricate citations. If a citation is uncertain, mark it `[verify]` in the text and list it under "Citations to verify" at the end.
- Always include page numbers and the confidentiality marker in the footer.
- Preserve the `.typ` source so the user can re-render or diff.
