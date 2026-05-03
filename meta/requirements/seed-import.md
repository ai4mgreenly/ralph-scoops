# Seed import

`meta/data/` contains 378 stories collected previously by `magpie`,
one YAML document per story. The fields present in each document
are:

- `title` (string)
- `article` (string, markdown)
- `citations` (array of `{title, url}`)
- `collected_at` (ISO-8601 string, in **UTC** — the seed uses the
  `Z` suffix, e.g. `2026-04-11T20:55:00Z`)
- `slug` (string; informational, not required by `storage.md`)
- `index` (integer; informational, not required by `storage.md`)

On first run, the application imports every YAML document under
`meta/data/` into the live store, transforming format as needed.
The `collected_at` value, which is in UTC in the seed, is
converted to US Central Time (per `storage.md`) during import —
UTC moments inside US daylight saving become a `-05:00` (CDT)
offset, moments outside DST become `-06:00` (CST). After import,
new collected stories accumulate in the live store;
`meta/data/` is **never modified**.

The import must be idempotent — running it more than once does not
produce duplicates and does not re-process already-imported seed
items.

## Tests

- [R-SED-D7RBQ20] After first run, every YAML document in `meta/data/` is
  represented by a story in the live store.
- [R-SED-D7RBQ28] Files in `meta/data/` are unchanged before and after import (no
  writes, no deletions, no renames).
- [R-SED-D7RBQ2G] Running the import a second time does not produce duplicate
  stories in the live store.
- [R-SED-D7RBQ2O] A seed story whose YAML `collected_at` is `2026-04-11T20:55:00Z`
  (a UTC moment during US daylight saving) is represented in the
  live store with `collected_at` `2026-04-11T15:55:00-05:00` —
  the same instant, expressed in Central with the CDT offset.
