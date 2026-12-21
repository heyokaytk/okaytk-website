# okaytk.com audit backlog

Running backlog for the monthly website audit. Each run adds a Scores row, moves fixed items to Done, and adds new findings to Open. Items TK has said no to (or that are correct as built) go under Rejected / by design so they are not raised again.

How numbers are measured: every built page (home, /events/ and each event page, /press/, /blog/ and each post), headless Chrome at 320, 360, 390, 414, 768 and 1024px, W3C Nu validator for HTML (current release, from the `vnu-jar` npm package). Tap targets are counted at 390px across 12 pages, counting the invisible hit area, and skip links inside running text and the honeypot field. From 2026-12-21 the hit area is measured from the element box and its `::after` box, so closely stacked links that share space (see Rejected / by design) are not counted as small.

## Scores

| Date | Pages clipped on mobile | Tap targets under 44px | HTML errors | Heading-level errors | Raw colours / z-indexes in CSS | Local images without width/height | Broken internal links | Generated output stale |
|---|---|---|---|---|---|---|---|---|
| 2026-12-01 (before) | 3 (home 320, press 320-360, event pages: flyer covers details) | 197 | 1 | 1 | 20 / 2 | 11 | 0 | No |
| 2026-12-01 (after) | 0 | 0 | 0 | 0 | 0 / 0 | 0 | 0 | No |
| 2026-12-21 (before) | 0 | 3 (/events/ past event names) | 0 | 0 | 0 / 0 | 0 | 0 | No |
| 2026-12-21 (after) | 0 | 0 | 0 | 0 | 0 / 0 | 0 | 0 | No |

## Open

### Needs TK (visible copy, prices, event details or design)

- NYE at Lot Six is out of date against Bloom Tickets (checked 2026-12-21). Site says $100; Bloom sells Tier 1 General Admission at $60 and says "2027 Season Passes are closed". The page still says "Last week for a free 2027 Season Pass: tickets bought by Dec 15 include one", and "every ticket includes ... fast-track entry to the after party", while Bloom says fast track is for season pass holders. Proposed: `price` 60, drop the season pass sentence, confirm the fast-track line. (2026-12-21)
- Boxing Day shows "$10–15". Bloom shows Early Bird sold out and General Admission at $11.38, the same as Early Bird. Confirm the range is still right, or set `price` 10 and remove `priceMax`. (2026-12-21)
- EPK link on /press/ says "Download EPK (PDF, 8 MB)". The PDF is now 1.6 MB. Proposed: "Download EPK (PDF, 1.6 MB)". (2026-12-21)
- /blog/ is the only page with no booking link and no newsletter signup. Proposed: add the same signup block the posts use. Also its meta description is 42 characters ("Thoughts, stories, and notes from OKAY TK."). Proposed: "Notes, mixes and stories from OKAY TK, a Halifax DJ and event curator." And the first post's title tag is "Welcome to the Blog" with no name in it. Proposed: "Welcome to the Blog - OKAY TK". (2026-12-21)

### Backlog (agent can do later)

- Past events keep `availability: InStock` in their schema. Google ignores past events, so low priority. (2026-12-01)

## Done

- 2026-12-01: Event pages on phones (760px and under): the flyer stayed `position:sticky`, followed the scroll and covered the Where/Entry box and the Get Tickets button. The mobile `position:static` rule lost on specificity; fixed.
- 2026-12-01: Homepage at 320px: "Event planners: see the press kit" link could not wrap and pushed the booking section 13px past the screen edge. It now wraps.
- 2026-12-01: /press/ at 320-360px: press photo grid overflowed (by 35px at 320) because "Download high-res" could not wrap. Grid columns now `minmax(0,1fr)` and the link wraps between words.
- 2026-12-01: Invisible 44x44px hit areas for the hamburger, nav logo, section links, back links, blog "Read" links, footer links, hero "Listen to Mixes" and non-shimmer ticket buttons. Tap targets under 44px: 197 to 35.
- 2026-12-01: /events/ skipped a heading level (h1 then h3). Upcoming event names under the h1 are now h2; the homepage keeps h3 under its h2.
- 2026-12-01: build.js reads image sizes and adds width/height to flyers (homepage and event pages), press photo previews and images in blog posts, so the page doesn't jump while they load.
- 2026-12-01: Replaced 20 raw rgba() colours and 2 raw z-indexes in styles.css and the homepage `<style>` with `--tk-*` tokens of the same value (`--tk-bg-rgb`, `--tk-ink-rgb`, `--tk-gold-rgb`, `--tk-black-rgb`, `--tk-white-rgb`, `--tk-z-lift`).
- 2026-12-01: AUDIT.md added to .assetsignore so the backlog is not served on the live site.
- 2026-12-01 (TK approved): Black buttons are now 44px tall: nav "Book Now", `.tk-event-ticket` and `.tk-event-ticket-dim` (34px before), hero "Book Now" and "Sign Me Up" (42px before), mobile menu "Book Now" (43px before). Tap targets under 44px: 35 to 0.
- 2026-12-01 (TK approved): Boxing Day price shows "$10–15". New `priceMax` field in events.json; a range becomes an `AggregateOffer` in the schema.
- 2026-12-01 (TK approved): Event schema has `organizer`, defaulting to "Another OKAY Event" (override per event with `organizer` in events.json).
- 2026-12-01 (TK approved): Every event has a short `summary` used for its meta description (all event pages now 102-154 characters, were up to 526). The build warns when `summary` is missing or the description passes 160. /press/ meta description shortened to 120 characters. Documented in CLAUDE.md.
- 2026-12-01 (TK approved): Booking form has a hidden `_gotcha` honeypot field, like the newsletter forms. `.tk-sr` now keeps its 1px size inside forms that size every input.
- 2026-12-01 (TK approved): Booking thank-you message changed from "Thanks — I'll get back to you soon." to "Thanks! I'll get back to you soon." No em dashes left in visible site copy.

- 2026-12-21: Past event names on /events/ (and any single-line event name) were 27px tall tap targets. They now get the same invisible 44px hit area as other small links. No visual change (screenshots compared). Tap targets under 44px: 3 to 0.
- 2026-12-21: EPK PDF recompressed: the four photos were stored lossless; now JPEG quality 92 at the same pixel size. 7,703 KB to 1,594 KB. Rendered pages compare at 50-53 dB PSNR (visually identical).
- 2026-12-21: /blog/ now has `Blog` and `BreadcrumbList` schema; each post adds a `BreadcrumbList`.

## Rejected / by design

- One primary CTA per view (decided 2026-12-01): the nav "Book Now" is site chrome and doesn't count, and each event's ticket button is that event's primary action, so lists of events can show one each. Rule in CLAUDE.md now reads "one per content section". Don't flag the nav button sitting next to the hero button or a ticket button.
- Nu validator errors for `image-set()` in hero and photo-break backgrounds. The validator's CSS parser is out of date; `image-set()` with `type()` is valid and has a plain `url()` fallback before it.
- `<meta name="theme-color" content="#f5f3ee">` and the `%230d0d0d` stroke in the select-arrow SVG data URI use raw colours. CSS variables cannot work in either place.
- Mixcloud cover images have no width/height. They sit in fixed 1:1 `aspect-ratio` boxes, so they cause no layout shift.
- Hero and photo-break fallback JPGs are about 1 MB each at near-maximum quality. Only browsers without WebP load them, and recompressing at quality 85-90 visibly softens the film grain. Flyers were also tested: recompressing made them larger. Leave as is.
- Overlapping hit areas between closely stacked links (wrapped footer links, the two booking-section links): a tap in the gap goes to the nearer link. Expected with this technique; targets still meet WCAG 2.5.8 spacing.
- Formspree endpoint returns 405 to a GET request. It only accepts POST; this is expected.
- Cloudflare-injected analytics do not appear in source (settled).
- `.ics` DTSTAMP equals the event start, so builds stay byte-for-byte reproducible.
- Mixcloud player console errors (homepage and the August post). They come from inside Mixcloud's own iframe (player-widget.mixcloud.com calling app.mixcloud.com), not from site code, so nothing in the repo can fix them. (2026-12-21)
- Ticketmaster returns 403 to scripted link checks (bot protection). Only the past Wanderers event uses it. (2026-12-21)
