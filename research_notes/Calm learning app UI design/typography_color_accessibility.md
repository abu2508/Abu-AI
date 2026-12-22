# Typography, spacing, colour, motion and accessibility guidance for a calm mobile study app (adult learner)

Research date: 2026-12-22. Method note: WebFetch returns small-model summaries of pages, so quotes below are as relayed by the fetch tool from the named W3C page. Items marked [UNVERIFIED] come from my background knowledge or secondary summaries and were not confirmed against a primary page this session.

## 1. Readable body text: sizes, line length, line height, fonts

### Takeaway
Primary-source numbers I could verify: WCAG 1.4.12 text-spacing minimums (line height 1.5, paragraph spacing 2x, letter 0.12, word 0.16), WCAG 1.4.8 (AAA) line length at most 80 characters, and Baymard's 50-75 characters. Apple's Dynamic Type table and Material's type scale could NOT be fetched, so exact point sizes are unverified. Line-length numbers are convention more than strong experimental evidence.

### Cited Findings
- WCAG 1.4.12 Text Spacing (AA): content must remain usable when the user sets line height to at least 1.5x font size, spacing after paragraphs to at least 2x font size, letter spacing to at least 0.12x, word spacing to at least 0.16x. This is a "must not break when the user overrides" requirement, not a mandate for default styling — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- WCAG 1.4.8 Visual Presentation (AAA): line width no more than 80 characters (40 if CJK); line spacing at least space-and-a-half within paragraphs; paragraph spacing at least 1.5x line spacing; text not justified; users can resize text up to 200 percent without assistive tech — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- Baymard recommends 50-75 characters per line including spaces; cites Ruder's 50-60 as optimal; says tests found lines over ~100 characters fatiguing; on mobile portrait the narrow viewport usually keeps lines in range, but landscape can exceed 80, so constrain width. Suggested CSS max-width about 70ch or 34em, tuned per font — [Baymard](https://baymard.com/blog/line-length-readability)
- Line-length empirical evidence: Bernard, Fernandez and Hull (2002), Usability News 4.2, was a desktop online study; adults mostly preferred a medium line length, and preference did not translate to faster reading (secondary summary). I found little that directly tests line length on mobile. A low-vision study reportedly found at least 13 characters per line needed to read at 80% of normal speed (secondary summary, not verified at source) — [search results summary](https://core.ac.uk/download/19439617.pdf) and [Baymard](https://baymard.com/blog/line-length-readability)
- Apple default sizes [UNVERIFIED, Apple HIG page returned no body to the fetch tool; this is the fetch model's general knowledge]: at default "Large" content size, Body 17 pt, Headline 17 pt semibold, Callout 16, Subheadline 15, Footnote 13, Caption 1 12, Caption 2 11, Title 3 20, Title 2 22, Title 1 28, Large Title 34 — [HIG Typography](https://developer.apple.com/design/human-interface-guidelines/typography). A web app cannot use iOS Dynamic Type directly except via `font: -apple-system-body` in Safari (not verified), so use rem units and respect user font-size settings.
- Material 3 type scale values: page body could not be fetched; no verified numbers — [M3 type scale](https://m3.material.io/styles/typography/type-scale-tokens)

### Inferences
- Reasonable defaults for a design system: body 16-18 px (1rem min; 17-18 matches iOS feel), line height 1.5-1.6 for body, paragraph spacing about 1em-1.5em in default styling, `max-width: 65ch` for reading text. These sit inside the verified WCAG/Baymard ranges but the exact picks are convention.
- Because WCAG 1.4.12 is a robustness test, build with unitless line-height and avoid fixed-height text containers so user overrides do not clip.

### Gaps
- Verified Apple Dynamic Type table (xSmall to AX5) and Material 3 scale values: pages did not load. Report writer should mark as unverified or fetch the HIG typography table.
- Evidence on system fonts vs custom fonts, sans vs serif, monospace size for code, and code wrap vs horizontal scroll: not researched (tool budget). No verified findings.

## 2. Spacing scales and whitespace evidence

### Takeaway
No verified source in this session for 4pt/8pt grid specifics. Empirical whitespace evidence is thin: the one study I found suggests margins help comprehension in a small sample; "whitespace equals calm" is mostly designer convention.

### Cited Findings
- "Lin 2004" could not be found. The matching 2004 study is Chaparro, Baker et al., Usability News, comparing four white-space layouts: margins affected reading speed and comprehension more than the no-margin text; leading did not affect performance but affected preference; one secondary summary says margined text was read more slowly but comprehended better; a critic notes only 20 participants — [ERAU record](https://portfolio.erau.edu/en/publications/reading-online-text-a-comparison-of-four-white-space-layouts/) and [search summary](https://www.thinkcompany.com/blog/where-for-art-thou-whitespace/)
- COGA design pattern "Separate each instruction, and use white space" is listed under the objective "Use clear and understandable content" — [W3C COGA Note](https://www.w3.org/TR/coga-usable/)

### Inferences
- Use a 4 px base unit with an 8 px-step scale (4, 8, 12, 16, 24, 32, 48) as convention; cite COGA for chunking and whitespace rather than claiming empirical proof.

### Gaps
- Primary sources for 4/8pt grid (Material, Apple) not fetched. No peer-reviewed evidence found linking whitespace to perceived calm.

## 3. Colour and contrast, dark mode

### Takeaway
WCAG 2.2 thresholds are verified. Evidence favours light mode (positive polarity) for normal-vision readers, especially small text; dark mode should be offered as a user option, not forced. APCA is not part of WCAG 2.2 and WCAG 3 has not chosen an algorithm.

### Cited Findings
- 1.4.3 Contrast (Minimum), AA: text at least 4.5:1; large-scale text 3:1 — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- 1.4.6 Contrast (Enhanced), AAA: text at least 7:1; large-scale text 4.5:1 — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- 1.4.11 Non-text Contrast, AA: at least 3:1 against adjacent colours for UI component identification/states and graphics needed to understand content — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- 1.4.1 Use of Color, A: colour is not the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- 1.4.10 Reflow, AA: vertical-scrolling content works at 320 CSS px width; horizontal-scrolling at 256 CSS px height — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- 1.4.13 Content on Hover or Focus, AA: dismissible, hoverable, persistent — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- 2.4.11 Focus Not Obscured (Minimum), AA: focused component not entirely hidden by author-created content (relevant to sticky bars) — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- NN/g dark mode summary: light mode usually performs better for normal or corrected vision; dark mode may help some low-vision users (e.g. cataracts); NN/g states it has done no own research; recommends not defaulting to dark but always offering it; prioritise dark mode for long-form reading apps. It does not mention halation (the fetch tool found no such text) — [NN/g](https://www.nngroup.com/articles/dark-mode/)
- Piepenbrock et al. 2013 (Ergonomics): younger (18-33) and older (60-85) normal-vision adults did better in positive polarity on acuity and proofreading; no significant fatigue difference. 2013 Human Factors: advantage grew as font size shrank; participants reported no perceived difference — via [NN/g](https://www.nngroup.com/articles/dark-mode/) (secondary; primary papers not opened)
- Dobres et al. 2017 (Applied Ergonomics): in simulated daytime no polarity effect; at night light mode better, and small text harder in dark mode (secondary summary) — [NN/g](https://www.nngroup.com/articles/dark-mode/)
- A 2024 arXiv study (While and Sarvghad) found the best polarity varied by age group and did not always match preference — [arXiv 2409.10841](https://arxiv.org/html/2409.10841v1) (snippet-level only)
- APCA: no contrast algorithm chosen for WCAG 3; unclear whether APCA returns; WCAG 2.2 AA remains the compliance target (Roselli April 2026; W3C WCAG 3 drafts exist, Sept 2026 draft). Silver/Bronze/Gold tiers not confirmed — [Roselli](https://adrianroselli.com/2026/04/wcag3-contrast-as-of-april-2026.html), [W3C WCAG 3](https://www.w3.org/WAI/WCAG3)

### Inferences
- Target 7:1 for body text where feasible (AAA) and 4.5:1 minimum; keep UI borders/icons at 3:1+. Use off-white background and near-black text rather than #fff/#000 (a convention; halation claims not verified here). Ship light default plus prefers-color-scheme dark with manual override. Always pair colour with icon/text (1.4.1).

### Gaps
- Apple and Material dark-theme guidance pages not fetched. Halation evidence not verified. Specific dark palette values not sourced.

## 4. Motion

### Takeaway
WCAG 2.3.3 (AAA) and 2.2.2 (A) verified; prefers-reduced-motion is the sufficient technique. Duration guidance (100-300 ms) not verified.

### Cited Findings
- 2.3.3 Animation from Interactions, AAA: motion animation triggered by interaction can be disabled unless essential — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- 2.2.2 Pause, Stop, Hide, A: moving/blinking/scrolling content that starts automatically, lasts over five seconds and is presented with other content needs a pause/stop/hide mechanism unless essential — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- 2.3.1 Three Flashes, A: nothing flashes more than three times in any one second, or below thresholds — [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- Understanding 2.3.3: vestibular disorders cause distraction, dizziness, headaches, nausea; triggers include parallax and elements moving during scroll; colour/opacity changes that do not alter size/shape/position are generally not counted; blur may count (erratum); techniques C39 (CSS prefers-reduced-motion) and SCR40 (JS) — [Understanding 2.3.3](https://www.w3.org/WAI/WCAG22/Understanding/animation-from-interactions.html)

### Inferences
- Under reduce motion, swap slides/zooms for instant changes or opacity fades; keep no autoplay.

### Gaps
- 100-300 ms duration guidance: no verified primary source retrieved; treat as convention.

## 5. Touch targets

### Takeaway
WCAG 2.5.8 AA = 24x24 CSS px (with spacing exception); 2.5.5 AAA = 44x44 CSS px; Apple 44x44 pt; Material 48dp (Material from secondary only).

### Cited Findings
- 2.5.8 Target Size (Minimum), AA: pointer targets at least 24x24 CSS px unless exceptions. Spacing exception: undersized target passes if a 24 px-diameter circle centred on its bounding box does not intersect another target (or its circle). Other exceptions: Equivalent, Inline, User agent control, Essential — [Understanding 2.5.8](https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html)
- 2.5.5 Target Size (Enhanced), AAA: at least 44 by 44 CSS px; exceptions Equivalent, Inline, User Agent Control, Essential — [Understanding 2.5.5](https://www.w3.org/WAI/WCAG22/Understanding/target-size-enhanced.html)
- Apple: controls at least 44x44 points — [Apple design tips](https://developer.apple.com/design/tips); Material 48x48 dp cited by secondary sources — [Deque/secondary summaries via search](https://docs.deque.com/devtools-mobile/2025.7.2/en/ios-touch-target-size)

### Inferences
- Design all tap targets to 44 px minimum (48 for primary actions), with at least 8 px gaps (the 8 px gap is convention, unsourced).

### Gaps
- Thumb-zone / one-handed evidence not researched. Material 8dp spacing not confirmed.

## 6. Cognitive accessibility

### Takeaway
COGA Note (W3C Working Group Note, 29 April 2021) gives eight objectives with patterns; WCAG 2.2 criteria 3.2.3, 3.3.7, 3.3.8 verified; plain-language sentence-length numbers come from archived federal material.

### Cited Findings
- COGA objectives: (1) understand what things are and how to use them; (2) find what they need; (3) clear and understandable content; (4) avoid mistakes and know how to correct; (5) focus; (6) processes do not rely on memory; (7) help and support; (8) adaptation and personalisation. Patterns include: consistent visual design, make each step clear, make most important actions easy to find, break media into chunks, use clear words and simple tense, avoid double negatives, summarise long documents, keep controls and content from moving unexpectedly, let users go back, avoid data loss and timeouts, limit interruptions, make short critical paths, avoid too much content, let users control when content moves or changes — [COGA Note](https://www.w3.org/TR/coga-usable/) (summary of first 100k chars of the page)
- 3.2.3 Consistent Navigation, AA: repeated navigational mechanisms occur in the same relative order each time unless user-initiated change — [Understanding 3.2.3](https://www.w3.org/WAI/WCAG22/Understanding/consistent-navigation.html). 3.2.4 Consistent Identification level: not confirmed in fetch ([UNVERIFIED]; I believe AA).
- 3.3.7 Redundant Entry, A: information previously entered or provided in the same process must be auto-populated or selectable, except where essential, for security, or no longer valid — [Understanding 3.3.7](https://www.w3.org/WAI/WCAG22/Understanding/redundant-entry.html)
- 3.3.8 Accessible Authentication (Minimum), AA: no cognitive function test required for any authentication step unless it offers an alternative, a mechanism to assist, object recognition, or personal content — [Understanding 3.3.8](https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html)
- 3.1.5 Reading Level, AAA: when text needs reading ability beyond lower secondary education level (more than nine years of school), supplemental content or a simpler version is provided — [Understanding 3.1.5](https://www.w3.org/WAI/WCAG22/Understanding/reading-level.html)
- Plain language: archived plainlanguage.gov tips advise average sentence length about 20 words, none over 40, one idea per sentence; Oregon guide 14-20 words. Current page not confirmed — [archived plainlanguage.gov](https://webarchive.library.unt.edu/web/20121006191959mp_/http:/www.plainlanguage.gov/howto/quickreference/quicktips.cfm), [plainlanguage.gov guidelines](https://plainlanguage.gov/guidelines/)

### Inferences
- For a study app: one primary action per screen, short critical paths, persistent undo/back, no timed UI, save progress automatically, passwordless or password-manager-friendly login (3.3.8), consistent nav order, microcopy aimed at about grade 8-9 with verb-first button labels (labels guidance is convention, not sourced).

### Gaps
- 3.2.4 level, rest of COGA beyond first 100k chars (e.g. detailed time-limit pattern), microcopy-specific sources, reading level targets for adult learners beyond WCAG 3.1.5: not retrieved.

## 7. Practical: fonts, CSS, iOS Safari

### Takeaway
Inter and JetBrains Mono are both SIL OFL 1.1 (free for commercial use, cannot be sold alone, Inter is a Reserved Font Name). iOS Safari zooms into inputs with rendered font-size under 16px.

### Cited Findings
- Inter and JetBrains Mono: SIL Open Font License 1.1; Inter's "Inter" name reserved, derivatives must use the same licence — [rsms/inter](https://github.com/rsms/inter), [Font Squirrel](https://www.fontsquirrel.com/license/inter); verify texts at the official repos before shipping (results included third-party mirrors)
- iOS Safari auto-zooms into focused inputs whose rendered font size is below 16px; rendered size matters (a root below 16px makes 1rem inputs zoom); disabling user scaling is an accessibility harm; workaround of scaling a 16px input with transform noted — [West Wind](https://weblog.west-wind.com/posts/2023/Apr/17/Preventing-iOS-Textbox-Auto-Zooming-and-ViewPort-Sizing), [CSS-Tricks](https://css-tricks.com/?p=339455), [HeroUI issue](https://github.com/heroui-inc/heroui/issues/5326)
- env(safe-area-inset-*): safe distance from viewport edges for non-rectangular displays; 0 on rectangular viewport; example `padding-bottom: calc(1em + env(safe-area-inset-bottom))` on a sticky footer — [MDN env()](https://developer.mozilla.org/en-US/docs/Web/CSS/env). `viewport-fit=cover` requirement was not confirmed on this page [UNVERIFIED].

### Inferences
- Use system-ui stack by default (no licence/performance cost) and optionally self-host Inter variable; keep inputs at 16px+; use `100dvh`/`min-height: 100dvh` with `100vh` fallback; `clamp()` for fluid type with a rem component so user zoom still works.

### Gaps
- web.dev viewport units page returned 404, so 100vh/dvh behaviour and support unverified; sticky-bar-with-keyboard quirks, container queries, clamp() and system-font-stack guidance not researched.
