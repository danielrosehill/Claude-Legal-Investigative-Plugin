# Evidence Management Workspace

## Purpose

This workspace is a dedicated evidence bundle for a single case or incident. Its core principle is **chain of custody**: original evidence files are sacred and immutable, every intake produces a cryptographic record, and derived/unpacked copies never replace originals.

Typical use cases: tenancy disputes, workplace incidents, insurance claims, litigation support, ProofMode bundles.

## Workspace facts

The provisioning skill writes case-specific facts below. Commands in the `legal-investigative` plugin read these.

- CASE_REF:
- HASH_ALGOS: sha256
- OTS_ENABLED: false
- GPG_SIGN: false
- CONFIDENTIALITY:

## Directory layout

```
evidence/
  register.jsonl       # append-only evidence register (JSONL)
  originals/           # untouched original files — read-only
  derived/             # unpacked, rendered, or converted copies
  proofmode/           # ProofMode bundle archives (if applicable)
manifests/             # signed or hashed manifests for batches
chain-of-custody/      # custody transfer records, timestamp proofs
exports/               # prepared exhibit sets and evidence reports
logs/                  # intake, verify, and export operation logs
context/               # case context, parties, timeline, hashing policy
```

## Plugin primitives

- `/legal-investigative:log-evidence` — append a new evidence record with hashes and custody metadata
- `/legal-investigative:analyze-document` — produce a structured analysis of a document exhibit
- `/legal-investigative:redact-content` — produce redacted copies for disclosure (to `evidence/derived/`)
- `/legal-investigative:generate-brief` — render an evidence report to PDF

## Chain-of-custody rules

1. **Originals are immutable.** Never rewrite, re-encode, or rename files under `evidence/originals/`.
2. **Every file entering the workspace is hashed.** Minimum sha256. If `HASH_ALGOS` lists more, compute all.
3. **Derived copies go under `evidence/derived/`.** Unpacked ProofMode contents, redacted versions, transcoded media — never mix with originals.
4. **The register is append-only.** JSONL so appends are atomic. Never rewrite prior records.
5. **ProofMode bundles** — keep the original zip intact. Unpack only into `evidence/derived/<bundle-id>/`.
6. **If `OTS_ENABLED=true`**, stamp each new intake with OpenTimestamps and store the `.ots` proof in `chain-of-custody/`.
7. **If `GPG_SIGN=true`**, sign the manifest for each intake batch with the user's configured key.

## Recommended workflow

1. `/legal-investigative:log-evidence <path>` for every new item.
2. Periodically verify hashes across `evidence/originals/` against `evidence/register.jsonl`.
3. When preparing an exhibit set, copy selected items into a dated folder under `exports/` and render an evidence report with `/legal-investigative:generate-brief --type=evidence-report`.
4. For disclosure, run `/legal-investigative:redact-content` against the exhibit set, writing redacted copies to `evidence/derived/` and exporting from there.
