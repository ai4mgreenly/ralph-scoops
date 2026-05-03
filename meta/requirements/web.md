# Web UI

A web server reads the live store (see `storage.md`) and serves a
browseable view of the stories: a paginated index, and a detail
page per story.

## Time zone for displayed times

`collected_at` is recorded in US Central Time at story creation
(see `storage.md`), so the displayed time is just the stored value
formatted for output — no time-zone conversion happens at render.

The `today` and `yesterday` labels on the index are computed
against the current Central date — not the host machine's local
date — so the boundary follows the same zone the timestamps were
recorded in.

## Index page

The index is a paginated, reverse-chronological list of stories.
Each row is laid out in two columns:

- a left column containing the date and time the story was
  collected
- a right column containing the title — the title is a link to
  that story's detail page

Long titles wrap within the right column; they never wrap back
underneath the date/time column.

The date/time renders as:

- `today HH:MM` when the story was collected on the current local
  date
- `yesterday HH:MM` when the story was collected on the previous
  local date
- `YYYY-MM-DD HH:MM` for any older story

Adjacent rows are separated by a subdued horizontal divider — a
thin, light-gray line that delineates entries without competing
visually with the title text.

Pagination URL scheme (`?page=N`, `/page/N`, etc.) is the
implementer's choice. The visible pagination control consists of,
in order:

- a small pill/button-styled link labeled `prev`
- the text `page N of M` (e.g. `page 3 of 19`)
- a small pill/button-styled link labeled `next`

The labels read exactly `prev` and `next` — no square brackets
appear in the rendered output; the brackets in earlier drafts of
this spec were shorthand for "this is a button," not literal text.
On the first page the `prev` button is absent or inactive; on the
last page the `next` button is absent or inactive.

## Detail page

Each story has a permanent URL. The detail page shows:

- title
- date and time the story was collected (`collected_at`),
  rendered in the same font and the same subdued gray color used
  for the date/time column on the index
- the article body, rendered from its markdown source; every URL
  in the article (markdown links and bare URLs) renders as an
  active HTML link
- the citations list — each `{title, url}` rendered as an active
  link

A subdued horizontal divider — the same style used between rows
on the index — is rendered after the article body and after each
entry in the citations list. Multiple horizontal dividers never
appear consecutively — between fields or after them. Exactly one
divider follows the article body, exactly one divider follows
each citation, and no other dividers are rendered on the page.

In this spec, a "horizontal divider" means **any** visible
horizontal line in the rendered output — an `<hr>` element, a
`border-top` or `border-bottom` on a content element, a
`box-shadow`-based rule, or any other markup or CSS that produces
a visible line. The single-divider count covers all such lines
together. A citation `<li>` with both an `<hr>` after it and a
`border-bottom` on the `<li>` itself counts as two consecutive
dividers and is forbidden.

URL scheme for the detail page is the implementer's choice
(`/story/<id>`, `/s/<slug>`, etc.).

A back link is rendered at the top of the detail page, before the
story title. The back link is styled as the same small pill/button
used for the index pagination's `prev` and `next` controls; its
label is exactly `back`. No square brackets appear in the rendered
output — the brackets in earlier drafts of this spec were
shorthand for "this is a button," not literal text.

Following the back link returns the visitor to the same page of
the index from which they navigated — clicking a title on index
page 3 yields a detail page whose back link returns to index page
3, not to page 1 and not generically to the previous browser
location. If a detail page is reached directly (e.g. opening the
URL without first visiting the index), the back link returns to
index page 1. The implementer chooses the mechanism (query
parameter on the detail URL, `Referer` header, in-page history
script, etc.); only the behavior is specified.

## Styling and responsiveness

Pages are styled for comfortable blog reading: a readable font, a
generous line-height, a constrained content width so lines do not
stretch uncomfortably wide on a large monitor, adequate spacing
between rows in the index and between paragraphs in the article.

The palette is monochrome: all text is rendered in shades of black
or gray — no chromatic hues anywhere, including in links and
link-hover states. The date/time column on the index uses a more
subdued (lighter) shade of gray than the title text so the title
reads as the primary content.

On the index page, link text carries no underline in its default
state; an underline appears only on `:hover`. Link text retains
its grayscale color in both states.

Pages render correctly at both phone-width and laptop-width
viewports — text reflows, no horizontal scrolling, the pagination
control and article remain legible at narrow widths.

## Tests

- [R-WEB-D7RBQ48] The index page renders rows in reverse-chronological order by
  `collected_at`.
- [R-WEB-D7RBQ4G] Each row on the index displays the story's date, time, and
  title.
- [R-WEB-D7RBQ4O] Each row's title is an active HTML link that resolves to that
  story's detail page.
- [R-WEB-D7RBQ50] Each row uses a two-column layout: the date/time occupies a
  left column, the title occupies a right column. When a title is
  long enough to wrap, the wrapped lines remain within the title
  column and do not flow underneath the date/time.
- [R-WEB-D7RBQ58] Adjacent rows on the index are separated by a horizontal divider
  (an `<hr>` element between them, a `border-bottom` on the row,
  or equivalent) rendered in a subdued (light) gray.
- [R-WEB-D7RBQ5G] A story whose `collected_at` falls on the current Central date
  renders its date column as `today HH:MM`.
- [R-WEB-D7RBQ5O] A story whose `collected_at` falls on the previous local date
  renders its date column as `yesterday HH:MM`.
- [R-WEB-D7RBQ60] A story whose `collected_at` is older than yesterday renders its
  date column as `YYYY-MM-DD HH:MM`.
- [R-WEB-D7RBQ68] The date/time column on the index renders in a different (more
  subdued) gray than the title text — the resolved CSS color of
  the date/time element is not the same as the title's.
- [R-WEB-D7RBQ6G] On the index page, link elements have `text-decoration: none`
  (or equivalent) in their default state and show an underline on
  `:hover`.
- [R-WEB-D7RBQ6O] All text on the page renders in grayscale — every text element's
  computed `color` has equal red, green, and blue components — on
  both the index page and the detail page.
- [R-WEB-D7RBQ70] Pagination divides the full list across multiple pages and is
  reachable via documented URLs.
- [R-WEB-D7RBQ78] The pagination control renders, in order: a `prev` link styled
  as a small pill or button, the text `page N of M`, and a `next`
  link styled as a small pill or button. The labels read exactly
  `prev` and `next` — no `[` or `]` characters appear in the
  rendered pagination control. The `prev` button is absent or
  inactive on page 1; the `next` button is absent or inactive on
  the last page.
- [R-WEB-D7RBQ7G] A story added to the live store after the previous request
  appears in the next request's index listing.
- [R-WEB-D7RBQ7O] The detail page for a story shows the story's title, date, time,
  full article body, and citations.
- [R-WEB-D7RBQ80] The detail page includes a back link rendered before the story
  title in the page's DOM.
- [R-WEB-D7RBQ88] The back link on the detail page is styled as the same
  pill/button used for the pagination `prev` and `next` controls
  on the index. Its label reads exactly `back` — no `[` or `]`
  characters appear in the rendered back link.
- [R-WEB-D7RBQ8G] Following the back link from a detail page that was entered by
  clicking a story title on index page N returns the visitor to
  index page N.
- [R-WEB-D7RBQ8O] Following the back link from a detail page entered directly
  (without a referring index page) returns the visitor to index
  page 1.
- [R-WEB-D7RBQ90] URLs in the article body render as active HTML `<a>` links.
- [R-WEB-D7RBQ98] Each citation in the citations list renders as an active link to
  its `url`.
- [R-WEB-D7RBQ9G] On the detail page, the date/time element renders in the same
  font (font-family, size, weight) and the same subdued gray
  color as the index page's date/time column.
- [R-WEB-D7RBQ9O] On a detail page with N citations, exactly N+1 visible
  horizontal lines appear in the rendered output — counting
  `<hr>` elements, CSS borders/box-shadows that paint a
  horizontal rule, and any other source of a visible line
  together. The N+1 lines fall one after the article body and
  one after each citation entry; the divider style matches the
  index row divider.
- [R-WEB-D7RBQA0] No two visible horizontal lines (from any source — `<hr>`,
  `border-bottom`, etc.) ever appear consecutively in a rendered
  detail page, whether between fields or after the last field.
- [R-WEB-D7RBQA8] Every page response includes a `<meta name="viewport"
  content="width=device-width...">` tag.
- [R-WEB-D7RBQAG] Every page response includes or references CSS, and the served
  CSS contains `font-family`, `line-height`, and a width constraint
  (`max-width` or equivalent) on the main content container.
- [R-WEB-D7RBQAO] At a 375px viewport (a typical phone width), the rendered index
  page has no element extending past the viewport horizontally and
  the page has no horizontal scroll.
- [R-WEB-D7RBQB0] At a 375px viewport, the rendered detail page has no element
  extending past the viewport horizontally and the page has no
  horizontal scroll.
