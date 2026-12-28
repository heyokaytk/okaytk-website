# okaytk.com audit backlog

Running backlog for the monthly website audit. Each run adds a Scores row, moves fixed items to Done, and adds new findings to Open. Items TK has said no to (or that are correct as built) go under Rejected / by design so they are not raised again.

How numbers are measured: every built page (home, /events/ and each event page, /press/, /blog/ and each post), headless Chrome at 320, 360, 390, 414, 768 and 1024px, W3C Nu validator for HTML. Tap targets are counted at 390px across 12 pages, counting the invisible hit area, and skip links inside running text and the honeypot field. Mobile layout is checked twice: with the Google web fonts loaded and with them blocked (what a phone shows while fonts load, or if they fail).

## Scores

| Date | Pages clipped on mobile | Tap targets under 44px | HTML errors | Heading-level errors | Raw colours / z-indexes in CSS | Local images without width/height | Broken internal links | Generated output stale |
|---|---|---|---|---|---|---|---|---|
| 2026-12-01 (before) | 3 (home 320, press 320-360, event pages: flyer covers details) | 197 | 1 | 1 | 20 / 2 | 11 | 0 | No |
| 2026-12-01 (after) | 0 | 0 | 0 | 0 | 0 / 0 | 0 | 0 | No |
| 2026-12-28 (before) | 1 (home 320-360 before web fonts load: Clientele grid, 2px) | 3 (past event names on /events/, 27px tall) | 0 | 0 | 0 / 0 | 0 | 0 | Yes (Boxing Day still listed as upcoming) |
| 2026-12-28 (after) | 0 | 0 | 0 | 0 | 0 / 0 | 0 | 0 | No |

## Open

### Needs TK (visible copy, prices, event details or design)

- NYE at Lot Six (urgent, event is Dec 31): the site does not match the ticket page as of Dec 28. (2026-12-28)
  - Price: site says $100. The $100 tier (with Season Pass) and Tier 1 are sold out; Tier 2 is $70 and goes up after. Proposed: `"price": 70` in events.json.
  - Season Pass line ("Last week for a free 2027 Season Pass: tickets bought by Dec 15...") is out of date. Season passes are closed. Proposed: remove the sentence.
  - After party: site says every ticket includes fast-track entry to The Toothy Moose. Ticket page says that is for season pass holders only. Proposed: remove it from the list of what every ticket includes.
  - Site says "after nine years of R&B nights"; ticket page says "Ten years of Bump & Grind". Proposed: "ten years".
  - Ticket page adds 5x entries into the B&G Grand Prize (draw Dec 30). Optional: add it.
- Press kit link says "Download EPK (PDF, 8 MB)". The PDF is now 1.5 MB. Proposed: "PDF, 1.5 MB" (in build.js). (2026-12-28)
- No upcoming events after NYE. From Jan 1 the homepage and /events/ will show "New dates are on the way. Sign up below to hear first." Add 2027 dates to events.json when you have them. (2026-12-28)
- Blog SEO: post titles have no brand ("Welcome to the Blog"), and /blog/ has a 42-character meta description. Proposed: titles like "Welcome to the Blog - OKAY TK" and a /blog/ description of about 120 characters. (2026-12-28)

### Backlog (agent can do later)

- Desktop nav links (About, Events, Mixes, Clientele, Blog) are 16px tall at 1024px. Fine for a mouse; a tablet held sideways would use them by touch. Low priority. (2026-12-28)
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

- 2026-12-28: Rebuilt. Boxing Day moved to Past; NYE is now "Next up"; Boxing Day removed from homepage Event schema, /events/ ItemList and llms.txt.
- 2026-12-28: After the last listed event ends and before the next build, the homepage and /events/ showed an empty Upcoming section (and the homepage flyer wall was blank). The build now ships the existing "New dates are on the way" note hidden, and site.js shows it (and hides the empty flyer wall) once every listed event has ended. Tested with the clock set to Jan 2, 2027.
- 2026-12-28: Event name links (homepage and /events/, upcoming and past) get the invisible 44px hit area. Tap targets under 44px at 390px: 3 to 0.
- 2026-12-28: Hero "Next up" badge gets an invisible 44px-tall hit area (was 41px at 768px).
- 2026-12-28: Homepage Clientele grid at 320-360px clipped 2px while the web fonts load (fallback font is wider). Columns are now `minmax(0,1fr)`; no change once Bebas Neue loads.
- 2026-12-28: EPK PDF recompressed: photos re-encoded as JPEG quality 90 at the same pixel size. 7,703 KB to 1,507 KB. Page renders compared: PSNR 47.4 / 50.9 dB, SSIM 0.992 / 0.997.
- 2026-12-28: Mixcloud iframe titles (screen reader names) used an em dash; now a regular hyphen.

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
- Mixcloud player console errors (checked on the live site 2026-12-28 with a desktop Chrome user agent): CORS errors on Mixcloud's own app.mixcloud.com tracking calls and an encrypted-media permissions warning, all from inside Mixcloud's iframe. Adding `encrypted-media` to the iframe's `allow` did not clear the warning in testing. Third-party, not fixable from the site.
- Cloudflare Web Analytics beacon confirmed present on the live site (2026-12-28).
- Formspree `_subject` values use an em dash. They are email subject lines sent to TK, not site copy.
