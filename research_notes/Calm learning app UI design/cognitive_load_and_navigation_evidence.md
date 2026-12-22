# Cognitive load, clutter, progressive disclosure, chunking, single-task focus, and mobile navigation: evidence grading for a mobile-first study app

Evidence grades used: STRONG = peer-reviewed meta-analysis or multi-study primary evidence; MODERATE = single large/primary study or well-replicated lab effect with limited populations; WEAK = qualitative practitioner observation; FOLKLORE = heuristic/rule-of-thumb without direct test in this context. "(secondary)" = number taken from a summary page/search snippet, not from the paper itself; verify before citing in a formal document. Research date: December 2026.

## 1. Cognitive Load Theory / Mayer principles / seductive details: what do meta-analyses find?

### Takeaway
Removing extraneous material (coherence), signalling the key content, and splitting material into learner-paced segments each have meta-analytic support, mostly small-to-medium effects from short lab studies, mainly with university students. These support "less clutter, clearer emphasis, smaller chunks", but do not prove a particular screen layout. I could not retrieve the original Mayer & Fiorella chapter or the full texts of the meta-analyses, so several effect sizes below are secondary.

### Cited Findings
- Seductive details (Rey 2012, Educational Research Review): meta-analysis reportedly found a significant effect, d = 0.30 for retention (34 effects) and d = 0.48 for transfer (21 effects); effect stronger with limited study time; moderated by prior knowledge, working memory, spatial ability and extraversion. (secondary, single web page; original not read) — [EurekAlert/WSU summaries via search](https://www.eurekalert.org/news-releases/1127304)
- Sundararajan & Adesope (2020), "Keep it Coherent: A Meta-Analysis of the Seductive Details Effect", Educational Psychology Review 32(3), 707-734: 58 studies, more than 7,500 students; learners with seductive details scored lower on learning outcomes; effect moderated by intervention nature, number of media and format; reportedly more harmful on paper than digital. I did not obtain g values. — [WSU news release](https://news.wsu.edu/press-release/2020/03/19/seductive-details-inhibit-learning); [WSU repository record](https://rex.libraries.wsu.edu/esploro/outputs/journalArticle/Keep-it-Coherent-A-Meta-Analysis-of/99900601155501842)
- A later (2026) multilevel meta-analysis of 50 studies reportedly found a significant but small negative effect on academic performance, attributed mainly to extraneous cognitive load. (secondary; paper not identified or read) — [search result summary referencing Springer Instructional Science 2023 listing](https://link.springer.com/article/10.1007/s11251-023-09632-w)
- Signalling: Schneider, Beege, Nebel & Rey (2018), "A meta-analysis of how signaling affects learning with media", Educational Research Review 23, 1-24: reportedly 103 studies, 12,201 participants; g+ = 0.53 retention, g+ = 0.33 transfer; benefit larger for low-prior-knowledge learners. (secondary, from an ACU summary page) — [ACU summary](https://inspire.acu.edu.au/articles/signalling); [WSU record](https://rex.libraries.wsu.edu/esploro/outputs/journalArticle/A-meta-analysis-of-signaling-principle-in/99900601052901842). Richter, Scheiter & Eitel (2016), a different meta-analysis: r = 0.17, 95% CI [.11, .22] favouring signalled material (secondary, quoted in a Cognitive Processing 2020 paper) — [Springer](https://link.springer.com/article/10.1007/s10339-020-01002-5)
- Segmenting: the meta-analysis is Rey, Beege, Nebel, Wirzberger, Schmitt & Schneider (2019), Educational Psychology Review 31, 389-419 (not "Schneider 2018" - Schneider is a co-author; the 2018 Schneider paper is the signalling one). Abstract reportedly: 56 investigations, 88 pairwise comparisons, significant small-to-medium effects for retention and transfer. Exact d values not verified. (secondary) — [Max Planck record](https://is.tuebingen.mpg.de/publications/rey2018segmenting)
- Video: Noetel et al. (2021), Review of Educational Research 91(2), 204-236: 105 randomized trials, 7,776 higher-education students; video replacing teaching g = 0.28, video supplementing teaching g = 0.80; authors flag possible experimental/publication bias. (secondary, from abstract via AERA) — [AERA](https://www.aera.net/Newsroom/Video-Improves-Learning-in-Higher-Education-A-Systematic-Review); [EurekAlert](https://www.eurekalert.org/news-releases/547382)
- Apple's own accessibility guidance states that "when you minimize complexity in your app or game, all people benefit" and, for Assistive Access (a mode for people with cognitive disabilities), recommends to "break up multistep workflows so people can focus on a single interaction per screen" and to remove noncritical workflows and UI elements. This is design guidance, not experimental evidence. — [Apple HIG Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility.md)

### Inferences
- Grade: coherence/seductive-details (STRONG-ish for lab settings, small-medium effects); signalling (STRONG-ish, moderate effects); segmenting (STRONG-ish, small-medium). All populations are mostly university students in short lab sessions with multimedia (animations, narrated slides), so transfer to a self-directed Python study app is an extrapolation.
- Practical reading: strip decorative/non-essential widgets from a lesson screen (coherence); highlight the one thing to do next (signalling); break a lesson into learner-paced pieces (segmenting). The effect on "number of components on a page" is inferred, not directly tested.
- Seductive-detail effects are reportedly stronger under limited study time and for low-prior-knowledge learners, which describes novices learning Python.

### Gaps
- Original Mayer & Fiorella chapter (Cambridge Handbook of Multimedia Learning) effect sizes (coherence, redundancy, spatial/temporal contiguity, pre-training, modality, personalisation) not retrieved; I do not cite numbers I could not source. Mayer & Fiorella report median effect sizes per principle; check the chapter directly.
- Redundancy and split-attention effect meta-analyses not retrieved.
- Full-text verification of Rey 2012, Rey 2019 and Sundararajan & Adesope 2020 effect sizes not done.
- Sweller's original CLT papers not fetched (no cited findings here).

## 2. NN/g on progressive disclosure, scanning, navigation, hidden content, the fold

### Takeaway
NN/g's measured numbers exist for hidden vs visible navigation and above-the-fold attention; progressive disclosure and accordions are supported by qualitative expert guidance only (no effect sizes). Key practical limit: do not go beyond 2 disclosure levels, and hidden content costs discoverability.

### Cited Findings
- Progressive disclosure: defers advanced/rarely used features to a secondary screen; "the very fact that something appears on the initial display tells users that it's important"; designs "beyond 2 disclosure levels typically have low usability"; staged disclosure is problematic when steps are interdependent; too many stages create navigation burden; the article gives no effect sizes (WEAK evidence; expert guidance). — [NN/g Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/)
- Hamburger/hidden navigation study (NN/g): 179 participants, 6 live sites, 2 tasks each, smartphones and desktops, remote testing via WhatUsersDo. Navigation use: desktop hidden 27%, combo 50%, visible 48%; mobile hidden 57%, combo 86% (visible-only NOT tested on mobile). Time to first nav use: desktop 31s hidden vs 23s combo vs 26s visible; mobile 26s hidden vs 24s combo (marginal, p < 0.1). Content discoverability: hidden dropped by more than 20% vs visible/combo on both devices. Task difficulty (1-7): hidden 2.6, combo 2.3, visible 2.1. Task time: desktop hidden at least 39% slower; mobile 15% slower than combo. Authors' limits: simple tasks, only six sites, not clicking may be a choice, desktop-mobile differences not statistically significant. Note: NN/g's summary "cut almost in half" matches the usage-rate data, not the 20% discoverability metric. (MODERATE; real users, but small site sample) — [NN/g Hamburger Menus and Hidden Navigation Hurt UX Metrics](https://www.nngroup.com/articles/hamburger-menus/)
- Fold/scrolling: 2010 study ~80% of viewing time above the fold; 2018 study ~57% above the fold; top two screenfuls (up to 2160 px) got 74%; first three screenfuls 81%. 2018 analysis: 130,000+ eye fixations, 120 participants, 1920x1080 screens, desktop sites (news, ecommerce, blogs, FAQ, encyclopedic). Authors note the analysis excludes page length. Conclusion: attention concentrates at the top; people scroll when they have a reason; use cues (cut-off content) to signal more below. Desktop data, not mobile. (MODERATE) — [NN/g Scrolling and Attention](https://www.nngroup.com/articles/scrolling-and-attention/)
- Mobile accordions: NN/g calls accordions on mobile "one of the most useful design elements" (per search snippet) while desktop use is "debatable"; recommends Back collapsing an expanded section, sticky headers for long content, not moving content to the top on expand, familiar controls (no Zappos user recognised "Collapse"), considering not expanding the first section by default. Qualitative; no sample sizes or numbers reported. (WEAK) — [NN/g Mobile Accordions](https://www.nngroup.com/articles/mobile-accordions/)
- Accordions hide content, compromising discoverability of collapsed items; browser find-in-page may not detect collapsed content (European Commission web guide). (secondary) — [NN/g Accordions on Desktop](https://www.nngroup.com/articles/accordions-on-desktop/); [EC web guide](https://commission.europa.eu/resources/europa-web-guide/design-content-and-development/content/page-layouts-and-components/components/accordion_en)

### Inferences
- NN/g data support: visible primary navigation beats hidden (desktop strongly; mobile on discoverability and difficulty). For a study app, a persistent bottom tab bar with a few labelled destinations fits both this and Apple/Google guidance; a hamburger-only structure is the riskiest choice.
- "Hide secondary stuff behind one level of disclosure, but keep the primary study action visible" is consistent with NN/g, with the caveat that collapsed content is less likely to be found and that more than 2 levels hurts.
- Fold data are desktop; do not use the 57%/74% numbers as mobile evidence.

### Gaps
- NN/g articles on mobile reading/scanning, information scent, dashboards, paradox of choice, bottom navigation and long-scroll vs pagination were not fetched; I found no NN/g source in my searches directly comparing scrolling with pagination on mobile.
- No numbers for NN/g's 2016-onward mobile navigation follow-ups beyond the hamburger article.

## 3. Hick's law and Miller's 7 plus or minus 2: limits

### Takeaway
Neither is a UI rule on item counts. Miller's number was about chunking and short-term memory; Cowan (2001) argued the real capacity is about 4 chunks under restricted conditions; Hick's law concerns choice time with equally likely options, not memory. Use them only as weak justification for "fewer, grouped, prioritised choices".

### Cited Findings
- Cowan (2001), Behavioral and Brain Sciences: review concluding a capacity limit of "substantially fewer than" Miller's 7 plus or minus 2, about four chunks on average, for focus of attention. — [Cowan 2001 (Cambridge)](https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/magical-number-4-in-shortterm-memory-a-reconsideration-of-mental-storage-capacity/44023F1147D4A1D44BDC0AD226838496); [PubMed](https://pubmed.ncbi.nlm.nih.gov/11515286/)
- UX critiques: Miller's paper did not establish a maximum number of menu options; the figure is usually stripped of context; what counts as a chunk and the task matter. (secondary, UX blogs) — [LogRocket](https://blog.logrocket.com/?p=198372); [Stephanie Walter](https://stephaniewalter.design/blog/your-menu-doesnt-need-millers-7±2-rule/)
- Hick's law: decision time grows with the logarithm of the number of equally likely options (secondary, a Nielsen-named Substack; I did not verify against Hick 1952 or Hyman 1953). — [Substack summary](https://jakobnielsenphd.substack.com/p/cognitive-load)

### Inferences
- FOLKLORE when used as "no more than 7 items per menu/screen". Defensible use: chunk related items under labelled groups, keep the number of competing primary actions small. Cowan's 4 is also about working memory with restricted rehearsal, not about visible items that can be re-read on screen.
- Hick's law implies time cost scales slowly (logarithmically) with options; it does not by itself condemn 8 well-grouped items, and does not apply to scannable ordered lists the same way.

### Gaps
- Primary Hick/Hyman sources not read; no empirical UI study of Hick's law on mobile retrieved. Paradox-of-choice (Iyengar & Lepper; Scheibehenne et al. 2010 meta-analysis) not retrieved - do not cite it as settled.

## 4. Platform guidelines: exact numbers

### Takeaway
Apple: tab bars for top-level sections, keep it visible, avoid overflow, single-word labels; 44x44 pt default control size (28x28 pt minimum). Google/Material: navigation bar holds 3-5 destinations at the same hierarchy level; drawer is less ideal. I could not retrieve a primary M3 page stating 48dp.

### Cited Findings
- Apple HIG Tab bars: "Make sure the tab bar is visible when people navigate to different sections of your app. If you hide the tab bar, people can forget which area of the app they're in." "Avoid overflow tabs" (a More tab "makes it harder for people to reach and notice content"). "Don't disable or hide tab bar buttons". "Include tab labels... Use single words whenever possible." The current page (change log to June 2026) does not state a tab count for iPhone; it says "it's generally easier to navigate among fewer tabs". Customisable tab bars: "aim for a default list of five or fewer". The widely quoted "3 to 5 tabs" appears in a search-engine summary of an earlier version, not in the current page text I read. — [Apple HIG Tab bars](https://developer.apple.com/design/human-interface-guidelines/tab-bars.md)
- Apple HIG Accessibility: controls on iOS/iPadOS default 44x44 pt, minimum 28x28 pt; "about 12 points of padding around elements that include a bezel", about 24 points for elements without a bezel; support text enlargement of at least 200 percent (Dynamic Type); default type size 17 pt, minimum 11 pt on iOS/iPadOS; WCAG AA contrast 4.5:1 for text up to 17 pt, 3:1 at 18 pt or bold. — [Apple HIG Accessibility](https://developer.apple.com/design/human-interface-guidelines/accessibility.md)
- Android/Material 3 layout guidance: "The navigation bar can hold three to five navigation destinations across the same hierarchy level." Navigation drawer "can hold more than five" but "isn't as ideal as the navigation bar" because users must reach the top bar on compact sizes. FAB: "Provide only one action at a time at this level." Use a navigation rail on large screens. — [Android Developers: Layouts and navigation patterns](https://developer.android.com/design/ui/mobile/guides/layout-and-content/layout-and-nav-patterns)
- Older Material (v1) rationale: more than five bottom-nav destinations makes tap targets too close. (legacy spec) — [Material 1 bottom navigation](https://m1.material.io/components/bottom-navigation.html)

### Inferences
- A mobile study app with 3-5 labelled bottom destinations (e.g. Learn, Practice, Review, Progress) satisfies both platforms. Primary tap targets of at least 44 pt on iOS are well-documented; 48 dp for Android is common knowledge but unverified here.

### Gaps
- M3 pages (m3.material.io) returned only titles (JS-rendered); the 48dp minimum touch target and M3 navigation bar dimensions are NOT verified from a primary source. The Android accessibility principles page I fetched did not state 48dp either.
- Apple HIG "Typography/Dynamic Type" details beyond the 17/11 pt table not fetched.

## 5. Thumb reach (Hoober) with caveats

### Takeaway
Hoober's 2013 observational data (49% one-handed, 36% cradled, 15% two-handed; about 1,333 observations) are widely misquoted; they apply to people touching the screen, and grip changes with context. The "thumb zone" map is a heuristic.

### Cited Findings
- Core figures: 49% one-handed, 36% cradled, 15% two-handed; sample "over 1,300"/1,333; most sources date it 2013. (secondary) — [A List Apart](https://alistapart.com/1-2-phone-grips-jpg/); [UIUX Jobs Board](https://uiuxjobsboard.com/terms/ui-design/thumb-zone)
- Caveats from Hoober's own UXmatters write-up: percentages apply to observed users who touched the screen/buttons; do not read them as the share typing at any moment; over 40% of observations involved no input. — [UXmatters (Hoober, 2013)](https://www.uxmatters.com/mt/archives/2013/02/how-do-users-really-hold-mobile-devices.php)
- People change grips frequently; the zone shifts for left-handed users and on larger phones. — [A List Apart](https://alistapart.com/1-8-phablet-choke-2x-jpg/)
- A Springer chapter (2018/2019) found the natural thumb zone depends on thumb length and screen size (small thumbs on 5.2-inch phones show a much smaller zone). — [Springer chapter](https://rd.springer.com/chapter/10.1007/978-3-319-96071-5_50)
- Smashing Magazine's "The Thumb Zone: Designing For Mobile Users" (2016) presents the practical zone map (not read in full). — [Smashing](https://smashingmagazine.com/2016/09/the-thumb-zone-designing-for-mobile-users)

### Inferences
- MODERATE for "grip varies, don't rely on one zone"; WEAK for exact zone maps. Putting primary navigation and the main "next" action at the bottom is consistent with both Hoober and platform guidance, and larger modern phones make top corners harder to reach.

### Gaps
- 2017 book (Hoober) not accessed; pre-2020 phone sizes limit relevance to current large phones.

## 6. One thing per screen (steps) vs single long page; microlearning

### Takeaway
No strong controlled evidence that "one thing per screen" beats long pages in general. Baymard's checkout work suggests number of fields matters more than step count; NN/g warns about too many stages and interdependent steps. For learning, segmenting evidence supports learner-paced chunks. Microlearning evidence for programming is mostly small, single-course studies.

### Cited Findings
- Baymard (2011): A/B tests where one-page checkout won typically compared an unoptimised multi-step flow with a newly optimised one-page flow; one-page will not necessarily beat a well-optimised multi-step; test participants had few problems moving between steps when guidelines were followed. — [Baymard one-page checkout](https://baymard.com/research-articles/one-page-checkout)
- Baymard (2024): step count matters less than number of fields; usability appears to suffer past about 8 steps; benchmark average checkout 5.1 steps and 11.3 form fields. (secondary summary of Baymard blog) — [Baymard checkout flow research](https://baymard.com/blog/checkout-flow-ux-research)
- Microlearning, mobile, programming: an MDPI Sustainability study (undergraduate IT students, introductory programming) reportedly found mobile microlearning vs conventional mobile learning with identical content lowered cognitive load and supported more efficient study patterns; an Indiana University dissertation (introductory database programming) reportedly found less cognitive load, more motivation and significantly higher topic quiz scores vs recorded lectures. Both partial snippets only; sample sizes and effect sizes not verified. (WEAK/MODERATE) — [MDPI study](https://www.mdpi.com/2071-1050/17/23/10860); [IU dissertation](https://scholarworks.iu.edu/dspace/items/e73d5e4b-d988-44d8-bbe4-a6045c88cab8)
- Systematic review of microlearning (PMC): ties design to cognitive load management; notes critics doubt it suits complex topics. — [PMC review](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC11774797/)
- A literature review on mobile micro-learning for knowledge retention and work performance. — [PMC6716752](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6716752/)

### Inferences
- A stepped lesson flow is plausible and safe if steps are few, independent, and show progress; but a single scrolling lesson with a clear current-step focus may do as well. Test with the user rather than assuming.
- Microlearning claims for programming are WEAK: self-reported load, small samples, publication-quality uncertain.

### Gaps
- No peer-reviewed controlled study found on mobile phones for learning Python (or syntax-heavy coding) specifically; no HCI/CHI paper retrieved on phone-based programming learning. Phone typing of code is a known friction but I have no sourced evidence in these notes.
- No direct evidence found comparing dashboards with many widgets vs a single focus view for learners; NN/g dashboard guidance not fetched.

## Suggested citation-ready design justifications (with grade)
1. Remove decorative/non-essential items from lesson screens - STRONG-ish (Rey 2012; Sundararajan & Adesope 2020), but lab/university populations.
2. Make the next action visually distinct (signalling) - STRONG-ish (Schneider et al. 2018, secondary numbers).
3. Chunk lessons into learner-paced steps - STRONG-ish (Rey et al. 2019).
4. Visible bottom tab bar, 3-5 labelled destinations, no hamburger-only - MODERATE (NN/g 2016 study + Apple/Google guidance).
5. Cap disclosure at 2 levels; keep key content out of accordions - WEAK/expert (NN/g).
6. 44 pt targets, 200% text scaling, 12 pt spacing - official guidance (Apple HIG).
7. Do not cite "7 plus or minus 2" or "Hick's law" as proof for specific counts - FOLKLORE if over-applied.
