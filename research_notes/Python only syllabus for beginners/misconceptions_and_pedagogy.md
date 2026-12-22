# Documented difficulties and misconceptions of novice Python programmers, and supported teaching approaches

Method note: ~18 search/fetch calls. Several primary PDFs (Qian & Lehman via core.ac.uk, Kohn thesis PDF, St Andrews page) could not be read (403 or binary), so most findings rest on abstracts, repository records and secondary summaries; each is flagged. Nothing below is from full-text reading unless stated.

## Which misconceptions are documented for novices (with sources, population)?

### Takeaway
The literature (Qian & Lehman 2017; Sorva; Kohn 2017) documents misconceptions in syntactic, conceptual and strategic knowledge, stemming largely from unfamiliar syntax, prior math knowledge and inaccurate mental models of the "notional machine". I could verify only a few specific misconceptions from sources; the long list in the brief (aliasing, is vs ==, mutable defaults, off-by-one, etc.) is mostly NOT verified here and must be checked against full texts before being cited as evidence.

### Cited Findings
- Qian & Lehman 2017 (ACM TOCE) review: students show misconceptions and difficulties in syntactic, conceptual and strategic knowledge; sources include unfamiliar syntax, math knowledge, inaccurate mental models, weak strategies, programming environments, teacher knowledge; dissemination of instructional tools has been limited. Seen via abstract/secondary summary only; population = mixed literature (mostly K-12 and university intro courses) — [Qian & Lehman via dblp/records](https://dblp.uni-trier.de/rec/journals/jeric/QianL17.html); [summary list](https://www.springerprofessional.de/doi/10.1145/3077618)
- Kohn (2017, ETH Zurich thesis): investigates errors of novice high-school students and gives the first collection of student errors based on Python; example cited: assignment treated as symmetric so `2 = x` is seen as equivalent to `x = 2`. Abstract/excerpt only; population = high-school students using TigerJython — [Kohn thesis](https://www.research-collection.ethz.ch/server/api/core/bitstreams/ee1b9a6e-65ed-4f29-8278-0cad627377b8/content) (full text not readable by me)
- Johnson, McQuistin & O'Donnell (2020, Glasgow) argue teaching Python without an explicit notional machine leads to misconceptions (secondary summary via search; I did not open the paper) — [search summary source: Kohn/related list](https://www.research-collection.ethz.ch/server/api/core/bitstreams/77e4745e-ad85-4a67-87cd-d4fc1e8daeb9/content) (weak link; verify)
- Žanko, Mladenović & Boljat (2019, K-12): known variable misconceptions are mostly the same as in studies 30+ years old (secondary) — [Springer paper](https://link.springer.com/content/pdf/10.1007/s10639-018-9824-1.pdf?pdf=button)
- Dubbeldam (Leiden thesis) catalogues Python assignment misconceptions drawn from Sorva's list, e.g. belief that assignment copies in both directions (secondary, student thesis, low weight) — [thesis](https://theses.liacs.nl/pdf/2018-2019-DubbeldamS.pdf)
- Sorva (ACM TOCE 2013) "Notional machines and introductory programming education": literature treats notional machines as a major obstacle; argues instructors should make the notional machine an explicit learning objective (abstract only; mixed populations) — [Crossref record](https://api.crossref.org/works/10.1145%2F2483710.2483713)
- Fincher et al. (ITiCSE-WGR 2020) define a notional machine as a pedagogic device to assist understanding of some aspect of programs; includes systematic review and interviews with experienced teachers; no quantitative outcomes (abstract only) — [Glasgow record](https://eprints.gla.ac.uk/234715)
- McCauley et al. 2008 debugging review (Computer Science Education 18(2)): root causes of bugs stem from preconceptions, misconceptions and fragility of knowledge; reviewed 50+ papers; good debugging practices can be taught (secondary) — [Xavier record](https://www.exhibit.xavier.edu/computer_science_faculty/5); [dblp](https://dblp.dagstuhl.de/rec/journals/csedu/McCauleyFLMSTZ08.html)
- Python Tutor (Guo et al., LAS 2020 WIP): 16,791 learner-written explanations collected over ~3 years, aimed at improving error messages to explain common novice misconceptions; population = self-selected web users of Python Tutor, not a controlled sample — [Guo et al.](https://pg.ucsd.edu/publications/learnersourcing-at-scale-python-tutor_LAS-2020-WIP.txt)

### Inferences
- Variables/assignment is the best-supported area (Sorva, Kohn, Žanko): teach assignment as "evaluate right side, then bind the name", with traced state diagrams, early.
- Treat the other concepts in the brief (aliasing, shallow/deep copy, range endpoints, `==` vs `is`, scope, return vs print, mutable defaults, mutating while iterating) as plausible but unverified here; they are standard in teaching practice and the Sorva/Qian reviews likely cover several. Exercise types mapped by inference, not evidence: aliasing/copy -> predict-then-trace with a memory diagram (Python Tutor); off-by-one/slicing -> predict output tables; return vs print -> predict + trace call/return; scope -> trace with frames; mutable default -> predict-run-investigate.

### Gaps
- Could not read full text of Qian & Lehman, Kohn, Sorva 2013, du Boulay (1986), Sirkiä/Sorva, so per-misconception prevalence and populations are missing.
- No verified source found for: mutable default arguments, `is` vs `==`, string immutability, input() returning str, mutation during iteration, list-comprehension/decorator/generator difficulties, f-string difficulties, truthiness. Do not cite these as evidence-backed without further search.

## What teaching approaches does the education research support?

### Takeaway
Best-supported: tracing/reading before writing (correlational), subgoal-labelled worked examples (experimental, mostly Java/App Inventor), Parsons problems (efficiency gain, no consistent learning gain), PRIMM (teacher-reported benefit, school pupils), explicit incremental skill instruction (Xie et al.). Enhanced error messages show mixed evidence.

### Cited Findings
- Lopez, Whalley, Robbins & Lister (ICER 2008): tracing performance correlated with code-writing performance; proposed tracing -> reading -> writing hierarchy; university students; one commentary notes a weak relationship (R^2 = 0.15) in some analyses — [UTS record](https://opus.lib.uts.edu.au/citation/handle/10453/10806); critique via [search summary](https://par.nsf.gov/servlets/purl/10340072)
- Lister, Fidge & Teague (2009) replicated the hierarchy in a Python course (secondary; I did not open it) — [Xie et al. PDF listing](https://faculty.washington.edu/ajko/papers/Xie2019IntroCSTheoryOfInstruction.pdf) (weak link)
- Xie et al. (2019, CS Education 29): theory of four skills (tracing, writing syntax, comprehending templates, writing with templates); exploratory mixed-methods comparison found incremental skill teaching improved practice-exercise completion, lowered error rate and improved post-test understanding; small exploratory study — [Xie et al.](https://faculty.washington.edu/ajko/papers/Xie2019IntroCSTheoryOfInstruction.pdf); [abstract](https://ui.adsabs.harvard.edu/abs/2019CSEd...29..205X/abstract)
- Margulieux/Morrison/Decker: subgoal-labelled worked examples improved problem-solving by 8% in a controlled App Inventor study; later CS1 (Java) pilots and a 2020 IJSTEM study on withdrawal/failure rates (effect sizes not verified) — [NSF PAR 10171487](https://par.nsf.gov/servlets/purl/10171487); [IJSTEM 2020](https://link.springer.com/content/pdf/10.1186/s40594-020-00222-7.pdf)
- Parsons problems: Hou, Ericson & Wang (2023): "Parsons as Help" group had higher practice performance and efficiency with same post-test; Hou & Ericson (2022) found less time but no learning gain; lower cognitive load than write-code (university/intro learners; secondary summary) — [Hou et al.](https://arxiv.org/pdf/2311.18115); [systematic review](https://acris.aalto.fi/ws/portalfiles/portal/131069230/Parsons_Problems_and_Beyond_-_Systematic_Literature_Review_and_Empirical_Study_Designs_.pdf)
- PRIMM (Sentance et al.): Predict, Run, Investigate, Modify, Make; maps to Use-Modify-Create; one study reports 47% of teachers found it very helpful and 80% planned to use it; population = secondary school teachers/pupils; teacher perception, not learning outcome — [PRIMM paper](https://www.academia.edu/81075856/Primm)
- Enhanced compiler error messages: Becker (SIGCSE 2016; CS Education 2016, ~200 students, ~50,000 errors, Java CS1) reduced errors; Denny, Prather, Becker et al. (2020, n>700, randomised) found shorter debugging times; earlier experiments reported conflicting results; LLM-enhanced messages found ineffective in Santos & Becker 2024 — [Becker et al. 2016](https://core.ac.uk/works/78318990); [Denny et al. via search](https://scispace.com/papers/error-message-readability-and-novice-debugging-performance-742o5sde3a); [Becker core](https://core.ac.uk/download/288100865.pdf)
- Python Tutor-style visualisation and Sorva's notional-machine argument support explicit state models (see Q1 sources).

### Inferences
- Syllabus order: variables/assignment with traced state -> expressions/types -> conditionals -> loops -> functions/calls -> lists/aliasing, each unit with predict-trace exercises before write exercises.
- Mix Parsons (low load, good for early/phone) -> predict/trace -> modify -> write; use subgoal labels in worked examples. Expect efficiency gains rather than guaranteed learning gains.

### Gaps
- No evidence found for live coding, testing-first teaching, or Python's own improved error messages (3.10+) effects.
- Lister et al. "Not seeing the forest for the trees" and "Developmental stages" not retrieved.
- Effect sizes for subgoal labels in CS1 not verified.

## Adult self-learners, MOOC learners and dropout

### Takeaway
Evidence exists for MOOCs but mostly for university-affiliated or open-enrolment course populations; I found nothing specific to adult career-changer self-learners.

### Cited Findings
- Harvard CS MOOC (JCAL): precomputational thinking skills and persistence in assignment submission predicted persistence; prior programming experience also mattered — [Malan group paper](https://cs.harvard.edu/malan/publications/jcal.12427.pdf)
- Estonian programming MOOC studies (Education Sciences 2021): failing hands-on assignments was the strongest disengaging factor; dropout higher in the first half of the course (second claim secondhand via search summary) — [DOAJ record](https://doaj.org/article/edc85d6c2fb74cf5a88dfa438c0d18a6)
- Chen et al. 2020: dropout rose at chapter transitions, replicated on 20,134 students in a CS intro-programming MOOC (secondary summary) — [DOAJ/MDPI](https://mdpi.com/2227-7102/11/10/643)
- Purdue free voluntary noncredit Python course study relates learner attributes to outcomes (survey-based; details not read) — [ASEE](https://peer.asee.org/47690.pdf)

### Inferences
- Early failed exercises are a dropout risk: make the first weeks heavily scaffolded (Parsons, worked examples) and keep chapter transitions small.

### Gaps
- No Python-specific MOOC dropout numbers read; no study of adult self-taught learners found.

## Mobile/phone learning of programming

### Takeaway
Thin evidence: one research line (PyKinetic) in lab settings.

### Cited Findings
- PyKinetic mobile Python tutor: on-screen keyboard covers about half the display, so it uses tap/long-press interactions; Parsons problems suit novices, debugging activities helped more advanced learners; small lab study — [PMC6299053](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6299053/); [TELRP](https://telrp.springeropen.com/articles/10.1186/s41039-018-0092-x)
- A 2024 comparison judged Pydroid 3 and QPython 3 suitable for novices on low-resource Android devices (single paper) — [AJOL](https://ajol.info/index.php/cajost/article/view/268320/253200)

### Inferences
- On a phone, favour Parsons, predict-output and fill-in-the-blank over free typing.

### Gaps
- No outcome evidence for long-term phone-only learning; study populations were university students.

## Python-specific feature difficulties (f-strings, truthiness, comprehensions, generators, decorators, classes/self, indentation)

### Takeaway
No evidence-backed source found in this pass.

### Cited Findings
- Kohn (2017) is the main Python-specific error catalogue (high-school novices); I could not read its content, so no specific findings beyond the assignment example above — [Kohn](https://www.research-collection.ethz.ch/server/api/core/bitstreams/ee1b9a6e-65ed-4f29-8278-0cad627377b8/content)
- van der Heyden, Batur & Chounta (2025) map Python novice errors/misconceptions for intelligent tutors, drawing on Kohn and Sorva (secondary) — [SciTePress](https://scitepress.org/Papers/2025/132031/132031.pdf)

### Inferences
- The van der Heyden 2025 paper is the best next read for a Python-specific error list.

### Gaps
- Nothing verified on f-strings, truthiness, int/float surprises, comprehensions, generators, decorators, classes/self, indentation errors; recommend a follow-up search of Python-specific papers (Kohn, van der Heyden 2025, Python error-message studies).
