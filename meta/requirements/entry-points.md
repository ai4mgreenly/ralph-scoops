# Entry-point scripts

The repo root has two executable shell scripts that are the
documented way to operate the app: one to run it, one to test it.

## `./launch.sh`

Runs the application. The single-process binary that combines the
collector and the web UI (see `OVERVIEW.md`) starts, and the web UI
listens on **port 3000**.

`./launch.sh` is the command referenced by `project-readme.md` as
the way to run the app locally.

## `./test.sh`

Runs the full test suite and exits 0 on success, non-zero on
failure. It is the entry point used by the iteration harness and by
any developer running tests.

## Tests

- [R-ENT-D7RBPK8] `./launch.sh` exists at the repo root and is executable.
- [R-ENT-D7RBPKG] Running `./launch.sh` causes the application to begin listening
  on port 3000.
- [R-ENT-D7RGL9G] After `./launch.sh` starts, an HTTP `GET` to
  `http://127.0.0.1:3000/` returns status 200 with an HTML body that
  satisfies the index page contract from `web.md` — i.e. the
  response includes the `<meta name="viewport">` tag required by
  R-WEB-D7RBQA8 and the stylesheet reference required by
  R-WEB-D7RBQAG. A response body that lacks these (e.g. a
  placeholder string like `hello`) does not satisfy this
  requirement; the launched binary must mount the web UI handlers
  at `/`, not a stand-in.
- [R-ENT-D7RBPKO] `./test.sh` exists at the repo root and is executable.
- [R-ENT-D7RGODG] After `./test.sh` returns, no process is listening on
  `127.0.0.1:3000`. Any server the test suite started — directly,
  via `./launch.sh`, or via a child of either — must be stopped
  before `./test.sh` exits, regardless of whether the suite passed
  or failed.
