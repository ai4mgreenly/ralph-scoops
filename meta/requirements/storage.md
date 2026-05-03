# Storage

Story data — the canonical record of every story collected or
imported — lives on the filesystem under the repo root. No database
holds the canonical story content.

## Story fields

Every story has, at minimum:

- `title` — short, factual headline (one line).
- `article` — markdown body, a few sentences with inline links to
  primary sources.
- `citations` — one or more sources, each a `{title, url}` pair.
  Every URL referenced in `article` must appear in `citations`.
- `collected_at` — ISO-8601 timestamp in US Central Time (the
  `America/Chicago` zone, which observes daylight saving — `CST`
  during standard time, `CDT` during DST). The stored string
  carries the Central offset (`-06:00` or `-05:00` as appropriate);
  no runtime time-zone conversion is performed at render or read.
  Indicates when the story was collected (or, for imported seed
  stories, when the original collection happened).

## Required operations

The storage layout (filenames, directory structure, file format) is
the implementer's choice. Whatever shape it takes must support:

- **Append.** Adding a new collected story is cheap and atomic.
- **List by recency.** Producing a reverse-chronological list of
  all stories, paginated, is fast enough to serve a web request
  without noticeable delay even with thousands of stories
  accumulated.
- **Dedup by source URL.** Before each collection run, the
  collector must be able to obtain the set of source URLs already
  seen across all stored stories.
- **Hand curation.** A human operator can edit a story's text or
  remove a story entirely without using the application — by
  editing files on disk directly. The filesystem is the source of
  truth.
- **Inspectability.** A human can browse the stored stories with
  ordinary file-system tools (`ls`, `cat`, an editor) and
  understand what's there.

An in-memory or on-disk index for query speed is fine, as long as
the filesystem remains source of truth and remains accurate after
hand-edits.

## Tests

- [R-STO-D7RBQ30] Listing stories by recency returns them in reverse-chronological
  order by `collected_at`.
- [R-STO-D7RBQ38] Removing a story from the filesystem causes it to disappear from
  the application's listings on the next request.
- [R-STO-D7RBQ3G] Editing a story's `article` text on the filesystem causes the
  new text to be served on the next request.
- [R-STO-D7RBQ3O] The collector can obtain the full set of source URLs across all
  stored stories.
- [R-STO-D7RBQ40] A newly recorded `collected_at` carries the correct Central
  offset for the moment it was recorded: `-05:00` during US
  daylight saving and `-06:00` during standard time.
