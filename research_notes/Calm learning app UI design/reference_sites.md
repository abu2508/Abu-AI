# Reference sites teardown: thebrain.aquest.it, fourstripes.com.au, almosthuman.tech

Method: Playwright + Chromium, 1440x900 desktop and iPhone 13 emulation, 22 Dec 2026. Screenshots in /tmp/claude-0/s/259978753359/scratchpad/ui/ref-<site>-<desktop|phone>.png (plus -desktop-full.png). Computed styles read from the live DOM. All three are marketing sites (an unnamed brand/product site, a Perth branding agency, a product studio), not study tools. Their calm comes from marketing-page conditions (one message, no tasks, no dense data), so transfer is partial. "Inferred" marks my own reading, not observation.

## thebrain.aquest.it

### Takeaway
Could not be analysed. Every request was blocked by Cloudflare, so nothing about its design was observed.

### Cited Findings
- curl with a browser user agent returned HTTP 403 and a 5.6 KB Cloudflare "Sorry, you have been blocked" page (title "Attention Required! | Cloudflare") — [thebrain.aquest.it](https://thebrain.aquest.it/)
- Headless Chromium desktop got the same 403 block page. Phone emulation got a Cloudflare "Just a moment..." challenge that never cleared in 45 s — [thebrain.aquest.it](https://thebrain.aquest.it/)
- WebFetch also got HTTP 403 — [thebrain.aquest.it](https://thebrain.aquest.it/)
- The Wayback availability API returned no archived snapshots for the domain — [Wayback API](https://archive.org/wayback/available?url=thebrain.aquest.it)

### Inferences
- The site sits behind Cloudflare bot protection. The owner's own browser will see the real page, so the owner or coordinator should open it and supply a screenshot. I describe nothing about its type, colour, layout or motion rather than guess.

### Gaps
- All per-site questions (layout, type, colour, motion, nav, mobile) are unanswered for this site. I did not run a WebSearch for secondary descriptions because they would not be first-hand observations.

## fourstripes.com.au (Perth branding and web design agency)

### Takeaway
Calm and premium here come from a warm off-white page, one sans typeface, very large light-weight headlines, a single nav control ("Menu") and full-bleed photo/video. It is a long editorial scroll built on GSAP + Lenis (smooth-scroll and scroll-triggered animation). Type, space and palette restraint transfer. The motion layer and imagery do not.

### Cited Findings
Observed on the live page (desktop 1440x900 and iPhone 13), [fourstripes.com.au](https://fourstripes.com.au/):
- **Screen density:** the desktop first screen holds the logo, a "Menu" button, one two-line statement and the top of a video band. The hero statement is the only text. The page is 5,746 px tall on desktop (about 6.4 screens) and 5,871 px on phone. The DOM contains 20 images, 9 videos and 10 SVGs. The 16 interactive elements counted "above the fold" include off-screen and hidden menu items, so it overstates what the user sees.
- **Layout and spacing:** 44 px side margins on desktop. The hero statement is left-aligned with a large empty band above and below, followed by a full-bleed video section. Later sections alternate backgrounds: off-white, near-black, white, off-white, lime accent block, black footer. Sections include a horizontal accordion of four "expertise" cards (one expanded, three collapsed to vertical labels), a card carousel with Prev/Next, a row of news cards and a footer link grid.
- **Type:** body font is "Saans" (sans) with "Source Serif 4" as a secondary serif for some statements. The H1 computes to 51.2 px, weight 400, on desktop and 25 px on phone. Hero line length is about 1,100 px (roughly 45 characters per line). Intro paragraph is 20.8 px / 29 px line-height at about 608 px wide (a comfortable measure). Small labels are about 13.9 px, grey rgb(90,90,90). Weight contrast is minimal (400 throughout); hierarchy comes from size.
- **Colour:** page background rgb(248,247,245) warm off-white, text rgb(23,23,23), near-black sections, one acid-lime accent (pills, "10+ Years" block, CTA). Photography supplies the strong colour (yellow shirt in screenshots). No gradients seen.
- **Motion:** the HTML references gsap about 107 times, Lenis about 30 and ScrollTrigger about 17. Several elements load at low opacity (the H1 computed colour was rgba(23,23,23,0.2) at capture; headline text in later sections appears faded in screenshots) and fade in on scroll. A cursor X/Y coordinate readout sits near the hero. The CSS contains 17 `prefers-reduced-motion` rules and the scripts check `matchMedia('(prefers-reduced-motion: reduce)')` at least 4 times, so reduced-motion is handled to some degree (I did not test the result). Video has an explicit Pause/Play pill.
- **Navigation and CTAs:** desktop and mobile both show only the logo and a "Menu" hamburger. The full nav lives behind it (I did not open it). Visible CTAs are small pills ("Explore our work", "Explore expertise", "About us", "See all latest", "Start a Project"). There is no single dominant CTA; "Start a Project" appears near the footer.
- **Mobile:** responsive. No horizontal overflow (scrollWidth 390 = viewport). H1 shrinks to about 25 px and wraps to 4 lines. The hero video stacks under the text with a Play button; sections become single column.

### Inferences
- The calm comes from: one typeface at light weight, large headline-to-body size ratio, lots of empty background, warm off-white instead of pure white, one accent colour used sparingly, and one idea per section.
- Low-opacity text states (about 0.2 alpha pre-reveal; faded section headings in the full-page screenshot) would fail contrast if they were a resting state. The full-page screenshot probably shows pre-animation states, so this is a capture artefact, but it shows reveal animations can leave text unreadable if JS fails or the user scrolls fast.
- Muted grey labels (13.9 px on off-white) are probably near the AA limit; I did not compute a ratio.

### Gaps
- Menu contents and hover/transition behaviour were not opened. Contrast ratios were not calculated. Reduced-motion behaviour was not tested by emulation.

## almosthuman.tech (product studio, "Almost Human")

### Takeaway
A dark, high-polish page with an uppercase wide display headline, a carousel of product mockups and pill CTAs. It feels premium but is much busier than the other two (28,252 px tall on desktop, 148 images, canvas element). The restraint is in the first screen only. The hero pattern and CTA style transfer. The length and imagery do not.

### Cited Findings
Observed on [almosthuman.tech](https://almosthuman.tech/):
- **Screen density:** the desktop first screen has: logo, 6 nav links (Services, Solutions, Approach, Industries, About, Pricing), 2 pill CTAs in the header ("Book a 30-min call", "Send a brief"), a one-line headline, a horizontal strip of about 10 mockup images, a 4-line intro paragraph, 4 stats, 6 client logos, 2 CTA pills repeated, and a text link ("Not sure yet?..."). That is roughly 25 or more distinct items, so it is dense despite the dark calm look. The page is 28,252 px tall on desktop (about 31 screens) and 16,027 px on phone, with 148 images, 1 canvas, 23 SVGs and 18 `prefers-reduced-motion` CSS rules.
- **Layout and spacing:** the hero headline is centred; below it a mockup strip, then a two-column block with intro text left and stats right. Left margin about 80 px; generous vertical gaps between hero, strip and intro.
- **Type:** fonts in use: Geist (body), "FK Raster Grotesk", "PP Editorial New" (serif/editorial) and a custom "AHA" display face. H1 "SHIP FAST. STAY HUMAN." is 56 px, weight 400, uppercase, extended grotesque, 30 px on phone. Body copy in the hero is about 18-20 px with relaxed line-height (visible in screenshot), about 430 px measure. Small text 11-12 px at 50% opacity.
- **Colour:** near-black background in the screenshot (computed body background rgb(245,245,247) so the page switches between light and dark sections or themes), white text, white pill buttons with a blue glowing dot on the primary one. Mockup imagery supplies grey and some colour. Secondary text is rgba(…,0.5), i.e. low contrast on dark.
- **Motion:** an intro animation class `is-intro` is added unless `prefers-reduced-motion: reduce`, a `nointro` query flag or a URL hash is present (so the intro plays on first visit only, inferred from `introDue()`); a looping/auto-scrolling image strip and a canvas element are present. The reduced-motion check is in the page script.
- **Navigation and CTAs:** desktop shows a full horizontal nav plus 2 CTAs; phone collapses to logo + "Menu". Two near-equal pills ("Book a free 30-min call" primary white with glow, "Send a brief" secondary) plus a third quiet text link. Mobile CTA is a full-width pill.
- **Mobile:** responsive, no horizontal overflow (scrollWidth 390). Headline wraps to 2 lines at 30 px; the image strip becomes a partial-bleed carousel; the CTA is a full-width pill under the intro.

### Inferences
- Premium feel comes from the dark ground, large wide uppercase headline, polished product imagery and pill buttons with soft glow. It reads as calm mainly because only the headline is large and the rest sits at body size with ample gaps.
- Hero stats, logos and two CTAs make this less "one idea per screen" than Four Stripes.
- 50%-opacity small text is likely to be below AA 4.5:1 (not measured).

### Gaps
- Lower sections were not reviewed section by section; hover states, menu panel and auto-scroll speed untested. Light/dark switching mechanism not identified (computed body background was light while the screenshot is dark).

## Transfer assessment to a dense learning app

### Takeaway
Take the typographic and spatial discipline (large type step, one accent, warm neutral background, one primary action per screen, collapsed secondary navigation, progressive reveal). Leave behind the scroll-driven storytelling, hero video/mockup imagery, faded text states and marketing copy.

### Cited Findings (what was observed that supports each call)
Transfers:
- Warm off-white (rgb 248,247,245) with near-black text (23,23,23) and a single lime accent — [fourstripes.com.au](https://fourstripes.com.au/). Reason: restrained palette lowers glare and gives focus a clear signal.
- A single typeface at weight 400, hierarchy by size, 20-21 px body at about 600 px measure — [fourstripes.com.au](https://fourstripes.com.au/). Reason: readable measure of about 60-75 characters suits lesson text.
- Logo plus one "Menu" control on desktop and mobile — [fourstripes.com.au](https://fourstripes.com.au/). Reason: fewer persistent choices. Caveat: hiding all nav costs discoverability in an app used daily, so keep 3-4 primary destinations visible.
- Pill CTA with a clear primary and quieter secondary, plus a full-width pill on phone — [almosthuman.tech](https://almosthuman.tech/). Reason: obvious single next action; large touch target.
- Accordion where one card is expanded and others collapse — [fourstripes.com.au](https://fourstripes.com.au/). Reason: progressive reveal for topic/module lists.
- Explicit Pause/Play control on any video — [fourstripes.com.au](https://fourstripes.com.au/). Reason: user control over motion.

Does not transfer:
- Lenis smooth scrolling and GSAP ScrollTrigger reveals (observed in source) — hijacks native scroll, delays content, harms reduced-motion and keyboard users. Learners need instant, predictable text.
- Text that begins at about 0.2 opacity and fades in — unreadable if JS lags; fails contrast.
- Hero video/photo bands and mockup carousels (9 videos on one site, 148 images on the other) — bandwidth cost and no learning value.
- 50% opacity small grey text (almosthuman) — below comfortable contrast for long study sessions.
- Very long single-scroll pages (5.7k to 28k px) and marketing copy, stats and logo walls — a study app needs a bounded, task-shaped screen instead.
- Cursor X/Y readout, intro animations, glowing decorative dots — purely decorative.
- Uppercase display headlines for body-level headings — slower to read; keep for rare big moments only.

### Inferences
- The pattern worth copying is "one focus per screen, secondary things collapsed until asked", implemented without scroll animation. A learning screen could be: one lesson card, one primary action ("Continue"), one quiet secondary link, with details in accordions or a side drawer.
- Dense content (code, tables, progress) needs smaller type (14-16 px) than these heroes; keep the large type step for page titles only and use whitespace between groups.
- The owner's "too many components in one place" complaint matches almosthuman's first screen (about 25 items) more than Four Stripes' (about 3). Four Stripes is the closer model.

### Gaps
- thebrain.aquest.it could not be assessed (see above), so the owner's preferred reference may carry traits not covered here.
- No contrast ratios or reduced-motion behaviour were measured; use a contrast tool before adopting any of these colours.
