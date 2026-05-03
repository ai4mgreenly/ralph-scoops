# Collector

The collector periodically researches recent AI and technology news
via the `claude` CLI and persists new stories to the live store (see
`storage.md`).

## Cadence

The collector triggers runs based on **wall-clock time**, at four
fixed local-time slots: **05:00, 11:00, 17:00, 23:00** local —
every six hours, starting at 05:00.

The schedule is wall-clock anchored, not "every six hours from
start." If the process starts at 09:30 the first run is at 11:00,
not 15:30.

The cadence must be configurable so a developer can shorten it for
local iteration (e.g. an interval-based override that fires every N
seconds). The wall-clock schedule is the default.

On startup, the collector inspects the live store. If the most-
recent story's `collected_at` is older than six hours — or the
store contains no stories at all — the collector fires one run
immediately, then resumes the wall-clock schedule. If the most-
recent story is within the last six hours, the collector does
**not** fire a run on startup; it waits for the next scheduled
slot. A separate one-shot mode remains available for forcing an
immediate run during testing.

## Behavior of a run

Each run:

- Determines the set of source URLs already covered, by examining
  every existing story in the live store (see `storage.md`).
- Invokes the `claude` CLI as a subprocess with a prompt describing
  the editorial intent (below) and instructing claude to skip
  stories whose primary source URLs match the covered set.
- Parses the structured response and persists each new story.
- Returns 3–8 substantive stories per run when the news cycle
  warrants. An empty result on a quiet cycle is acceptable.
  Never fabricate stories or pad the list to hit a count.

## Editorial intent

Subject matter and source preferences mirror magpie's: research
papers and benchmarks; product and model launches; technical
writeups (postmortems, teardowns, engineering deep-dives); policy
and industry shifts. Prefer primary sources (official
announcements, the paper itself, the actual filing) over
aggregators and commentary. Style is terse and factual; no hype
adjectives.

The exact prompt sent to `claude` is the implementer's to author —
the intent above is sufficient guidance.

## Tests

- [R-COL-D7RHLQ0] The collector triggers a run at each of 05:00, 11:00, 17:00,
  23:00 local time when running on the default schedule.
- [R-COL-D7RHLQ8] On startup, if the live store's most-recent story has a
  `collected_at` within the last six hours, the collector does
  not fire a run; it waits for the next scheduled slot.
- [R-COL-D7RHLQG] On startup, if the live store's most-recent story has a
  `collected_at` older than six hours, the collector fires
  exactly one run immediately, then resumes the wall-clock
  schedule.
- [R-COL-D7RHLQO] On startup with an empty live store (no stories), the
  collector fires exactly one run immediately, then resumes the
  wall-clock schedule.
- [R-COL-D7RBQ00] The cadence is configurable via a documented mechanism (e.g.
  command-line flag, configuration file, environment variable).
- [R-COL-D7RBQ08] A scheduled run consults the existing live store for covered
  source URLs before invoking `claude`.
- [R-COL-D7RBQ0G] A run that returns zero stories writes nothing and produces no
  errors.
