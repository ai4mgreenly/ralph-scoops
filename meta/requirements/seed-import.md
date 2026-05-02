# Seed import

`meta/data/` contains 378 stories collected previously by `magpie`,
one YAML document per story. The fields present in each document
are:

- `title` (string)
- `article` (string, markdown)
- `citations` (array of `{title, url}`)
- `collected_at` (ISO-8601 string)
- `slug` (string; informational, not required by `storage.md`)
- `index` (integer; informational, not required by `storage.md`)

On first run, the application imports every YAML document under
`meta/data/` into the live store, transforming format as needed.
After import, new collected stories accumulate in the live store;
`meta/data/` is **never modified**.

The import must be idempotent — running it more than once does not
produce duplicates and does not re-process already-imported seed
items.

## Tests

- After first run, every YAML document in `meta/data/` is
  represented by a story in the live store.
- Files in `meta/data/` are unchanged before and after import (no
  writes, no deletions, no renames).
- Running the import a second time does not produce duplicate
  stories in the live store.
