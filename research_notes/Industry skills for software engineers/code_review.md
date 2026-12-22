# Code review: industry practice, evidence, teaching, and reviewing AI-generated code

Sourcing note: Google eng-practices pages were fetched and read directly (primary). Paper details marked "(abstract/secondary)" come from search-result summaries or abstract pages, not the full text; two PDFs (Bacchelli & Bird, Czerwonka et al.) could not be text-extracted, so figures from them are not quoted. Today is Dec 2026; several AI-security studies describe 2021-2025 models and may not reflect current tools.

## (a) Real practice and norms of modern code review (Google eng-practices)

### Takeaway
Google's published norm is: approve once a change clearly improves overall code health (not perfection), review within one business day, keep changes small, and treat design as the most important thing to check.

### Cited Findings
- Purpose of review is to keep the overall health of the codebase improving over time; reviewers should favor approving once the change definitely improves code health, even if not perfect. Minor polish is marked as "Nit:" and is optional. Reviewers may still reject changes that add unwanted features. Technical facts and data override personal preference; style points not in the style guide are preferences. — [Standard of code review](https://google.github.io/eng-practices/review/reviewer/standard.html)
- What to look for: design ("the most important thing"), functionality (incl. concurrency: deadlocks/races), complexity (at every level; avoid over-engineering, solve the problem you know needs solving now), tests (confirm tests actually fail when code is broken), naming, comments (explain why, not what), style, consistency, documentation. Read every line assigned; look at context beyond the diff; if you lack expertise (e.g., security, concurrency), ensure a qualified reviewer is involved; praise good things. — [What to look for](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- Speed: one business day is the maximum time to respond to a review request; respond at natural break points rather than interrupting focused work; response time per round matters most. — [Speed of reviews](https://google.github.io/eng-practices/review/reviewer/speed.html)
- Small CLs: one self-contained change, including related tests. No hard limit; about 100 lines usually reasonable, about 1,000 usually too large; file count matters. Reviewers may reject a change solely for size. Benefits listed: faster, more thorough review, fewer bugs, easier rollback. — [Small CLs](https://google.github.io/eng-practices/review/developer/small-cls.html)
- CL description: first line is a short imperative summary that stands alone; body explains the problem, why this approach, shortcomings, with background (bug numbers, benchmarks). "Fix bug", "Fix build", "Phase 1" are bad examples. Update the description if the CL changes during review. — [CL descriptions](https://google.github.io/eng-practices/review/developer/cl-descriptions.html)
- Pushback: first check whether the developer is right; if not, explain more and stay polite (upset usually stems from wording); do not accept "I'll clean it up later" since follow-ups rarely happen; unresolved conflicts go back to the standard, then escalate. — [Handling pushback](https://google.github.io/eng-practices/review/reviewer/pushback.html)

### Inferences
- A self-learner can adopt this as a ready-made rubric: design first, then correctness, complexity, tests, naming/comments, then style last.

### Gaps
- Did not read the author-side "how to handle reviewer comments" page or the "navigating a CL" (review order) page.

## (b) Reviewer checklist grounded in sources

### Takeaway
A defensible checklist combines Google's looking-for list with Conventional Comments labelling and (for AI code) GitHub's AI-specific checklist; OWASP guidance for security was not retrieved.

### Cited Findings
- Conventional Comments format: `label (decorations): subject` then optional discussion. Labels: praise, nitpick, suggestion, issue, todo, question, thought, chore, note (plus typo, polish, quibble). Decorations: non-blocking, blocking, if-minor; teams may add security, test, ux. — [conventionalcomments.org](https://conventionalcomments.org/)
- Google checklist items (design, functionality, complexity, tests, naming, comments, style, consistency, docs) — see section (a) sources.

### Inferences
- Suggested self-review order for practice: (1) read the description: do I understand intent? (2) design/fit, (3) behavior and edge cases, error paths, (4) tests: would they fail if code broke? (5) complexity/naming/comments, (6) security touchpoints (input handling, authz, secrets, dependencies), (7) label every comment blocking/non-blocking. This ordering is my synthesis from the Google and Conventional Comments sources, not a published standard.

### Gaps
- OWASP Code Review Guide and security-review checklists: not searched/fetched. Test-review guidance beyond Google's "tests fail when code is broken" not researched.

## (c) What review finds and does not find (empirical evidence)

### Takeaway
Reviews are expected to find bugs but in practice mostly yield maintainability improvements, knowledge sharing and norm consistency; defect-finding is real but a minority of comments. Evidence on review coverage vs. post-release defects is positive in some studies and null in others.

### Cited Findings
- Bacchelli & Bird, ICSE 2013 (Microsoft): defect-finding is still the top stated reason for reviewing, yet reviews deliver less defect detection than expected and instead give knowledge transfer, team awareness and alternative solutions; understanding the change is the central challenge. Observed 17 developers across 16 teams, plus interviews/surveys and manual classification of comments. (abstract/secondary) — [Microsoft Research page](https://microsoft.com/en-us/research/?p=164195)
- Sadowski et al., ICSE-SEIP 2018 (Google): 12 interviews, survey of 44 respondents, review logs for 9 million reviewed changes (abstract, verified). Secondary summaries say normative effects (consistency) and education (more than one person knows the code) matter more than bug-finding; Google reviews have fast first comments, small changes, often a single reviewer. (secondary) — [Google Research abstract](https://research.google/pubs/modern-code-review-a-case-study-at-google/); [secondary summary](https://alastairreid.github.io/RelatedWork/papers/sadowski:icse-seip:2018)
- Beller et al., MSR 2014 (open source, abstract/secondary): hand-categorized more than 1,400 changes made to reviewed code in two projects; maintainability fixes outnumbered functional fixes roughly 75:25; 7-35% of review comments were discarded. — [TU Delft record](https://research.tudelft.nl/en/publications/modern-code-reviews-in-open-source-projects-which-problems-do-the/)
- Czerwonka, Greiler, Tilford, ICSE 2015 (2-page paper, Microsoft): argues reviews often do not find functionality issues that should block a submission, and are often the longest step of code integration. A commentary reports only about 15% of review comments indicate a possible defect and argues the title overstates the point. The 15% figure is from the commentary, not verified in the paper. (secondary) — [Microsoft Research](https://www.microsoft.com/en-us/research/?p=168182); [commentary via search](https://entropicthoughts.com/code-reviews-do-find-bugs)
- McIntosh et al. (Qt, VTK, ITK): both low review coverage and low participation are linked to more post-release defects (MSR 2014 version: up to two and five additional post-release defects respectively); coverage significant in only some releases. A Sony Mobile replication found no relationship for coverage/participation. (abstract/secondary) — [SWAG Waterloo](https://www.swag.uwaterloo.ca/www/publications/the-impact-of-code-review-coverage-and-code-review-participation-on-software-quality-a-case-study-of-the-qt-vtk-and-itk-projects.html)
- Size/pace folklore (SmartBear/Cisco, 2005-06, one team's codebase, mostly vendor marketing material): review 200-400 LOC at a time, under roughly 400-500 LOC/hour (sources differ: under 300 for best detection, 500 acceptable), sessions under about 60 minutes; lightweight review reportedly took under 20% of formal-review time. — [SmartBear best practices](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/); [summary article](https://cmcrossroads.com/article/largest-case-study-code-reviews-ever)

### Inferences
- Do not teach review as "bug-hunting only." Teach it as: comprehension, maintainability, consistency, and knowledge transfer, with bug-finding as one goal; and use tests/CI/static analysis for what humans miss.
- SmartBear numbers should be presented as a heuristic that is consistent with Google's 100-line guidance (different units, same direction: smaller is better).

### Gaps
- Exact percentages from Bacchelli & Bird (e.g., comment-type breakdown) and Czerwonka et al.: PDFs could not be parsed; not reported. Beller et al. (ICSE 2013-era "Modern code reviews" also Bosu et al. usefulness of comments) not covered. Review fatigue and reviewer selection research not searched.

## (d) Feedback tone, bias, civility

### Takeaway
How comments are worded affects inclusion and speed; pushback and destructive criticism fall disproportionately on some groups, and bias direction in pull-request acceptance depends on project and platform.

### Cited Findings
- Google (Murphy-Hill, Jaspan, Egelman, Cheng, CACM 2022): pushback received varies by gender, race/ethnicity and age; estimated cost over 1,000 extra engineer hours per day at Google, falling on non-White and non-male engineers; about 4% of reviewer-response time. — [Google Research](https://research.google/pubs/the-pushback-effects-of-race-ethnicity-gender-and-age-in-code-review/)
- Gunawardena et al., CSCW 2022: survey of 93 practitioners with hypothetical scenarios; women judged destructive criticism less appropriate and were less motivated to work with the critic; more than half had received nonspecific negative feedback in the past year. (secondary) — [Google Research](https://research.google/pubs/pub51232/) (via search summary)
- Qiu et al., ICSE-SEIS 2022: toxicity and pushback are similar but distinct; some pushback (e.g., persistent nitpicking) is not toxic. (secondary) — [CMU paper](https://cmustrudel.github.io/papers/seis22pushback.pdf)
- Terrell et al. 2017 (GitHub pull requests): overall women's PRs accepted slightly more (78.7% vs 74.6%), but outsiders with identifiable gender: 58% (women) vs 61% (men). A 2022 preprint across 14 datasets found significant gender bias in 13 of 14, direction varying (7 favor men, 6 favor women). The 2022 item is an arXiv preprint. — [PeerJ CS](https://peerj.com/articles/cs-111.html); [NC State summary via search](https://news.ncsu.edu/2017/05/gender-bias-in-programming-2017/); [arXiv 2210.00139](https://arxiv.org/pdf/2210.00139)
- Google's guidance: tone matters more than insistence; upset typically comes from how comments are worded. — [Pushback page](https://google.github.io/eng-practices/review/reviewer/pushback.html)

### Inferences
- Practising explicit labels (nit/blocking, question vs. issue) and praise plausibly reduces perceived conflict; direct experimental evidence for labels was not found.

### Gaps
- Psychological safety research (e.g., Edmondson-style work applied to review) not searched. Toxicity detector accuracy numbers not retrieved.

## (e) Teaching code review, including solo

### Takeaway
Peer code review in higher education is well-studied, but I only retrieved the bibliographic record and snippet-level findings; solo self-learning methods below are inferences, not tested interventions.

### Cited Findings
- Indriasari, Luxton-Reilly, Denny, "A Review of Peer Code Review in Higher Education", ACM TOCE 20(3), 2020, DOI 10.1145/3403935: systematic review of why instructors use peer review, how it is implemented, and outcomes. Citing papers say peer review can catch low-level syntax errors and prompt design discussion. (secondary, snippet only) — [Crossref/Unpaywall record](https://unpaywall.org/10.1145%2F3403935)
- A related Auckland paper on code review techniques exists (ACE 2018) but contents were not read. — [PDF link](https://www.cs.auckland.ac.nz/~beryl/publications/ACE%202018%20Code%20Review%20Techniques.pdf)

### Inferences
- Solo plan (my synthesis, not from a tested study): (1) apply the Google checklist to small open-source PRs, writing labelled comments, then compare with the human reviewers' actual comments; (2) review your own code after a delay, from the diff view; (3) read exemplar diffs and merged PRs with discussion threads; (4) "find the bug" exercises using known bug-fix commits (review the pre-fix diff first); (5) review AI output deliberately as practice.

### Gaps
- Not retrieved: Petre et al., Kollanus & Isotalo, evidence that checklists/guided reading improve student review quality. The report-writer should not claim specific effect sizes.

## (f) Reviewing AI-generated code

### Takeaway
Evidence consistently shows AI assistants produce insecure code and hallucinated dependencies at non-trivial rates and can raise user overconfidence; GitHub's guidance gives a concrete AI-specific checklist. Anthropic/Google-specific guidance was not found.

### Cited Findings
- Pearce et al. 2021 ("Asleep at the Keyboard?", early Copilot): 89 scenarios, 1,689 programs (v3 abstract; v2 said 1,692), approximately 40% vulnerable (CodeQL plus manual checks); better in Python than C. Studied a 2021 technical preview. — [arXiv 2108.09293](https://arxiv.org/abs/2108.09293)
- Perry et al. (Stanford, CCS 2023): participants with an AI assistant (codex-davinci-002) wrote significantly less secure code and were more likely to believe it secure; worse in four of five tasks; those who trusted the AI less and refined prompts produced fewer vulnerabilities. 2022-era model. — [arXiv 2211.03622](https://arxiv.org/abs/2211.03622)
- Veracode 2025 GenAI Code Security Report (vendor study): 80 coding tasks; in 45% of test cases LLMs produced code with OWASP Top 10-aligned vulnerabilities; Java failure rate over 70% (72%); Python/C#/JS 38-45%; XSS and log injection not defended in 86% and 88% of relevant cases; security flat regardless of model size. Press often overstates this as "45% of all AI code." — [Veracode](https://www.veracode.com/genai-code-security-report); [secondary coverage](https://www.helpnetsecurity.com/2025/08/07/create-ai-code-security-risks/)
- Spracklen et al., USENIX Security 2025 (package hallucination / "slopsquatting" basis): 16 LLMs, 576,000 code samples, at least 5.2% hallucinated packages for commercial models and 21.7% for open-source models, 205,474 unique hallucinated names; mitigations reduced rates. The 19.7% figure seen on LinkedIn was not verified. — [arXiv 2406.10279](https://arxiv.org/abs/2406.10279); [USENIX](https://www.usenix.org/conference/usenixsecurity25/presentation/spracklen)
- GitHub's review-AI-code checklist: functional checks (build, tests, static analysis such as CodeQL, Dependabot); confirm it solves the actual problem and fits architecture; code quality; verify each new package exists, is maintained, license-compatible, watch for hallucinated names; AI pitfalls: invented APIs, ignored constraints, incorrect logic, deleted or skipped tests (ask if the test should be fixed instead), code that looks right but misses intent; CI automation; document team practices in CONTRIBUTING.md. — [GitHub Docs](https://docs.github.com/en/copilot/tutorials/review-ai-generated-code)
- Secondary/practitioner sources (not primary research): generated code "loves the happy path" and is weak on error paths; AI code can pass baseline tests yet fail under edge cases/invalid input. — [Pyor checklist](https://dev.to/pyor/reviewing-ai-generated-code-a-practical-checklist-4017); [CodeRabbit guide (vendor)](https://www.coderabbit.ai/guides/code-review-best-practices-for-ai-generated-code)

### Inferences
- Failure modes to drill (matching the user's list): plausible-but-wrong logic, missing edge/error cases, invented APIs/packages, over-engineering (Google's complexity criterion applies directly), tests that do not test (apply Google's "do tests fail when code is broken?" by mutating the code). With AI, the author may not understand their own diff, so the reviewer must demand the author explain it.
- The 2026 ODU re-evaluation noted in search (current models 11.8-18.6% vulnerable) is an undergraduate project; do not weigh it heavily.

### Gaps
- Not found: Google/Anthropic official guidance on reviewing AI code; efficacy and limits of AI review tools (no controlled studies retrieved; only vendor guides); Veracode October 2025 update contents not read; Pearce et al. follow-ups on newer models not verified.
