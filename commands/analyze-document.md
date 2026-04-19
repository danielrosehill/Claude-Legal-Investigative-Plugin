---
description: Analyze a document (contract, filing, report, correspondence) and produce a structured memo with findings, citations, and open questions.
---

# /analyze-document

Produce a structured analysis of a single document relevant to the current legal or investigative matter.

## Arguments

`$ARGUMENTS` — path to the document, or a short description if the document is already loaded into context. Optional flags:

- `--jurisdiction=<code>` — override the workspace default jurisdiction for this analysis.
- `--purpose=<contract-review|filing-review|correspondence|disclosure|osint-source>` — shapes the memo template.

## Procedure

1. Extract text from the document:
   - PDFs: `pdftotext` or `pdfinfo` + `pdftotext -layout`.
   - Office docs: `libreoffice --headless --convert-to txt` or direct parse.
   - Images: note that OCR is out of scope unless the workspace sets `OCR_ENABLED=true`.
   - Plain text: read directly.

2. Determine the governing jurisdiction:
   - Check `$ARGUMENTS` for `--jurisdiction`.
   - Else read `context/jurisdiction.md` or the `JURISDICTION` line in the workspace CLAUDE.md.
   - Else ask the user.

3. Produce a memo with the following sections (adapt section names to `--purpose`):
   - **Document identity** — title, author, date, parties, pagination.
   - **Key terms / facts** — defined terms, dates, monetary figures, obligations.
   - **Legal or evidentiary significance** — what this document establishes or undermines.
   - **Citations required** — statutes, regulations, case law, or factual sources the user should verify. Cite to the jurisdiction's canonical format.
   - **Open questions** — things a qualified professional should confirm.
   - **Risk flags** — limitation periods, privilege concerns, disclosure risks.

4. Save the memo to the workspace:
   - Legal-research variant: `research/<slug>-analysis.md`.
   - Document-analysis variant: `analyses/<slug>.md`.
   - Evidence-management variant: `analyses/<hash-prefix>-<slug>.md` alongside the register entry.
   - OSINT variant: `findings/<slug>.md`.

5. If the workspace CLAUDE.md declares a confidentiality level, add it to the memo header and the Typst footer (when a PDF is rendered later via `/generate-brief`).

## Invariants

- Every memo includes a visible "preliminary analysis, not legal advice" disclaimer unless the workspace explicitly sets `SUPPRESS_DISCLAIMER=true` (e.g. internal law-firm use).
- Do not modify the source document.
- Jurisdictional claims must either cite a source or be marked as assumptions.
