# Mobile learning app lesson flow, navigation, home screens and IA for many modules

(Research depth: ~14 tool calls. Many per-app questions could not be answered from primary sources; see Gaps. Anything not cited is not claimed.)

## 1. Lesson structure, home screen, navigation and rewards in real apps

### Takeaway
Only Duolingo, Anki and (partly) Khan Academy and Codecademy Go were documented well enough to cite. Duolingo's home is one path with progress shown by position; Anki's home is a deck list with due/new counts. Most per-lesson details (one step per screen, hint placement) for Brilliant, Mimo, SoloLearn, Boot.dev and Programming Hub were not found in citable sources.

### Cited Findings
- Duolingo home (Nov 2022 redesign) is a single path followed step by step; each circle is one level; levels from different skills are interleaved so new and review material mix; lessons are grouped into units with a header describing the new concepts; practice and Stories are built into the path — [Duolingo blog](https://blog.duolingo.com/new-duolingo-home-screen-design)
- On that path: tapping a circle opens a popup with the topic; tips moved to a guidebook at the top right of each unit (no longer shown before a lesson); a floating arrow at bottom right returns to the current spot; completed levels can be tapped to revisit — [Duolingo blog](https://blog.duolingo.com/new-duolingo-home-screen-design)
- Duolingo removed the separate Stories tab and crowns; progress is now shown by position along the path. Quests moved to a bottom-menu Quests tab; Practice Hub is a bottom tab for Super subscribers only, others reach practice via a heart icon in the top bar — [Duolingo blog](https://blog.duolingo.com/new-duolingo-home-screen-design)
- Duolingo's stated rationale: a clear sequence answers learners' doubt about using the app "correctly"; spaced repetition; practice framed as forward progress — [Duolingo blog](https://blog.duolingo.com/new-duolingo-home-screen-design)
- Duolingo core tabs refresh: bottom nav caption shows six screens (lessons, quests, leaderboard, video calls, profile, social feed); principles stated include "simplicity was likewise in tension with clarity", tiered header sizes, a small set of type styles, whitespace instead of boxed containers; four directions prototyped (Punchy, Soft, Modular, Flat); no figures given, only "higher engagement across tabs while maintaining our core learning metrics" (company claim) — [Duolingo blog](https://blog.duolingo.com/core-tabs-redesign)
- Path criticism (press, anecdote-level): users complained they could no longer choose which lessons to do first — [PiunikaWeb](https://piunikaweb.com/blog/duolingo-app-update-with-path-ui-faces-backlash-from-users)
- Streaks: a qualitative study (forum data plus interviews with 15 users) of Duolingo gamification misuse groups causes into active and passive reasons, the passive including "dark nudges", compulsion and herding — [arXiv 2203.16175](https://arxiv.org/pdf/2203.16175.pdf)
- Streak anecdotes/columns: a PCWorld writer says he cared more about streak/XP than learning and found losing a 1,200+ day streak freeing; a user quoted in The Independent broke a 650-day streak deliberately because accidental loss was stressful — [PCWorld](https://www.pcworld.com/article/2924235/why-i-fell-out-of-love-with-duolingo.html); [Gulf Today reprint of The Independent](https://gulftoday.ae/Opinion/2023/11/06/The-language-app-you-just-cant-put-down). "Dark pattern" and loss-aversion framing comes from parent/wellness guides (opinion, weak evidence) — [Screenwise](https://screenwiseapp.com/guides/duolingo-and-the-streak-obsession)
- Anki (AnkiMobile): the deck list is the home screen; each deck shows a green due count and a blue new-card count; tapping a deck opens the study screen; a gear icon opens a tools menu (night mode, suspend); swipe-left on a deck reveals rename/export/delete; header buttons open stats, browser, preferences — [AnkiMobile deck list](https://docs.ankiweb.net/ankimobile/deck-list), [study screen](https://docs.ankiweb.net/ankimobile/study-screen)
- Anki anecdote: a forum user finds the newer deck list "not very compact" and wasteful of vertical space — [Anki forums](https://forums.ankiweb.net/t/compact-mode-in-the-new-decks-list-is-not-very-compact/74276)
- Khan Academy: store/download pages say progress syncs between app and web and you can pick up where you left off; the listing describes mastery with recommendations of what skill/video to do next; programming content is web-only; release notes mention a streak configuration screen letting users hide the streak card and set a weekly reminder — [Khan Academy downloads](https://www.khanacademy.org/downloads), [support](https://support.khanacademy.org/hc/en-us/articles/202487540-Does-Khan-Academy-have-an-official-mobile-app)
- Codecademy Go is positioned as a companion for review: syntax practice, daily flashcards, progress and streaks; reviews are mixed, one calling it a limited "companion app" (anecdote) — [App Store](https://apps.apple.com/us/app/codecademy-go/id1376029326)
- Grasshopper (Google Area 120): JavaScript taught via short puzzles on Android/iOS since 2018; web client 2019; shut down June 15, 2023 — [9to5Google](https://9to5google.com/guides/grasshopper), [TechCrunch](https://techcrunch.com/2018/04/18/grasshopper-a-learn-to-code-app-from-googles-area-120-incubator-goes-live/)
- Brilliant: one showcase describes a variables lesson using visual weight-scale puzzles; the same page says this hands-on approach is consistent through the app — [Screens Design](https://screensdesign.com/showcase/brilliant-learn-by-doing). Mimo reviewed as bite-sized, gamified, mobile-first but shallow, with tap-to-fill exercises (review-site claim) — [Mimo blog](https://mimo.org/blog/coding-apps-for-beginners), [Webdesigner Depot](https://webdesignerdepot.com/?p=9825)

### Inferences
- Duolingo's moves (tips tucked into a per-unit guidebook, a "return to current spot" button, Stories folded into the path, no separate tabs for each content type) are all reductions of top-level destinations; its stated trade-off is guidance versus user choice, which drew complaints.
- Anki shows the minimal "home = list with two numbers per item" pattern, with secondary actions hidden behind swipe and a gear menu.
- A streak is optional in Khan Academy (can be hidden) — a concrete precedent for a calmer, user-controlled streak.

### Gaps
- No citable source found for per-lesson screen structure (one step vs scroll), hint/glossary placement or bottom-nav tabs of Brilliant, Mimo, SoloLearn, Boot.dev, Programming Hub, Readwise/Notion. Boot.dev mobile not found at all. Khan Academy bottom-nav destinations not found. Mobbin/Page Flows teardowns were not reached (login-walled or not indexed). Needs hands-on screen recording.
- "Calm"/"cluttered" praise and criticism per app: only the items above found; no systematic review analysis done.

## 2. Information architecture for an app with many modules

### Takeaway
NN/g says neither very flat nor very deep is ideal: flat works when categories are distinct; depth is justified when there are too many categories for one level; mitigate with shortcuts, and validate with card sorting then tree testing. For 24 modules, grouping into a few labelled sets with a single "continue" entry is an inference consistent with these sources, not something they prescribe.

### Cited Findings
- "All other things being equal, deep hierarchies are more difficult to use"; very large flat menus can have overlapping categories and overwhelm users; deep structures tend to have generic labels; mitigations: shortcuts to lower levels, breadcrumbs, sitemaps; examples cited (32 areas flat vs 16 moderately deep) are illustrations, not studies — [NN/g Flat vs Deep Hierarchy](https://www.nngroup.com/articles/flat-vs-deep-hierarchy/)
- Card sorting helps decide structure the way users think; tree testing validates the proposed hierarchy; usability tests, analytics and search logs complement — [NN/g flat vs deep](https://www.nngroup.com/articles/flat-vs-deep-hierarchy/), [NN/g tree testing video](https://www.nngroup.com/videos/tree-testing/)
- Duolingo's path shows one way to present many skills: one linear sequence grouped into units with headers, plus "back to current position" — [Duolingo blog](https://blog.duolingo.com/new-duolingo-home-screen-design)

### Inferences
- With 24 modules, grouping into roughly 4-6 labelled stages (each collapsible) keeps each level moderate; this is my synthesis, not a cited number.
- "Today / Learn / Practice / Review", hub-and-spoke, now/next/later, command palette, progressive reveal: I found no citable sources in this session for these as named patterns.

### Gaps
- Rosenfeld/Morville book, NN/g "how many menu items", Smashing Magazine, and Miller's-law-style claims were not retrieved; no specific item-count thresholds are supported.
- Search/command palette on mobile, onboarding paths: not researched with sources.

## 3. Dashboards and "continue where you left off"

### Takeaway
I found no NN/g dashboard article. Generic (non-NN/g) dashboard sources and learning-app docs give weak but consistent support for fewer widgets and one resume action.

### Cited Findings
- Generic guidance: too much data looks cluttered and overwhelms users; one source suggests limiting a view to about 5-7 widgets (vendor blog, low authority) — [UX Pilot](https://uxpilot.ai/blogs/dashboard-design-principles)
- A systematic review of 144 dashboards lists guidelines such as "Don't overwhelm viewers" and "Avoid visual clutter" — [Dashboard Design Patterns](https://dashboarddesignpatterns.github.io/processguidelines.html)
- Resume: Khan Academy says you can pick up where you left off, synced across app and web — [Khan Academy downloads](https://www.khanacademy.org/downloads); Duolingo uses a floating return-to-current button — [Duolingo blog](https://blog.duolingo.com/new-duolingo-home-screen-design)

### Inferences
- A single resume action plus due counts (Anki) is the lightest pattern seen.

### Gaps
- Coursera/edX home screens and NN/g dashboard guidance not found.

## 4. Programming on phones: code display, typing, Parsons input

### Takeaway
Research supports tap-based Parsons problems as effective and mobile-suited but limited in scope; code display/keyboard handling in real apps was not documented in sources found.

### Cited Findings
- PyKinetic, an Android Python tutor, was designed so every activity can be completed by tapping rather than typing; adaptive problem ordering outperformed fixed order — [NSF PAR](https://par.nsf.gov/servlets/purl/10432947)
- A Berkeley report found Parsons problems as effective for learning as writing or fixing code, and more students found them enjoyable than free-form coding (survey of 87) — [Berkeley EECS-2020-88](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2020/EECS-2020-88.pdf)
- A study of 199 sixth-graders found Parsons problems improved learning efficiency without hurting performance — [ICER22 paper](https://web.eecs.umich.edu/~xwanghci/papers/ICER22.pdf) (attribution of findings from search summary; verify before quoting)
- Limits: drag-and-drop takes time and confuses when the solution diverges from the learner's mental model; one paper says Parsons problems suit touch devices but have limited applicability — [Aalto literature review](https://acris.aalto.fi/ws/portalfiles/portal/131069230/Parsons_Problems_and_Beyond_-_Systematic_Literature_Review_and_Empirical_Study_Designs_.pdf)
- A reviewer says mobile coding apps lean on simplified environments with heavy autocomplete (general critique, not a keyboard test) — search summary of [DEV Community](https://dev.to/srdan_borovi_584c6b1d773/best-apps-to-learn-coding-in-2026-beginner-friendly-picks-1f8i)

### Inferences
- Tap-to-arrange / fill-in-the-blank is the evidence-backed phone-friendly input; free typing should be optional.

### Gaps
- Horizontal scroll vs wrap, on-screen keyboard symbol bars, indentation handling in Mimo/SoloLearn/Programming Hub: no sources found.

## 5. What users call "cluttered" vs "calm"

### Takeaway
Little direct evidence retrieved; only anecdotes.

### Cited Findings
- Duolingo's own team says whitespace replaces boxed containers and simplicity must not sacrifice clarity — [Duolingo blog](https://blog.duolingo.com/core-tabs-redesign)
- Anki users call the new deck list oversized/wasteful (anecdote) — [Anki forums](https://forums.ankiweb.net/t/compact-mode-in-the-new-decks-list-is-not-very-compact/74276)
- Duolingo path backlash centred on lost choice, not clutter (anecdote) — [PiunikaWeb](https://piunikaweb.com/blog/duolingo-app-update-with-path-ui-faces-backlash-from-users)

### Inferences
- Complaints seen concern autonomy and wasted space more than visual clutter per se.

### Gaps
- No app-store review mining for "cluttered"/"calm" was done.
