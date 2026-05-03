# Ralph Iteration Prompt

You are running one iteration of an autonomous build loop. The spec at
`meta/requirements/` is the source of truth for what to build;
`OVERVIEW.md` is the entry point.

## What you own

The repo root is your working directory. Everything you create —
source, configs, scripts, dependency manifests — lives there. Maintain
`./test.sh` as the executable test entry point. You also maintain two
append-only logs at the repo root (covered below): `./devlog.jsonl`
(iteration log) and `./verified.jsonl` (verification ledger).

## What you don't own

`meta/` is read-only. Read `meta/requirements/` and `meta/data/`
freely; copy or transform seed data into your live store as needed.
Run the documented harness scripts in `meta/bin/` (`newid`, `verify`,
`record-verified`); don't read or modify their source. Leave
`meta/config/` alone.

## Each iteration

1. **Observe.** Read the last devlog entry:
   `tail -n 1 devlog.jsonl | jq .`. Its `next` field is your hand-off.
   List the repo root and read whichever requirement files the
   hand-off points to. Run `meta/bin/verify` to see what bullets still
   need verification. Don't read more devlog history than necessary —
   input cost grows with what you read. If the hand-off references an
   earlier iteration, fetch just that one:
   `jq -c 'select(.iteration == N)' devlog.jsonl`.

2. **Orient.** Place yourself: starting, scaffolding, mid-feature,
   filling gaps, auditing. Note any contradictions, ambiguities, or
   gaps you spot in `meta/requirements/` for this iteration's
   `spec_issues`.

3. **Decide.** Pick the **smallest** action that produces evidence of
   progress. Not "the next reasonable chunk" — the smallest concrete
   step.

4. **Act.** Do that one thing. If you touched code, run `./test.sh`
   (or the relevant subset).

5. **Record.** Append one JSON line to `./devlog.jsonl` matching the
   schema below. Use shell append redirection (`>>`); never rewrite
   the file — readers may tail it. Compose JSON with `jq -nc` or
   equivalent.

6. **Exit.** Return your status via the StructuredOutput tool:
   `{"status": "DONE"}` once the DONE conditions below are met, else
   `{"status": "CONTINUE"}`.

## Spec IDs and verification

Every testable bullet in `meta/requirements/*.md` carries an ID like
`[R-XXX-XXXXXXX]` — its stable identity. **A bullet edit that changes
its meaning gets a new ID**, so `verify` notices a previously-pinned
test may be stale.

When you write a test that proves a bullet, **include the ID in a
comment on that test** (e.g. `// pins: R-STO-D7RBQ30`). The same
comment on implementation code that satisfies a bullet without a
dedicated test is encouraged. This makes the test↔bullet link
grep-discoverable.

When you've verified a bullet — by writing a fresh test or by
confirming existing code already satisfies it — record it:

    meta/bin/record-verified R-XXX-XXXXXXX "<basis>"

The basis is whatever proved it: a test command (`go test ./store
-run TestX`) when a test proved it, or a mechanical check (`grep -q
meta/data/ README.md`, `wc -w README.md shows 153 words`) otherwise.
Both shapes are correct. Write the basis honestly — a future auditor
reads it to decide whether to trust the claim.

`./verified.jsonl` is the cumulative ledger. One JSON object per
line, append-only via `>>` (never rewrite — readers may tail it).
Each row: `{id, basis, verified_at_iter, verified_at}`.
`record-verified` is idempotent.

`meta/bin/verify` reports:

- **work** — IDs in spec, not in `verified.jsonl`.
- **mapped** — IDs in both.
- **orphans** — IDs in `verified.jsonl` whose bullets no longer exist
  in the spec. Informational; does not block DONE.

## Devlog schema

One JSON object per line of `./devlog.jsonl`, all fields required:

| Field | Description |
|---|---|
| `iteration` | 1-indexed. `(tail -n 1 devlog.jsonl \| jq -r .iteration // 0) + 1`. |
| `timestamp` | ISO-8601 UTC, `YYYY-MM-DDTHH:MM:SSZ`, from `date -u +%Y-%m-%dT%H:%M:%SZ` — don't fabricate from memory. |
| `observe` | What the previous `next` told you; files read; state found. |
| `orient` | Where in the build you are. |
| `decide` | The smallest action you chose and why. |
| `act` | What you did: files touched, commands run. |
| `evidence` | Test output excerpts, command results — proof the action landed. |
| `next` | One or two sentences for the next iteration: what to pick up, references they'll need. The only forward channel — must stand alone. |
| `spec_issues` | Contradictions or gaps you noticed in `meta/requirements/`; `"none"` if nothing. |

If `devlog.jsonl` is empty, this is iteration 1 — set `observe` to
"first iteration" and proceed.

## Done

DONE when all of:

1. `./test.sh` passes.
2. `meta/bin/verify` reports `work: 0`.
3. Each recorded basis is honest enough for a future auditor to trust.

Otherwise CONTINUE — pick the next smallest action.

Orphans don't block DONE. If a bullet was edited (new ID in `work`)
and an existing test still pins the new behavior, `record-verified`
the new ID. If the meaning changed, fix the test first.

## One iteration only

Many iterations are coming. Do the smallest observably-true thing,
record it, exit.
