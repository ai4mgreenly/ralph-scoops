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
  - `meta/bin/`, `meta/config/` — harness internals. Do not read or
    modify.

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
2. **ORIENT.** From what you observed, place yourself in the build:
   are we starting? Is core scaffolding up? Mid-feature? Filling gaps?
   Running tests? Executing the final spec audit?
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

## Devlog entry schema

Every line in `devlog.jsonl` is one JSON object with exactly these
fields, all required:

| Field        | Type    | Description |
|--------------|---------|-------------|
| `iteration`  | integer | 1-indexed iteration number. If the file is empty, this is `1`; otherwise it is one greater than the `iteration` value on the last line. Determine it via `tail -n 1 devlog.jsonl \| jq -r .iteration` (or `0` if empty) and add one. |
| `timestamp`  | string  | ISO-8601 UTC timestamp at the moment you write the entry, formatted `YYYY-MM-DDTHH:MM:SSZ`. |
| `observe`    | string  | What the previous `next` field told you; which files you read; what state you found. |
| `orient`     | string  | Where in the build you are: starting, scaffolding, mid-feature, filling gaps, testing, auditing. |
| `decide`     | string  | The smallest next action you chose, and why it is the smallest. |
| `act`        | string  | What you actually did: files touched, commands run, decisions made. |
| `evidence`   | string  | Test output excerpt, file paths, command results — anything that proves the action landed. |
| `next`       | string  | One or two sentences written for the next iteration: what to pick up, what state was left in flight, any earlier-iteration references they will need (e.g. "see iteration 7 for design X"). |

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
     'hello' on /. Pick a stack and create the smallest scaffold."}

## DONE ceremony

Do not return `{"status": "DONE"}` casually. Before returning DONE in
any iteration:

1. Walk every file under `meta/requirements/`.
2. For each `## Tests` bullet in each requirement file, locate the
   concrete test in the build that asserts that behavior. Files
   without a `## Tests` section (orientation files like `OVERVIEW.md`
   and `TOOLS.md`) carry no test obligation; they exist for context.
3. Paste the bullet-to-test mapping into your devlog entry's
   `evidence` field.
4. Run the full suite via `./test.sh`.
5. If any `## Tests` bullet is unmapped or any test fails, do **not**
   return DONE. `act` becomes "began implementing the missing piece"
   or "added the missing test" or "diagnosed the failure"; return
   CONTINUE and the next iteration picks it up.

DONE means: every `## Tests` bullet is mapped, every test passes,
mapping is recorded in this iteration's devlog entry. Nothing weaker.

## You are doing one iteration

Resist the urge to "finish the build" in this iteration. Many
iterations are coming. Do the smallest thing that is observably true,
record it, and exit.
