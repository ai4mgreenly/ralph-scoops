# Project README

A `README.md` lives at the repo root. It is aimed at a developer who
has just cloned the repository and explains what ralph-scoops is and
how to run it locally.

## Contents

The README must cover, at minimum:

- What ralph-scoops is — a one-paragraph project pitch describing
  both responsibilities (periodic news collection and a browseable
  web UI; see `OVERVIEW.md`).
- How to run the application locally (the single command implied by
  `OVERVIEW.md`'s "Local-first" constraint).
- How to run the test suite (`./test.sh`).
- A note that `meta/data/` holds the seed and is imported on first
  run; see `seed-import.md`.

The README does **not** describe the iteration-loop harness under
`meta/`. That tooling is for the human between runs and is not part
of the project's user-facing documentation.

## Tests

- [R-REA-D7RBQ0O] `README.md` exists at the repo root.
- [R-REA-D7RBQ10] `README.md` describes ralph-scoops's purpose in at least one
  paragraph.
- [R-REA-D7RBQ1G] `README.md` documents the command(s) for running the application
  locally and for running the test suite.
- [R-REA-D7RBQ1O] `README.md` mentions `meta/data/` as the seed source.
