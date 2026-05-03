# ralph-scoops harness

This repo holds an autonomous build loop. On a fresh checkout, only
`meta/` exists — the application it builds (`ralph-scoops`) is
generated into the repo root by repeated runs of the loop. See
`meta/requirements/OVERVIEW.md` for what is being built and
`meta/PROMPT.md` for how the agent inside the loop is instructed to
work.

## Prerequisites

- `claude` CLI installed and on `PATH`.
- Ruby on `PATH`. On this host: `source ~/.rvm/scripts/rvm`.
- `jq` on `PATH`. The loop's prompt depends on it.

## One-time setup: log in to Claude

The loop runs against a project-scoped Claude Code config at
`meta/config/`, **not** your personal `~/.claude`. This isolates the
harness's auth, sessions, and state from your normal Claude Code
setup. Before the first run, populate it:

    meta/bin/agent

`agent` launches an interactive `claude` session with
`CLAUDE_CONFIG_DIR` pointed at `meta/config/`. Run `/login` inside
it, complete the flow, then exit. Credentials are now persisted under
`meta/config/` and every subsequent loop run will use them.

You only need to do this once per checkout (or after the credentials
expire).

## One-time setup: update `TOOLS.md` for your machine

`meta/requirements/TOOLS.md` is the agent's authoritative inventory of
what language toolchains exist on the host and how to reach them. It
currently describes the machine this repo was developed on —
specific versions, install paths, and an RVM activation script under
`/home/ai4mgreenly/`. The agent will trust it verbatim when picking a
stack and writing build commands.

Before your first run, edit `meta/requirements/TOOLS.md` to reflect
your machine: which compilers and runtimes are actually installed,
their versions, any activation steps, and any tools you don't have.
If you skip this, the agent will confidently build against tools that
aren't there or ignore ones that are.

## Run the loop

The minimum invocation, with all defaults:

    meta/bin/ralph meta/PROMPT.md

This drives `claude` in a loop, sending `meta/PROMPT.md` as the user
message each iteration, until the agent returns `{"status":"DONE"}` or
the loop is interrupted. The iteration log is `./devlog.jsonl` at the
repo root, appended one JSON line per iteration. Re-running `ralph`
continues from where the last run left off — it reads the tail of the
devlog to orient. To start a build over from scratch, reset first
(below).

### Options

The defaults are `--model opus` with no time budget, which can run up
real cost on a long build. Common flags to constrain or tune a run:

- `--duration 4h` (or `90m`, `30s`) — wall-clock budget. Default is
  unlimited.
- `--model haiku|sonnet|opus` — default `opus`.
- `--effort low|medium|high|xhigh|max` — default `medium`.

For example, an exploratory run on a cheaper model with a hard cap:

    meta/bin/ralph --model haiku --duration 30m meta/PROMPT.md

## Helper scripts

- `meta/bin/agent` — launches `claude` interactively against
  `meta/config/`. Use it for `/login`, ad-hoc inspection, or running a
  one-off prompt in the same environment the loop sees.
- `meta/bin/reset` — wipes the repo back to its pre-run state,
  preserving only `meta/` and `.git/`. Use it to start a build over.
- `meta/bin/newid` — emits a fresh bullet ID (7-char base32hex of
  `date +%s`). Use when authoring a new testable bullet in the spec
  or replacing the ID on an edited bullet. Calls within the same
  second collide; sleep 1 if generating in bulk.
- `meta/bin/verify` — diffs spec bullet IDs against IDs recorded
  in `./verified.jsonl`. Reports `work` (in spec, not verified),
  `orphans` (verified previously but bullet no longer in spec —
  informational), `mapped` (both). Read-only — never modifies
  `verified.jsonl`. The loop consults this every iteration to
  decide what to work on; run it manually any time to see the
  build's verification state.
- `meta/bin/record-verified ID "<basis>"` — appends a verification
  row to `./verified.jsonl` for the given bullet ID. Idempotent:
  no-op if the ID is already present. The basis is a shell command
  documenting what proved the verification (e.g. `go test -run
  TestX`); it is recorded for audit, not re-executed by `verify`.
