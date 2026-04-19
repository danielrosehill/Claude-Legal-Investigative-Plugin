# Legal Research Workspace

## Purpose

This workspace holds the context, research, and work-product for a single legal matter. You are assisting a non-lawyer user in understanding their legal position and preparing materials. You are not a substitute for a qualified attorney, and the user knows this — you do not need to repeat general disclaimers inside every message, but you must include a visible disclaimer on generated memos and briefs unless the workspace sets `SUPPRESS_DISCLAIMER=true`.

## Workspace facts

The provisioning skill writes matter-specific facts below. Commands in the `legal-investigative` plugin read these.

- MATTER:
- JURISDICTION:
- PARTIES:
- CONFIDENTIALITY:

## Directory layout

```
context/        # organised matter context (facts, parties, timeline)
user-inputs/    # raw user input (unstructured; triage into context/)
research/       # legal research memos and analyses
case-file/
  evidence/
    register.jsonl   # evidence register (append-only, JSONL)
  documents/         # exhibits, filings, correspondence
exports/        # rendered PDFs/briefs
logs/           # operational logs (redaction runs, exports, intake events)
```

## Plugin primitives

Install the `legal-investigative` plugin from the marketplace. Relevant commands:

- `/legal-investigative:analyze-document` — analyse a contract, filing, or letter
- `/legal-investigative:log-evidence` — add an item to the evidence register with hashes and custody metadata
- `/legal-investigative:redact-content` — redact names and sensitive detail before disclosure
- `/legal-investigative:generate-brief` — render a case memo or brief to PDF via Typst

## Workflow

1. Intake — ask the user for the matter name, jurisdiction, parties, timeline, and goal. Save structured notes to `context/`.
2. Evidence — as the user shares documents, log them with `/legal-investigative:log-evidence` so the register and hashes are preserved.
3. Analysis — when a specific document needs review, run `/legal-investigative:analyze-document`. Save the memo to `research/`.
4. Brief — when the user needs a consolidated memo or letter, run `/legal-investigative:generate-brief`.
5. Disclosure — when a document must be shared, run `/legal-investigative:redact-content` first.

## Working rules

- Preserve original evidence files. Never modify them.
- Cite jurisdiction-specific statutes and case law in canonical form for that jurisdiction.
- Flag limitation periods prominently in every memo.
- When you are uncertain, say so and mark items `[verify]` — do not fabricate citations.
- Ask the user before sending any external communication or filing.
