# Web UI

A web server reads the live store (see `storage.md`) and serves a
single page: a paginated, reverse-chronological list of stories.

## v1 page

Each row in the list shows:

- date (e.g. `2026-04-11`)
- time (e.g. `20:55`)
- title

Pagination behavior — page size, URL scheme (`?page=N`,
`/page/N`, etc.) — is the implementer's choice.

Click-through to a per-story detail page is **not** required for
v1. The spec will grow to cover this in a future iteration.

## Tests

- The page renders rows in reverse-chronological order by
  `collected_at`.
- Each row displays the story's date, time, and title.
- Pagination divides the full list across multiple pages and is
  reachable via documented URLs.
- A story added to the live store after the previous request
  appears in the next request's listing.
