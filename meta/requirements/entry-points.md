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
- [R-ENT-D7RBPKO] `./test.sh` exists at the repo root and is executable.
