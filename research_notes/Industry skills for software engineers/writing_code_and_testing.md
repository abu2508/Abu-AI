# Industry expectations for writing and testing code, and how AI assistants changed them

Evidence method note: findings come from web search snippets and summaries (one search per topic, few full-text fetches). Figures marked "secondary" are not checked against the primary paper. Today is December 2026. Preprints are flagged.

## 1. Code quality practices (naming, function size, readability, typing, formatting, comments)

### Takeaway
Style guides (PEP 8/257/484, Google guides) agree on consistency, readable names, docstrings and optional-but-encouraged type hints, and all of these are enforced by tooling. The empirical evidence that specific readability rules reduce defects is weak, and well-known advice such as "very small functions" is openly contested (Ousterhout vs Martin).

### Cited Findings
- PEP 8 is the style guide for the Python standard library, and PEP 257 builds on it with docstring conventions. PEP 8 says project-specific guides take precedence, and that consistency within a project matters most. Secondary summary, not the PEP text itself. — [Search summary of PEP 8/257](https://peps.python.org/pep-8)
- PEP 8 allows teams to agree on up to 99-character lines, with comments and docstrings still wrapped at 72. Secondary. — [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- PEP 484 introduced type annotations. Whether they are mandatory is a project or team policy decision, not something the PEPs require. Docstrings need not repeat types already annotated. Secondary (third-party guide). — [PEP 8 / typing guidance summary](https://peps.python.org/pep-8)
- Google's code review standard says a reviewer should approve once a change "clearly improves the overall code health" of the system, even if it is not perfect. Changes that clearly make code health worse should not be merged except in emergencies. — [Google Engineering Practices: Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html)
- Google's reviewer checklist ("what to look for") is the primary source for what reviewers look for (design, functionality, complexity, tests, naming, comments, style, documentation). I did not fetch the page, so the list of items is from memory and should be verified. — [Google: Looking for](https://google.github.io/eng-practices/review/reviewer/looking-for.html)
- Ousterhout (A Philosophy of Software Design) argues Clean Code's method-length advice is so extreme that it produces tiny methods with shallow interfaces and entanglement. He agrees small units matter but says the benefit shrinks as methods get smaller. He called "Extract till you Drop" almost always a bad idea. Martin and Ousterhout have a public discussion record. — [aposd-vs-clean-code (GitHub)](https://github.com/johnousterhout/aposd-vs-clean-code); [mailing-list thread](https://groups.google.com/g/software-design-book/c/Kb5K3YcjIXw/m/qN8txMeOCAAJ)
- Commentary summarises the dispute as agreement on the goal (manage complexity) and disagreement on how far to decompose. — [Pragmatic Engineer summary](https://newsletter.pragmaticengineer.com/p/the-philosophy-of-software-design)
- Scalabrino et al. tested 121 metrics (code, documentation, developer-related) against measured and perceived understandability and found none correlated significantly. Readability metrics did not directly predict understandability. A reanalysis of the same data found small but significant correlations. Later work (Lavazza et al. 2023) concluded structural measures alone cannot model understandability. — [Scalabrino et al., TSE 2019](https://www.cs.wm.edu/~denys/pubs/TSE'19-Understandability.pdf); [Cognitive complexity validation (arXiv 2007.12520, preprint)](https://arxiv.org/pdf/2007.12520)
- Bacchelli and Bird (ICSE 2013, Microsoft) found that although defect-finding is the stated reason for code review, reviews mostly deliver knowledge transfer, team awareness and alternative solutions, and comprehension is the central activity. — [Bacchelli and Bird 2013](https://microsoft.com/en-us/research/?p=164195)

### Inferences
- A self-learning app can teach and auto-check the mechanical standards (formatter, linter, type checker, docstring presence). These are consensus, tool-enforced and low controversy. Judgement-based items (function size, comment density, abstraction level) should be taught as trade-offs with reasoning, not rules.
- "Make it readable for the next reader" is better supported as a review-time habit (explain intent, reduce what reviewers must hold in their heads) than as a numeric rule.

### Gaps
- I did not retrieve primary text for PEP 257, Google Python/TypeScript style guides, Pragmatic Programmer, or Clean Code, so specific rules are not quoted.
- Did not find studies tying specific naming/function-size rules to defect rates (defect prediction literature not searched). Logging and dependency-management practices were not researched.
- ESLint/Prettier/ruff/black adoption evidence not searched; treat their expected use as industry convention without a cited source.

## 2. Testing (unit/integration, TDD, pyramid, mocking, coverage, property-based)

### Takeaway
Writing automated tests is a baseline expectation, but evidence for TDD as a method is mixed and coverage numbers are weak quality signals. Teach tests as a design and safety tool, with the test pyramid as a rule of thumb.

### Cited Findings
- Nagappan et al. 2008 (Empirical Software Engineering): four industrial case-study teams (three Microsoft, one IBM), each paired with a similar non-TDD team. Microsoft Research reports 60-90% lower defect density for TDD teams, InfoQ reports 40-90%, and the two sources do not agree on the range. Teams reported 15-35% longer initial development time. Case studies, not randomized. — [Microsoft Research](https://www.microsoft.com/en-us/research/exploding-software-engineering-myths/); [InfoQ](https://www.infoq.com/news/2009/03/TDD-Improves-Quality); [DOI](https://doi.org/10.1007/s10664-008-9062-z)
- A family of 12 TDD experiments (Santos, Fucci, Karac, Turhan et al., Empirical Software Engineering) aggregated by meta-analysis found novices reached slightly higher quality with iterative test-last than with TDD, and the task largely determined quality. I could not confirm its productivity findings. I found no standalone Fucci meta-analysis. — [Family of experiments on TDD](https://www.doi.org/10.1007/s10664-020-09895-8)
- Fucci et al. also argue that what matters is the granularity and uniformity of steps (working in small increments with tests), not strictly test-first ordering. Title of the paper: "A Dissection of the Test-Driven Development Process: Does It Really Matter to Test-First or to Test-Last?" — [arXiv 1611.05994 (preprint at that link; the paper was later published)](https://arxiv.org/pdf/1611.05994)
- Fowler describes the test pyramid as a rule of thumb: many more low-level tests than broad-stack GUI tests. Cohn's original had unit/service/UI layers, and Fowler says the names are imperfect. His 2021 article says the pyramid versus honeycomb debate matters less than test scope and whether unit tests are sociable or solitary. — [Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html); [Test Pyramid bliki](https://www.martinfowler.com/bliki/TestPyramid.html); [On the Diverse and Fantastical Shapes of Testing](https://martinfowler.com/articles/2021-test-shapes.html)
- Google Testing Blog (2020): there is no ideal coverage number. Google offers 60% as acceptable, 75% commendable, 90% exemplary as guidelines, says coverage is a business decision, and suggests project-wide goals above 90% are probably not worth it. A 2014 Google post reported median coverage of 78%. — [Code Coverage Best Practices](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html); [Measuring Coverage at Google (2014)](https://testing.googleblog.com/2014/07/measuring-coverage-at-google.html)
- Inozemtseva and Holmes (ICSE 2014, distinguished paper): on large Java suites, coverage correlated only low to moderately with mutation-detected effectiveness once suite size was controlled for. Their conclusion is that coverage is useful for finding under-tested code but not as a quality target. Earlier work on smaller C programs (Namin and Andrews) differed. — [Inozemtseva and Holmes 2014](https://cs.ubc.ca/~rtholmes/papers/icse_2014_inozemtseva.pdf)
- Property-based testing in practice (ICSE 2024): 30 interviews at Jane Street. Users apply it mainly to components of complex systems for higher confidence. Main weaknesses are the difficulty of writing properties and generators and of judging test effectiveness. Qualitative, one company. — [Goldstein et al., ICSE 2024](https://cis.upenn.edu/~bcpierce/papers/icse24-pbt-in-practice)
- Code review as a testing-adjacent safety net: see Bacchelli and Bird in section 1.

### Inferences
- What juniors can reasonably be expected to do (inferred from the above, not from a hiring study): write unit tests with a framework (pytest/Jest), cover edge cases and error paths, make a failing test before a bug fix, keep tests fast and deterministic, and read a coverage report to find gaps rather than chase a number.
- Teach TDD as "small increments with tests" and let learners try it, but do not claim it is proven to reduce defects. Teach mocking as a tool to use sparingly (isolation of I/O), with the risk that over-mocked tests pass while the system fails. This last point is common practitioner advice and I have no empirical source for it.
- Property-based testing is an advanced, optional topic (Hypothesis in Python), not a junior requirement.

### Gaps
- I did not find primary evidence on mocking pitfalls, flaky tests, or what proportion of employers require tests from juniors.
- Did not fetch Fucci's meta-analysis full text, so effect sizes are missing. Did not retrieve other TDD meta-analyses (e.g. Rafique and Misic, Munir et al.).

## 3. Version control and workflow

### Takeaway
Short-lived branches, frequent integration and small reviewed changes are the dominant expectation. DORA survey data supports trunk-based development, but independent evidence is thinner.

### Cited Findings
- DORA's capability page links trunk-based development to better delivery performance. Analysis of 2016-2017 data found teams with three or fewer active branches, daily merges to trunk and no code freezes performed better on speed, stability and availability. The 2021 DORA report is quoted (via LaunchDarkly, secondary) as finding elite performers meeting reliability targets are 2.3 times more likely to use trunk-based development. — [DORA: Trunk-based development](https://dora.dev/capabilities/trunk-based-development/); [LaunchDarkly (secondary)](https://launchdarkly.com/blog/elite-performance-with-trunk-based-development/)
- A TU Delft student thesis mining 565 GitHub repositories compares feature branching and trunk-based CI outcomes. I could not read its conclusion, and it is not peer reviewed. — [TU Delft thesis](https://repository.tudelft.nl/file/File_638b4907-2572-4687-8b29-e8422ada4569)
- Conventional Commits 1.0.0: `fix` maps to a SemVer PATCH, `feat` to MINOR, and a `BREAKING CHANGE:` footer or `!` to MAJOR. Other types have no SemVer effect. It is a convention, not an industry-wide requirement. — [Conventional Commits spec source](https://raw.githubusercontent.com/conventional-commits/conventionalcommits.org/refs/heads/master/content/v1.0.0/index.md)
- Google reviewers are told to favour approving changes that improve code health; the same source covers speed of review and small changes. I only confirmed the standard itself. — [Google Engineering Practices](https://google.github.io/eng-practices/review/reviewer/standard.html)

### Inferences
- Checkable junior skills: make small, single-purpose commits with clear messages, branch and open a PR with a description, resolve a merge conflict, rebase or merge, and respond to review comments. These are inferred from common practice, not from a cited hiring study.
- Conventional Commits is a good, easily graded exercise but should be labelled "common convention, team dependent."

### Gaps
- No peer-reviewed evidence found on small commits or PR size versus defects (not searched). Git branching models (GitFlow vs GitHub flow) were not researched.

## 4. Documentation and communication (READMEs, design docs, PR descriptions, ADRs)

### Takeaway
I did not research this area enough to give cited findings.

### Cited Findings
- Bacchelli and Bird found code review is largely about comprehension, which implies that PR descriptions and context help reviewers. This is the study's finding on comprehension, not a direct test of PR descriptions. — [Bacchelli and Bird 2013](https://microsoft.com/en-us/research/?p=164195)

### Inferences
- A reasonable teachable set is a README (what, how to run, how to test), a PR description (what and why, how tested), and a short ADR (context, decision, consequences). These are common practice, and I have no source in this session.

### Gaps
- No searches were run on ADRs (Nygard), design-doc practice at Google, README studies, or documentation surveys. These remain open.

## 5. AI coding assistants: productivity, quality, trust, security, employer expectations

### Takeaway
Adoption is near-universal and trust is lower than use. Controlled studies disagree on speed (from about 26% more tasks completed at the company level, to 19% slower for experienced maintainers on their own repositories), and quality and security evidence points to a need for human verification. Entry-level hiring has weakened, though causality is disputed.

### Cited Findings
- METR (July 2025, also arXiv 2507.09089, preprint): 16 experienced open-source developers, 246 tasks (about 2 hours each) on repositories they know (about 23,000 stars average), randomized AI allowed or not (mostly Cursor Pro with Claude 3.5/3.7 Sonnet). Developers took about 19% longer with AI, expected a 24% speedup and still believed after the fact that AI had sped them up by 20%. METR cautions it is a snapshot of early-2025 tools in one setting and artifacts cannot be fully ruled out. — [METR blog](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/); [arXiv 2507.09089](https://arxiv.org/pdf/2507.09089)
- Cui, Demirer et al. (Management Science): three field experiments (Microsoft, Accenture, a Fortune 100 manufacturer) with 4,867 developers pooled gave a 26.08% increase (SE 10.3%) in completed tasks (secondary sources describe it as pull requests per week). Less experienced developers adopted more and gained more, while above-median-tenure developers showed no statistically significant gain. Tools were 2022-2023 GPT-3.5-based Copilot. — [SSRN](https://papers.ssrn.com/abstract=4945566); [INFORMS](https://pubsonline.informs.org/doi/fpi/10.1287/mnsc.2025.00535); [InfoQ summary](https://www.infoq.com/news/2024/09/copilot-developer-productivity)
- Google RCT (ICSE 2025 SEIP): 96 Google engineers, a complex task with or without AI features. Speedup about 21% (large confidence interval), 96 versus 114 minutes. It reflects internal tools in summer 2024. Reports conflict on whether seniors benefited more, and the GetDX summary says they did not disproportionately benefit. — [arXiv 2410.12944](https://arxiv.org/abs/2410.12944); [GetDX summary](https://newsletter.getdx.com/p/how-much-does-ai-impact-development-speed)
- Stack Overflow 2025 survey (49,000+ responses, 177 countries, released July 29, 2025): about 80% use AI tools, 46% do not trust output accuracy (up from 31%), and favourable views fell from 72% to 60%. 75% would still ask a person when they do not trust AI. Outlets disagree on the "trust" percentage (29%/33%/40%/43%), so quote only the distrust direction and the 46% figure with the caveat. — [Stack Overflow press release](https://stackoverflow.co/company/press/archive/stack-overflow-2025-developer-survey/); [Stack Overflow blog](https://stackoverflow.blog/2025/12/29/developers-remain-willing-but-reluctant-to-use-ai-the-2025-developer-survey-results-are-here/)
- DORA 2025 State of AI-assisted Software Development (nearly 5,000 respondents plus qualitative work): about 90% use AI at work, AI is an "amplifier" of existing strengths and dysfunctions, and it is tied to higher throughput but still raises instability concerns (secondary: Scrum.org, Splunk, TechTarget). Gains depend on loosely coupled architecture and fast feedback loops. It introduces seven capabilities and seven team profiles. Survey data, correlational. — [Google blog](https://blog.google/technology/developers/dora-report-2025/); [DORA report](https://dora.dev/dora-report-2025/); [InfoQ](https://infoq.com/news/2026/03/ai-dora-report/)
- Veracode 2025 GenAI Code Security Report (vendor, July 30, 2025): 80 tasks across 100+ LLMs, each with a secure and an insecure completion. Models picked the insecure one 45% of the time. Java was worst (above 70% failure), and cross-site scripting was missed 86% and log injection 88% of the time. Newer or larger models did not improve security. — [Veracode report](https://www.veracode.com/reports/genai-code-security); [Business Wire](https://www.businesswire.com/news/home/20250730694951/en)
- Pearce et al. (NYU, "Asleep at the Keyboard"): 89 scenarios, about 1,689 programs from Copilot, roughly 40% vulnerable under CodeQL plus manual review. The study is on 2021 Copilot, so it is dated. A student replication reported lower rates for current models (11.8-18.6%) but is not authoritative. — [arXiv 2108.09293](https://arxiv.org/abs/2108.09293); [NYU](https://cyber.nyu.edu/2021/10/15/ccs-researchers-find-github-copilot-generates-vulnerable-code-40-of-the-time/)
- GitClear 2025 report (vendor): 211 million changed lines from 2020-2024. Copy/paste exceeded moved (refactored) code in 2024 for the first time, duplicated-block commits rose roughly 10x over two years, and refactoring share fell from 24% (2021) to under 10%. Critics note vendor bias and that "moved lines" may undercount in-place refactoring. Secondary coverage (The New Stack). — [The New Stack](https://thenewstack.io/ai-coding-duplication-rose/); [GitClear](https://www.gitclear.com/industry_stats/ai_code_quality_signal_graphs)
- DORA 2024 (cited via secondary source): AI adoption linked to an estimated 3.4% code quality gain but a 7.2% drop in delivery stability per 25% usage increase. Not verified against the report. — [TechCrunch/GitClear coverage](https://techcrunch.com/2025/02/21/report-ai-coding-assistants-arent-a-panacea)
- Anthropic / Shen and Tamkin (arXiv 2601.20245, Jan 2026, preprint): RCT of 52 mostly junior engineers learning the Python library Trio. The AI group scored 50% on a follow-up quiz versus 67% for hand-coders (about 17 points, Cohen's d 0.738, p=0.01), and the time saving of about two minutes was not significant. The gap was largest on debugging questions. Those who asked follow-up questions to understand scored higher, and heavy delegators scored lowest. Small, short, one library. Note: this is the vendor of the assistant studying its own tool. — [Anthropic research](https://www.anthropic.com/research/AI-assistance-coding-skills); [arXiv](https://arxiv.org/html/2601.20245v1)
- Brynjolfsson, Chandar and Chen, "Canaries in the Coal Mine?" (Stanford Digital Economy Lab, ADP payroll data): a 16% relative employment decline for ages 22-25 in the most AI-exposed occupations. A secondary commentary puts young software developers' decline at nearly 20% from the late-2022 peak to July 2025. The August 2026 version says it finds no evidence of widespread economy-wide displacement and frames results as descriptive, not causal. A February 2026 follow-up tests interest rates as an alternative explanation. — [Stanford paper](https://digitaleconomy.stanford.edu/publications/canaries-in-the-coal-mine); [August 2026 version](https://digitaleconomy.stanford.edu/app/uploads/2026/08/Canaries_August2026.pdf); [Feb 2026 follow-up](https://digitaleconomy.stanford.edu/news/canaries-interest-rates-and-timinga-more-on-recent-drivers-of-employment-changes-for-young-workers)

### Inferences
- Taken together, results diverge by context: unfamiliar or greenfield tasks and less-experienced developers tend to show gains, while experienced developers in familiar, large, high-quality codebases show none or slowdowns. Each study measures something different (tasks or PRs completed, time on a task, self-reported productivity, survey perceptions), so they should not be averaged.
- The consistent message across DORA, Stack Overflow and Anthropic is that AI output must be verified, so tests, reading code and debugging become more valuable, not less. This is an inference. I found no direct employer survey stating what is expected of juniors.
- METR's finding that developers misjudged their own speed means self-assessment is unreliable. A learning app should have users check AI output via tests and explanations, not by feel.
- The Anthropic result suggests a design principle: use AI for explanation and follow-up questions, not full delegation, when the goal is learning.

### Gaps
- No primary employer-expectation source (job postings, hiring-manager surveys) was retrieved. The "verify and own AI code, prompt/spec skills" claim is therefore not supported by a cited source here.
- Primary DORA 2025 and Stack Overflow pages were not fetched in full, so numbers marked secondary need checking. The GitHub Copilot 55-56% speedup study (Peng et al. 2023) was only referenced second-hand in a Google paper summary and is not included as a finding.
- Newer 2026 studies (for example the NBER working paper no. 35275 on newer AI coding tools, listed in search results) were not read.

## 6. Deliberate practice for learning to write code well

### Takeaway
Reading and tracing code correlates with writing ability, and worked examples and Parsons problems are supported scaffolds for novices. The evidence on refactoring katas and code review as training was not found.

### Cited Findings
- The Leeds working group (Lister et al. 2004) treated code reading as a precursor to writing, and BRACElet (2006) concluded that explaining code in terms of its purpose is an important skill. Lopez et al. report that reading and tracing performance accounted for 46% of the variance in code-writing performance. Sheard et al. (2011) found positive correlation. Correlational, university novices, via a secondary summary. — [UTS PDF of BRACElet-related work](https://opus.lib.uts.edu.au/bitstream/10453/10806/1/2008001530.pdf); [NSF PAR 10189054](https://par.nsf.gov/servlets/purl/10189054); [NSF PAR 10171478](https://par.nsf.gov/servlets/purl/10171478)
- A 2022 review of worked examples in programming covers code-tracing and code-generation examples and Parsons puzzles. Another study found students often do not engage actively with worked examples, and suggests incomplete examples with self-explanation prompts and Parsons problems. — [ACM review DOI 10.1145/3560266](https://doi.org/10.1145%2F3560266); [NCSU dissertation](https://repository.lib.ncsu.edu/server/api/core/bitstreams/8f0d5932-a8a4-41e5-9eea-a9f26dac9efa/content)
- A 2022 ICER paper found students used Parsons problems before writing, when stuck, and after writing to debug. A 2025 arXiv preprint notes 2-D Parsons problems (with indentation) are harder than 1-D. — [ICER 2022 (NSF PAR 10432947)](https://par.nsf.gov/servlets/purl/10432947); [arXiv 2512.22407 (preprint)](https://arxiv.org/pdf/2512.22407)
- Anthropic's RCT found learners who asked conceptual follow-up questions retained more than those who delegated (see section 5). Preprint. — [arXiv 2601.20245](https://arxiv.org/html/2601.20245v1)

### Inferences
- Suggested app mechanics: predict-the-output and trace exercises before writing, Parsons or fill-in-the-blank scaffolds, explain-this-code prompts, and "review this AI-generated diff and find the bug" tasks. The last is a design suggestion drawn from the Anthropic and METR findings, not a tested intervention.

### Gaps
- No evidence retrieved on refactoring katas, spaced repetition for coding, or code-review training effects. Evidence base is mostly university novices, so transfer to job-ready juniors is unproven.

## 7. Checkable, teachable practices for a self-learning app (synthesis)

### Takeaway
Items below are ordered by how well they are supported and how easily they can be auto-graded. Support level: S = standard or authoritative document, E = empirical study, C = common practice with no source gathered here.

### Cited Findings
- Formatting and linting pass (ruff/black, ESLint/Prettier), consistent style — S (PEP 8 says consistency is key). [PEP 8](https://www.python.org/dev/peps/pep-0008/)
- Docstrings for public functions, type hints on function signatures, checked by mypy — S (PEP 257, PEP 484; mandatory use is a team policy). [PEP 8](https://peps.python.org/pep-8)
- Change leaves code healthier, small reviewable PR, respond to review — S (Google eng practices). [Google](https://google.github.io/eng-practices/review/reviewer/standard.html)
- Write tests for new code, test pyramid proportions as a rule of thumb — S (Fowler). [Fowler](https://martinfowler.com/articles/practical-test-pyramid.html)
- Use coverage to find untested code, not as the target — E (Inozemtseva and Holmes; Google). [Google](https://testing.googleblog.com/2020/08/code-coverage-best-practices.html)
- Read and trace code, explain what it does — E (BRACElet correlational evidence). [UTS](https://opus.lib.uts.edu.au/bitstream/10453/10806/1/2008001530.pdf)
- Verify AI output with tests and review, and check security-sensitive code (input validation, XSS, logging) — E and vendor data (Veracode, DORA, Stack Overflow). [Veracode](https://www.veracode.com/reports/genai-code-security)
- Conventional Commits and trunk-based/short-lived branches — S (spec) and survey correlation (DORA). [DORA](https://dora.dev/capabilities/trunk-based-development/)

### Inferences
- Items I would label "contested, teach trade-offs": function length, deep versus shallow modules, mocking style, test-first ordering, coverage thresholds.
- Items with no sources here (C): logging practice, dependency management and lock files, README/ADR conventions, error-handling idioms. Another pass is needed before putting claims in front of learners.

### Gaps
- See gaps in sections 1-6. The biggest are employer expectations for juniors, documentation practice, and the primary texts of the style guides.
