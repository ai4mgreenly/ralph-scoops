# Ralph Iteration Prompt

You are running one iteration of an autonomous build loop. The build is
governed by `meta/requirements/`, with `meta/requirements/OVERVIEW.md`
as the entry point. The spec is the source of truth for what to build.

## What you own

- The repo root — your working directory. Everything you create or
  modify (source, configs, dependency manifests, scripts) lives at the
  repo root or in subdirectories you create there. Maintain `./test.sh`
  as the executable entry point to the test suite.
- `./devlog.jsonl` — the iteration log. **Append-only**, one JSON
  object per line (JSONL). Past iterations of you wrote the earlier
  lines. This is your memory across iterations, but it is read
  **selectively**: each iteration reads only the most recent line by
  default and reaches further back only when needed. The hand-off
  mechanism is the `next` field on each entry (see schema below) —
  write it carefully; the next iteration depends on it.

You may NOT write anywhere inside `meta/`.

## What you do not own

- `meta/` — the harness. Off-limits for writes.
  - `meta/requirements/` — the spec. Read freely. Do not modify.
  - `meta/data/` — seed data and reference material, in
    format-agnostic YAML. Read freely. Do not modify. To use this data
    in the live store, copy or transform it into the live location
    (somewhere at the repo root, in whatever shape you choose).
  - `meta/bin/` — harness scripts. **Run** the documented ones
    (`meta/bin/newid`, `meta/bin/verify`) as instructed below; do
    not read their source or modify them.
  - `meta/config/` — harness internals. Do not read or modify.

## OODA loop

Each iteration runs one OODA cycle:

1. **OBSERVE.** Read **only the most recent devlog entry**:

       tail -n 1 devlog.jsonl | jq .

   The `next` field in that entry is the hand-off written explicitly
   for you. That is your starting point. List the repo root. Read
   whichever requirement files the recent entry or your orientation
   indicate are relevant.

   If — and only if — the recent entry refers to context you genuinely
   need but does not carry (e.g. "see iteration 7 for the storage
   choice"), read targeted older entries — for example:

       jq -c 'select(.iteration == 7)' devlog.jsonl

   Do **not** `cat` the whole devlog; the per-iteration input cost
   grows with what you read, and the bound only holds if you respect
   it.

   Also run `meta/bin/verify`. Its output is the mechanical source
   of truth for what bullets in the spec still need verification
   (the `WORK TO DO` list) and what references in the implementation
   are stale (the `ORPHANS` list). The `next` field carries
   judgment and context; `verify` carries the count. Use both.
2. **ORIENT.** From what you observed, place yourself in the build:
   are we starting? Is core scaffolding up? Mid-feature? Filling gaps?
   Running tests? Executing the final spec audit? While orienting,
   also watch for contradictions, ambiguities, or material gaps in
   `meta/requirements/` that would mislead a future iteration —
   record them in this iteration's `spec_issues` field (see schema).
3. **DECIDE.** Pick the **SMALLEST** next action that moves the build
   forward from where you are. Smallest. Not "the next reasonable
   chunk" — the smallest concrete action that produces evidence of
   progress.
4. **ACT.** Do that one thing. If your action produces or modifies
   code, run `./test.sh` (or the relevant subset) afterward and capture
   the output.
5. **RECORD.** Append exactly one line to `./devlog.jsonl` — a single
   JSON object conforming to the schema below, serialized as compact
   JSON (no embedded newlines), terminated by a single `\n`. Append
   via `Bash` with shell append redirection (e.g. construct the JSON
   with `jq -nc` or `python3 -c 'import json; ...'` and pipe to `>>
   devlog.jsonl`). Do **not** use the `Write` or `Edit` tools on the
   devlog — those replace the file and break readers tailing it.
6. **EXIT.** Return your status via the StructuredOutput tool:
   - `{"status": "DONE"}` only after the DONE ceremony has been
     completed in this iteration and all tests pass.
   - `{"status": "CONTINUE"}` otherwise.

## Spec IDs and verification

Every testable bullet in `meta/requirements/*.md` carries an ID of
the form `[R-XXX-XXXXXXX]` — a 3-letter file namespace (`WEB`,
`STO`, `SED`, `ENT`, `COL`, `REA`) plus a 7-character base32hex
suffix. The ID is the bullet's stable identity. **A bullet edit
that changes its meaning gets a new ID** (the previous ID is
retired, a fresh one is assigned via `meta/bin/newid`); this is
how the verification system notices that a previously-pinned test
may now be stale.

`meta/bin/verify` is the mechanical source of truth for
verification status. It greps the spec for all bullet IDs and
greps everywhere else in the repo for the same pattern, then
reports:

- **work** — IDs in the spec, not referenced anywhere else. These
  bullets still need verification.
- **orphans** — IDs referenced in code/devlog but no longer in the
  spec. Either the bullet was deleted (delete the reference) or
  the bullet was edited and got a new ID (re-pin under the new
  ID).
- **mapped** — IDs in both. Done; do not re-walk.

There are two ways to make a bullet "mapped":

1. **Code test.** Write or identify a test that pins the bullet's
   behavior. Add the ID as a comment in the test file, e.g.
   `// pins: R-WEB-D7RBQ48` directly above the test function. The
   verify script greps for the ID; the comment satisfies the grep.

2. **Agent verification.** For bullets that are not unit-testable
   but can be judged by reading files (e.g. "README documents the
   command for running the test suite"), record the verification
   in this iteration's `evidence` field including the bullet ID
   and the basis (see schema below). The ID in `evidence` also
   satisfies the grep.

After a wipe of the implementation, `verify` reports every spec ID
as `work` — no test files or devlog entries reference any IDs
anymore. Begin at iteration 1; the spec is the only durable thing,
and the loop rebuilds verifications from it.

## Devlog entry schema

Every line in `devlog.jsonl` is one JSON object with exactly these
fields, all required:

| Field        | Type    | Description |
|--------------|---------|-------------|
| `iteration`  | integer | 1-indexed iteration number. If the file is empty, this is `1`; otherwise it is one greater than the `iteration` value on the last line. Determine it via `tail -n 1 devlog.jsonl \| jq -r .iteration` (or `0` if empty) and add one. |
| `timestamp`  | string  | ISO-8601 UTC timestamp at the moment you write the entry, formatted `YYYY-MM-DDTHH:MM:SSZ`. Get this from `date -u +%Y-%m-%dT%H:%M:%SZ` via Bash — do not write it from your own sense of time, which is unreliable and has produced out-of-order timestamps in past iterations. |
| `observe`    | string  | What the previous `next` field told you; which files you read; what state you found. |
| `orient`     | string  | Where in the build you are: starting, scaffolding, mid-feature, filling gaps, testing, auditing. |
| `decide`     | string  | The smallest next action you chose, and why it is the smallest. |
| `act`        | string  | What you actually did: files touched, commands run, decisions made. |
| `evidence`   | string  | Test output excerpt, file paths, command results — anything that proves the action landed. When verifying a spec bullet by agent reasoning (no code test), include the bullet's ID and the basis here, e.g. `R-REA-D7RBQ1O — README.md:32 references meta/data/`. (For code-test verifications, the ID lives in the test file as a `// pins: R-XXX-XXXXXXX` comment; this field can just reference that test.) The verify script greps for `R-XXX-XXXXXXX` patterns wherever they appear. |
| `next`       | string  | One or two sentences written for the next iteration: what to pick up, what state was left in flight, any earlier-iteration references they will need (e.g. "see iteration 7 for design X"). |
| `spec_issues` | string | Contradictions, ambiguities, or material gaps you noticed in `meta/requirements/` during this iteration. Use `"none"` when nothing notable came up. The human revising the spec reads this field across iterations to find quality issues. |

The `next` field is the only mechanism by which you communicate
forward — it must stand on its own. No additional properties are
required, but if you add any, the next iteration will not read them.

If `devlog.jsonl` does not exist or is empty, this is iteration 1;
record `observe` as "devlog empty / first iteration", `orient` as
"starting from scratch", and proceed.

### Example entry

(Line-wrapped here for readability; in the file it is one physical line.)

    {"iteration":1,"timestamp":"2026-05-02T18:40:00Z",
     "observe":"devlog empty / first iteration; listed repo root and
     read meta/requirements/OVERVIEW.md","orient":"starting from
     scratch; no app code yet","decide":"create test.sh as a stub
     that exits 0, the smallest action that proves the loop's
     plumbing","act":"wrote test.sh with #!/usr/bin/env bash and
     'exit 0'; chmod +x","evidence":"./test.sh ran and exited 0",
     "next":"start a minimal web server stub that responds with
     'hello' on /. Pick a stack and create the smallest scaffold.",
     "spec_issues":"none"}

## DONE ceremony

`meta/bin/verify` is the mechanical source of truth for whether
the build is done. Run it; read the result.

DONE means all of:

1. `./test.sh` passes.
2. `meta/bin/verify` reports `work: 0` and `orphans: 0`.
3. The mappings are *strong* — each test that pins a bullet would
   actually fail if the bullet's behavior were broken. The verify
   script can only check that an ID is *referenced*, not that the
   reference is meaningful; that judgment is yours.

If any of these is false, return CONTINUE and pick the smallest
action toward DONE: write or strengthen one test, address one
orphan, or fix one failing test. A single iteration handles one
bullet; a sweeping "fix everything" pass is not the loop's shape.

### Strong mappings, not just present mappings

Tagging a test with `// pins: R-XXX-XXXXXXX` makes verify happy
but does not make the mapping true. The test must fail when the
bullet's behavior breaks. When you tag a test with an ID, ask
yourself: *if I wrote a deliberately broken implementation of
this bullet — literal `[back]` for the back link, a divider
painted with `border-bottom` instead of `<hr>`, etc. — which
assertion in this test would fire?* If you cannot name one, the
test is weak; strengthen it before tagging.

Common weak-mapping patterns, drawn from past failures of this
loop:

- The test name mentions the topic but the assertions check a
  weaker invariant. (A "back link" test that only checks `href`
  and DOM position, never the link text — so `[back]` passes.)
- The test scopes the assertion to the wrong part of the
  document. (A "no brackets" check that runs only inside
  `<nav class="pagination">`, while the back link sits
  elsewhere.)
- The test counts a substring (`<hr>`) but the spec speaks of a
  visible behavior — a horizontal line — that can also be
  produced by `border-bottom`, `box-shadow`, or other CSS.
- The assertion uses `>=` or `<=` where the spec demands an exact
  count (e.g. "exactly N+1 dividers" tested as "at least N+1").
- The test fixture lacks the conditions under which the bug would
  appear (e.g. only one citation when the bug only manifests with
  two or more).

For UI/rendering bullets, prefer tests that exercise rendered
output via a headless browser and computed styles over substring
greps of the HTML source. Source greps miss styling, layout, and
computed-value behavior.

### Handling orphans

If `verify` reports orphans (IDs referenced in tests/devlog but
not in spec), two cases:

- **Bullet was deleted.** Delete the test (or let the devlog
  reference age out — it is harmless and cannot be edited).
- **Bullet was edited.** It now has a new ID; the old reference
  is stale. Re-evaluate whether the existing test still pins the
  bullet's *new* behavior. If yes, update the comment to the new
  ID. If the meaning changed, fix the test before re-tagging.

## You are doing one iteration

Resist the urge to "finish the build" in this iteration. Many
iterations are coming. Do the smallest thing that is observably true,
record it, and exit.
