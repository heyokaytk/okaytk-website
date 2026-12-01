# okaytk.com audit backlog

Running backlog for the monthly website audit. Each run adds a Scores row, moves fixed items to Done, and adds new findings to Open. Items TK has said no to (or that are correct as built) go under Rejected / by design so they are not raised again.

How numbers are measured: every built page (home, /events/ and each event page, /press/, /blog/ and each post), headless Chrome at 320, 360, 390, 414, 768 and 1024px, W3C Nu validator for HTML. Tap targets are counted at 390px across 12 pages, counting the invisible hit area, and skip links inside running text and the honeypot field.

## Scores

| Date | Pages clipped on mobile | Tap targets under 44px | HTML errors | Heading-level errors | Raw colours / z-indexes in CSS | Local images without width/height | Broken internal links | Generated output stale |
|---|---|---|---|---|---|---|---|---|
| 2026-12-01 (before) | 3 (home 320, press 320-360, event pages: flyer covers details) | 197 | 1 | 1 | 20 / 2 | 11 | 0 | No |
| 2026-12-01 (after) | 0 | 35 (all shimmer CTAs, see Open) | 0 | 0 | 0 / 0 | 0 | 0 | No |

## Open

### Needs TK (visible copy, prices, event details or design)

- **Shimmer CTAs are under 44px tall.** Nav "Book Now" (34px), event page "Get Tickets" and "Book Now" (34px), "Sign Me Up" (42px), hero "Book Now" (42px). Their `overflow:hidden` (for the shimmer) clips an invisible hit area, so the only fix is more padding, which makes them about 10px taller. Proposal: vertical padding 9px to 14px on `.tk-nav-cta` and `.tk-event-ticket`, 13px to 14px on the hero and signup buttons. (2026-12-01)
- **Boxing Day price.** Site says $10. Bloom Tickets now shows Early Bird $10 and General Admission $15. Proposal: show "$10-15" or "From $10", and switch the schema to a price range. (2026-12-01)
- **Event schema has no `organizer`.** Google lists it as recommended. Needs TK to say who organizes each event (for example "Another Okay Event" or "Bump & Grind" for TK's own nights, the venue for gigs like Garrison Grand or the Wanderers). I can add an optional `organizer` field to events.json and the build. (2026-12-01)
- **Meta descriptions too long.** Event pages use the full event description plus the date: NYE 526 chars, Boxing Day 373, Bump & Grind Nov 20 266. /press/ is 209. Google cuts them at about 155, so the date never shows. Proposal: an optional short `summary` in events.json for the meta description (falls back to the current text), and shorter /press/ wording. (2026-12-01)
- **One primary CTA per view.** On desktop the sticky nav "Book Now" and the hero "Book Now" are both on screen. Event pages show nav "Book Now" and "Get Tickets" together, and the homepage flyer wall has one black "Tickets" button per event. Confirm whether the nav button and per-event ticket buttons are allowed; if yes I will move this to Rejected / by design. (2026-12-01)
- **Booking form has no spam honeypot.** The newsletter forms send a hidden `_gotcha` field to Formspree, the booking form does not. Adding one is invisible to visitors. (2026-12-01)

### Backlog (agent can do later)

- EPK PDF is 7.7 MB. Try a visually identical recompression of its images next run. (2026-12-01)
- Mixcloud player embed on the August blog post logs console errors in the audit sandbox because its API is blocked there. Check in a real browser next run before treating it as a site issue. (2026-12-01)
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

## Rejected / by design

- Nu validator errors for `image-set()` in hero and photo-break backgrounds. The validator's CSS parser is out of date; `image-set()` with `type()` is valid and has a plain `url()` fallback before it.
- `<meta name="theme-color" content="#f5f3ee">` and the `%230d0d0d` stroke in the select-arrow SVG data URI use raw colours. CSS variables cannot work in either place.
- Mixcloud cover images have no width/height. They sit in fixed 1:1 `aspect-ratio` boxes, so they cause no layout shift.
- Hero and photo-break fallback JPGs are about 1 MB each at near-maximum quality. Only browsers without WebP load them, and recompressing at quality 85-90 visibly softens the film grain. Flyers were also tested: recompressing made them larger. Leave as is.
- Overlapping hit areas between closely stacked links (wrapped footer links, the two booking-section links): a tap in the gap goes to the nearer link. Expected with this technique; targets still meet WCAG 2.5.8 spacing.
- Formspree endpoint returns 405 to a GET request. It only accepts POST; this is expected.
- Cloudflare-injected analytics do not appear in source (settled).
- `.ics` DTSTAMP equals the event start, so builds stay byte-for-byte reproducible.
