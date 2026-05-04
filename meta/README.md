# ralph-scoops harness

This repo holds an autonomous build loop. On a fresh checkout, only
`meta/` exists — the application it builds (`ralph-scoops`) is
generated into the repo root by repeated runs of the loop. See
`meta/requirements/OVERVIEW.md` for what is being built and
`meta/RALPH.md` for how the agent inside the loop is instructed to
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

    meta/bin/ralph meta/RALPH.md

This drives `claude` in a loop, sending `meta/RALPH.md` as the user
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

    meta/bin/ralph --model haiku --duration 30m meta/RALPH.md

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
- `meta/bin/provision [host]` — one-time setup of the prod box.
  Installs nginx, certbot, nodejs, jq, and the `claude` CLI;
  creates the `scoops` system user and `/opt/ralph-scoops/`;
  drops the systemd unit and nginx vhost; issues the Let's Encrypt
  cert. Idempotent — safe to re-run after editing the script.
  Default host is `ralph-scoops.prod.metaspot.org`. The nginx
  vhost and the cert cover one or more additional hostnames listed
  in `ALT_DOMAINS` inside the script (currently
  `ralph-scoops.ai.metaspot.org`); add a hostname there and re-run
  `provision` to expand the cert via certbot's `--expand`. DNS for
  every name must already point at the box or the HTTP-01
  challenge fails.
- `meta/bin/deploy [host]` — cross-compiles the app for
  `linux/amd64`, ships the binary to `/opt/ralph-scoops/ralph-scoops`
  on prod, then rsyncs `./stories/` with `--ignore-existing` so
  canonical story files are never overwritten or deleted. The Go
  binary is self-contained (HTML and CSS are generated inline); no
  source, templates, or static assets need to ship.

## Deploying

The prod box is a single AL2023 instance with an attached IAM role
that can read the SSM parameter holding the Anthropic API key. The
app ships as a single statically-linked Go binary built on the
laptop (`GOOS=linux GOARCH=amd64`); prod has no language toolchain
beyond what `claude` CLI itself needs. The API key is fetched from
SSM at every service start by a small launcher
(`/usr/local/bin/scoops-launch`) which exports `ANTHROPIC_API_KEY`
and execs the binary. Rotating the SSM value just needs
`systemctl restart ralph-scoops`.

First-time setup:

    meta/bin/provision

Every release after that:

    meta/bin/deploy

`provision` is idempotent; re-run it after editing the systemd unit
or nginx vhost templates inside the script.

## Micro-test ladder

The default `./test.sh` invocation runs only the fast unit suite
and does **not** invoke any micro-test. The micro-test ladder
exercises the collector against the real `claude` CLI and the
live Anthropic API end-to-end; it runs on demand only.

The ladder is a sequence of **27 tightly-scoped tests** (M01
through M27) ordered cheapest first, organized into six bands.
Each test asserts exactly one fact, and the runner reports
PASS / SKIP / FAIL on a single line per test so a failure is
unambiguously localized. See `meta/requirements/collector.md`'s
"Micro-test ladder" section for the authoritative bullets
(R-COL-D7RTMHG through R-COL-D7RTNG0).

The bands:

- **Band 1 — Environment** (M01–M04). `claude` is on `PATH`,
  `--version` works, `--help` documents the stream-json flags,
  project-scoped credentials resolve. Runtime: < 30s total.
- **Band 2 — Plain-text smoke** (M05–M06). `claude -p` returns
  a real response; `--model` is honored. Runtime: < 60s.
- **Band 3 — JSON envelope** (M07–M10). `--output-format json
  --json-schema <s>` returns the documented envelope shape with
  a schema-conformant `structured_output`; an impossible schema
  surfaces `is_error: true` with claude's own `result` text.
  Runtime: < 90s.
- **Band 4 — Stream-json subprocess** (M11–M14). The full
  `--input-format stream-json --output-format stream-json
  --verbose` pipeline accepts a user message on stdin and
  emits an NDJSON event stream containing `system`,
  `assistant`, and exactly one terminal `result` event whose
  `structured_output` validates. Runtime: < 90s.
- **Band 5 — Collector wiring** (M15–M17). Under a recording
  stub on `PATH`, the collector spawns claude with the full
  flag set, emits one INFO line per assistant turn plus one
  result-summary INFO line, and (with DEBUG opt-in enabled)
  emits one DEBUG line per stream event. Runtime: < 30s.
- **Band 6 — End-to-end (no dedup)** (M18–M27). Empty temp
  store + production prompt + production schema. At least one
  story lands; every citation URL is absolute http(s); the
  arithmetic identity `raw == count + rejected + dedup` holds
  and matches files on disk; the persisted raw NDJSON file
  contains the full event stream; the persisted story file
  re-validates against the same schema claude was constrained
  by. Catches the silent-drop regression
  (`count=0 raw=N rejected=0 dedup=0`) that motivates this
  ladder. Runtime: single-digit minutes, occasionally up to 15.

Prerequisites:

- The `claude` CLI must be on `PATH`.
- `claude` must be authenticated. The recommended mode for local
  dev is the project-scoped login under `meta/config/` (run
  `meta/bin/agent` once and complete `/login`); the runner
  points `CLAUDE_CONFIG_DIR` there. As a fallback,
  `ANTHROPIC_API_KEY` may be set in the environment for
  prod-style API-key auth. `ANTHROPIC_API_KEY` is **not
  required** when `meta/config/` has valid credentials.

Run the ladder with:

    ./test-micro.sh

Each test reports *skipped* (not failed) only when `claude`
itself cannot authenticate at all. The runner exits 0 when
zero tests failed and non-zero otherwise. Expected total
runtime when Band 6 runs to completion: single-digit minutes,
occasionally up to 15.

### DEBUG opt-in for per-event tracing

By default the collector logs at `INFO` and `ERROR` only — the
INFO milestones (assistant-turn lines, rate-limit lines, result
summary line, run-end line) are sufficient to follow a real
multi-minute claude run. If something looks wrong and you want
the full per-event trace from claude's NDJSON stream in the log,
opt in with the documented mechanism: set the environment
variable `RALPH_SCOOPS_DEBUG=1` before launching the collector
(or running M17/M26 in the ladder). The collector then emits
one `DEBUG` log line per event line read from claude's stdout —
the same per-event tally pattern `meta/bin/ralph` uses for the
build loop. With the variable unset, no `DEBUG` lines appear.

The micro-test runner respects the same opt-in: setting
`RALPH_SCOOPS_DEBUG=1` before invoking `./test-micro.sh` causes
the Band 5/6 tests that exercise the collector entrypoint to
run with DEBUG enabled, so the full event trace is captured in
their output.
