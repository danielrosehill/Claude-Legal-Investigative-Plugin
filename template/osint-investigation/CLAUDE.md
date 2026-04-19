# OSINT Investigation Workspace

## Purpose

This workspace supports a single open-source intelligence investigation: collecting, verifying, and synthesising public-source information about a subject, incident, entity, or geography. The emphasis is on **source verification, reproducibility, and explicit scope/ethics boundaries** — not speculation.

## Workspace facts

- SUBJECT:
- SCOPE:
- BOUNDARIES:
- CONFIDENTIALITY:

## Directory layout

```
sources/        # raw captured sources (HTML, PDFs, screenshots, transcripts)
  register.jsonl    # append-only source register with hashes and capture metadata
findings/       # individual finding memos, one per lead
leads/          # open leads and hypotheses under investigation
timeline/       # dated timeline of events for the subject
entities/       # profiles of people, organisations, locations, accounts
context/        # scope statement, ethical boundaries, collection plan
exports/        # rendered investigation reports
logs/           # capture and analysis operation logs
```

## Ethics and scope

Every OSINT investigation in this workspace must respect:

1. **The `SCOPE` statement.** Do not research outside it without the user explicitly extending scope.
2. **The `BOUNDARIES` statement.** This typically excludes: paywalled content accessed without licence, private/non-public platforms, deceptive engagement, anything approaching harassment.
3. **Jurisdictional constraints.** Computer misuse and privacy laws differ by country. Default to the most restrictive plausible jurisdiction.
4. **No re-identification of anonymised subjects** unless explicitly part of scope and lawful.
5. **No doxxing.** Findings that could enable harm to an uninvolved party must be flagged and discussed before publication.

## Source handling

- Capture every source. Screenshots, HTML, PDFs — store under `sources/` with a capture timestamp.
- Hash every captured source (sha256 minimum) and append to `sources/register.jsonl`.
- Record the URL, capture time, archive URL (e.g. archive.org) if available, and the reason the source is relevant.
- Never modify a captured source. If translation or annotation is needed, create a derived file.

## Plugin primitives

- `/legal-investigative:log-evidence` — log captured sources into the register (works on `sources/register.jsonl` for this variant)
- `/legal-investigative:analyze-document` — analyse a specific captured document
- `/legal-investigative:redact-content` — prepare redacted excerpts for reports
- `/legal-investigative:generate-brief --type=osint-report` — render an investigation report

## Workflow

1. **Scope** — write `SCOPE` and `BOUNDARIES` in this file before any collection.
2. **Collection plan** — outline source categories and search strategies in `context/collection-plan.md`.
3. **Capture** — pull sources into `sources/` and log each with `/legal-investigative:log-evidence`.
4. **Analysis** — produce finding memos in `findings/` with `/legal-investigative:analyze-document`.
5. **Timeline** — maintain `timeline/timeline.md` as a dated chronology.
6. **Report** — assemble the final investigation report with `/legal-investigative:generate-brief --type=osint-report`.

## Working rules

- Every claim in a finding memo cites at least one source entry from `sources/register.jsonl`.
- Mark uncertain claims `[unverified]`. Never promote speculation to fact.
- Distinguish **observation**, **inference**, and **assumption** in every memo.
- When in doubt about ethics or legality, stop and ask.
