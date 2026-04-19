---
description: Log a new piece of evidence into the workspace with chain-of-custody metadata (hash, timestamp, source, handler).
---

# /log-evidence

Add a new evidence item to the current workspace's evidence register with preservation-minded metadata.

## Arguments

`$ARGUMENTS` — free-form description of what is being logged. May include a path to the file, a short description of the source, and any custody notes.

## Procedure

1. Locate the evidence register. By convention, look for:
   - `evidence/register.jsonl` (evidence-management variant)
   - `case-file/evidence/register.jsonl` (legal-research variant)
   - `evidence/register.jsonl` under the workspace root otherwise.
   If none exists, offer to create one in the most appropriate location for the current workspace.

2. For each file being logged, compute:
   - `sha256` (and optionally `sha1`, `md5`, `b2sum` if the workspace CLAUDE.md requests them).
   - File size in bytes.
   - MIME type (via `file --mime-type`).
   - Acquired-at timestamp (ISO 8601, UTC).
   - EXIF or document metadata summary (via `exiftool` if available).

3. Ask the user for any missing chain-of-custody fields:
   - Source (who/what produced it)
   - Handler (who is logging it)
   - Custody notes (how it was obtained, any gaps)
   - Confidentiality level

4. Append one JSONL record per evidence item to the register. Never overwrite or rewrite earlier entries.

5. Copy the original file into the workspace's `evidence/` directory under a content-addressed or date-stamped name. **Never modify the original.** Unpacked/derived copies go into a sibling folder, never into `evidence/`.

6. Print a short summary: where the record was appended, the hash, and any warnings (e.g. missing exiftool, duplicate hash already in register).

## Invariants

- Evidence files are read-only from this plugin's perspective. Writes only to the register and to new derived files.
- If a hash already exists in the register, flag it as a probable duplicate; do not silently skip.
- Prefer jsonl over json for the register so appends are atomic.
