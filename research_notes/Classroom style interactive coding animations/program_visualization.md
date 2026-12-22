# Program/algorithm visualization and interactive learning activities for novice programmers

Verification note: most claims below come from search-result summaries and abstracts. Full texts were read only for: Hou, Ericson & Wang ICER 2022 (PDF abstract), Reis et al. FIE 2019 (PDF text), and the 2025 arXiv MCV study (HTML). Everything else is "abstract/secondary-level". Items marked UNVERIFIED must not be quoted as fact.

## 1. Engagement taxonomy and the Hundhausen/Douglas/Stasko meta-study

### Takeaway
Across decades of AV experiments, what learners DO with a visualization (predict, answer, change inputs, build) matters more than how polished the animation is; passive watching has weak or inconsistent benefits.

### Cited Findings
- Naps et al. ITiCSE 2002 working group report ("Exploring the Role of Visualization and Engagement in CS Education", 12 authors): visualization technology, however well designed, is of little educational value unless it engages learners in an active learning activity; proposes an engagement taxonomy (no viewing, viewing, responding, changing, constructing, presenting) and a framework for experiments tied to Bloom's taxonomy — [Duke Scholars record](https://scholars.duke.edu/publication/796177); [CiNii record](https://cir.nii.ac.jp/crid/1360574096426136704?lang=en). (Six level names themselves come from the task brief/my knowledge; the search summary confirmed "six engagement levels" via later citing work.)
- The hypothesis that learning increases monotonically across the six levels has produced mixed empirical results in later work (reported by a citing study) — [Springer article s41039-015-0014-0](https://link.springer.com/article/10.1186/s41039-015-0014-0) (snippet-level only).
- A 2019 program-visualization study compared "Responding" vs "Viewing" and found prediction with the visualization gave higher engagement than passive watching — [PMC6302837](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6302837/) (snippet-level; sample size not retrieved).
- Hundhausen, Douglas & Stasko (2002), J. Visual Languages & Computing 13(3):259-290: systematic review of 24 controlled experiments; main conclusion is that how students use AV technology has a greater impact on effectiveness than what the AV shows; motivated by mixed results of earlier experiments — [dblp record](https://dblp1.uni-trier.de/rec/bibtex/journals/vlc/HundhausenDS02); [Academia.edu listing](https://www.academia.edu/15636659/A_Meta_Study_of_Algorithm_Visualization_Effectiveness) (abstract-level; page body returned 403 on fetch).
- An auto-generated third-party summary says Cognitive Constructivism had the highest predictive success among theories tested — same Academia.edu listing; treat as UNVERIFIED (flagged by the search tool itself as likely auto-generated).

### Inferences
- Design implication: every animation step should ask the learner to predict, answer, or change something, rather than only autoplay.
- Higher engagement levels are not guaranteed to be better (mixed results), so mix levels rather than assuming "construct everything".

### Gaps
- Exact per-level effect sizes and sample sizes of the 24 studies not retrieved.
- Full Naps report text not read.

## 2. Python Tutor: scale, design, evidence, limitations

### Takeaway
Python Tutor is widely used and well-liked as a step-through execution viewer, but rigorous evidence that it improves learning is thin and mixed; one recent large field study found no clear advantage over text-based worked examples.

### Cited Findings
- Guo, SIGCSE 2013 (pp. 579-584), "Online Python Tutor: Embeddable Web-Based Program Visualization for CS Education": browser-based, no plugin, steps forward and backward through execution showing variables/data structures; embeddable with one line of JavaScript; at publication over 30,000 users/month, used in CS1 at about a dozen universities, embedded in three interactive digital textbooks — [Google Research page](https://research.google/pubs/online-python-tutor-embeddable-web-based-program-visualization-for-cs-education/); [paper PDF](https://pg.ucsd.edu/publications/Online-Python-Tutor-web-based-program-visualization_SIGCSE-2013.pdf) (snippet-level).
- Current site claims over five million users in over 180 countries and support for Java, JS, Ruby, C, C++ — [pythontutor.com mirror result](https://glacier.andrew.cmu.edu/coding-vs-WE/pathrise-python-tutor-master/v3) (self-reported usage, not independent evidence of learning).
- 2019 FIE study (Reis, Soares, Mongiovi, Andrade; Microsoft Research PDF), 42 undergraduate intro students recruited: students using Python Tutor had lower post-test performance than those using test cases only or Clara feedback tool; no significant difference between test-case-only and Clara on the post-test (read in PDF text; per-condition numbers not extracted) — [PDF](https://microsoft.com/en-us/research/uploads/prod/2020/08/09028418.pdf).
- 2025 arXiv field study (arXiv 2509.26466): 12-week between-subjects deployment in an intro Python course, 829 consenting students (271 multi-coordinated views, 270 Python Tutor "single view", 270 text-only worked examples). Learning outcomes: no differences on Test 1; a few small effects (f<0.12) on later items; text-only sometimes did better (e.g. string methods, p=0.0139). Text-only reported higher immediate mental effort; overall cognitive load no significant difference; Python Tutor condition had lower engagement than the multi-view design (p=0.0134). The paper has an internal inconsistency on a code-tracing result (text p=0.0249 vs table p=0.804). Preprint, not peer reviewed as far as I could verify — [arXiv HTML](https://arxiv.org/html/2509.26466v1).
- Search-summary claims of a UIUC thesis finding that novices struggle to interpret visual components and that technical terms are unexplained — [ideals.illinois.edu item 131536](https://www.ideals.illinois.edu/items/131536) (snippet-level; not opened).

### Inferences
- Python Tutor's value is likely as a debugging/explanation aid, not proof of conceptual gains; do not claim "proven to improve learning".
- A multi-view design (code + simplified diagram + analogy) was rated more engaging than the plain memory diagram, suggesting scaffolding/simplifying the diagram for beginners.

### Gaps
- No large randomized study of Python Tutor with delayed post-tests found other than the 2025 preprint.
- Guo's own follow-up papers (e.g., usage logs, "Codeopticon", help-seeking) not retrieved.

## 3. Notional machines and visual program simulation (VPS/UUhistle)

### Takeaway
Sorva argues the notional machine should be an explicit learning goal and taught directly; visual program simulation (students manipulate the diagram themselves) is the engagement-heavy variant. I could not retrieve outcome data for UUhistle.

### Cited Findings
- Sorva (2013), ACM Trans. Computing Education 13(2), 8:1-8:31, "Notional machines and introductory programming education": treats notional machine misunderstandings as a central difficulty; recommends naming the notional machine as an explicit learning goal and teaching it directly; suggests OO teaching may need several notional machines at different abstraction levels — [dblp](https://dblp.org/rec/journals/jeric/Sorva13); [Crossref](https://api.crossref.org/works/10.1145%2F2483710.2483713) (summary-level).
- Sorva, Karavirta & Malmi (2013) TOCE, "A Review of Generic Program Visualization Systems for Introductory Programming Education" uses an engagement taxonomy to evaluate tools — [dblp](https://dblp.uni-trier.de/rec/journals/jeric/SorvaKM13.html) (the engagement-taxonomy claim comes from a search summary of a citing paper).

### Inferences
- A "classroom-style" animation should name and show a small, consistent notional machine (e.g., variable boxes, current line pointer) before introducing references/heap.

### Gaps
- UUhistle effectiveness data (Sorva's thesis/VPS studies) not found; du Boulay's original "mystery of programming" work not retrieved.

## 4. Parsons problems and faded Parsons

### Takeaway
Parsons problems are faster than writing code and widely liked; evidence for superior learning is mixed: a 2022 study found time savings but no pretest-to-posttest gain, while faded Parsons showed gains in a 237-student classroom study.

### Cited Findings
- Hou, Ericson & Wang, ICER 2022, "Using Adaptive Parsons Problems to Scaffold Write-Code Problems": think-aloud with 11 undergrads; between-subjects classroom study with 81 undergraduates: Parsons scaffolding students spent significantly less time on write-code problems, but there was no significant learning gain in either condition from pretest to posttest; some students found Parsons less useful if the solution did not match their own approach — read from PDF abstract: [par.nsf.gov 10510493 (via search)](https://par.nsf.gov/servlets/purl/10510493).
- Later Hou et al. study (N=89 undergraduates) reports Parsons scaffolding improved practice performance and efficiency while maintaining similar learning; students with higher prior knowledge used scaffolding more effectively — [par.nsf.gov 10432947 (search snippet)](https://par.nsf.gov/servlets/purl/10432947) (snippet-level; a PDF fetch was unreadable).
- Weinman, Fox & Hearst, CHI 2021, "Improving Instruction of Programming Patterns with Faded Parsons Problems": classroom study with 237 students; Faded Parsons helped students recognize and apply programming patterns; students preferred them; Weinman's 2022 dissertation reports they beat code-tracing and code-writing exercises on pattern acquisition while also improving code writing — [CHI 2021 PDF](https://acelab.berkeley.edu/wp-content/papercite-data/pdf/parsons-chi2021.pdf); [dissertation](https://escholarship.org/content/qt3xk123wk/qt3xk123wk.pdf) (summary-level).
- Berkeley CS10 study: 68% of students found Parsons more time-efficient than free-form Python — [EECS-2020-88](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2020/EECS-2020-88.pdf) (secondary summary; unverified details).
- Mobile drag-and-drop: I found NO CS-education-specific study. General UX sources: Nielsen Norman Group notes drag-and-drop is error-prone and that menu-based alternatives can be less error-prone on mobile — [NN/g](https://www.nngroup.com/articles/drag-drop/); fingers obscure the target; scrolling conflicts are a common issue — [Drupal issue (anecdotal)](https://drupal.org/project/drupal/issues/1635416).

### Inferences
- For a mobile-first playable app: offer tap-to-select-then-tap-to-place as an alternative to drag, and use faded (partially filled) blocks to scale difficulty.
- Parsons are a good time-efficient practice format; claiming "better learning than coding" is not supported.

### Gaps
- Original Parsons & Haden 2006 and Ericson 2017/Denny studies not retrieved.
- No Parsons mobile-usability study found.

## 5. Predict-then-run, PRIMM, tracing before writing

### Takeaway
Reading/tracing skill appears to be a prerequisite correlate of writing skill, and PRIMM structures lessons starting from reading and predicting; but the evidence is mostly correlational and PRIMM evidence is from ages 11-14.

### Cited Findings
- Sentance, Waite & Kallia (2019), Computer Science Education 29(2-3):136-176: PRIMM (Predict, Run, Investigate, Modify, Make) evaluated in 13 schools with 493 students aged 11-14 plus a control group, mixed methods, 8-12 weeks; sociocultural framing — [QMUL record](https://qmro.qmul.ac.uk/xmlui/handle/123456789/57800?show=full); [Glasgow eprints](https://eprints.gla.ac.uk/229012) (abstract-level; effect sizes not retrieved; school-age, not adult).
- Teachers in the companion SIGCSE 2019 paper valued predicting, differentiation, and structure — [dblp](https://dblp1.uni-trier.de/rec/conf/sigcse/SentanceWK19.html).
- Lopez, Whalley, Robbins & Lister (ICER 2008): tracing performance correlated with code-writing performance; hierarchy of skills proposed; replicated by Lister et al. 2009 in Python — [UTS repository](https://opus.lib.uts.edu.au/handle/10453/10806). A related BRACElet analysis found tracing iterative code explained only about 15% of variance on a writing question (R^2=0.15) — same search result (secondary). A 2022 structural-equation replication re-examined the hierarchy — [par.nsf.gov 10340072](https://par.nsf.gov/servlets/purl/10340072) (findings not retrieved).

### Inferences
- Correlation is not causation: tracing practice has not been shown here to cause better writing; it is sensible but not proven.
- A predict-before-run step is supported by engagement evidence (Section 1) and PRIMM's teacher reports.

### Gaps
- PRIMM learning-gain statistics, adult-learner studies, worked-example effect studies for programming not retrieved.

## 6. Block-based / play-with-it environments and transfer to Python

### Takeaway
Transfer from blocks to text is mixed and not automatic; explicit bridging helps in small reports.

### Cited Findings
- WestEd-type study (late elementary/middle school): students struggled to transfer most concepts, especially with syntactic differences; negative transfer example: inverted loop conditions from Scratch repeat to while — [Cognitive Science Society paper](https://journalpub.escholarship.org/cognitivesciencesociety/article/50244/galley/38206/download) (snippet-level).
- Dorling & White (2015): side-by-side Scratch and Python code strengthened understanding of the text language — single-course report (secondary).
- Kao et al. TOCE 2022 on analogical transfer — [PDF](https://terpconnect.umd.edu/~weintrop/papers/KaoEtAl_TOCE_2022.pdf) (not read).
- No meta-analysis specifically on Scratch-to-Python transfer was found.

### Inferences
- Show the same program in block form and Python side by side if using block-like play; do not assume transfer.

### Gaps
- Adult-learner transfer data; meta-analysis findings (CS Education 2019) not retrieved.

## 7. Pitfalls: passive viewing, illusion of competence, overload

### Takeaway
Evidence supports: passive viewing is weak, beginners can be overwhelmed by detailed memory diagrams, and simpler multi-representation scaffolds may help; "illusion of competence" specific to programming visualization was not directly sourced.

### Cited Findings
- Engagement before visualization: see Section 1 (Naps; Hundhausen).
- Beginners often feel overwhelmed by overly concrete memory diagrams; higher initial cognitive load correlated with lower later clarity (r=-0.2456), higher later effort (r=0.2938), lower enjoyment (r=-0.2107) — [arXiv 2509.26466](https://arxiv.org/html/2509.26466v1) (preprint; the "overwhelmed" claim is from the search summary, the correlations from the fetched text).
- Python Tutor users scored lower post-test than test-case-only users in the 42-student FIE study (Section 2) — one possible reading is reliance on the tool instead of reasoning, but the paper's explanation was not extracted.

### Inferences
- Because watching can feel like understanding, build in prediction checks and delayed re-testing (e.g., "predict the final value" before each reveal).

### Gaps
- No directly sourced study on "illusion of competence" for program visualization; this is an inference from general learning-science, not cited here.

## Suggested design implications (inferences only)
1. Classroom-style animation: narrate step by step, but pause for a prediction before each key reveal (Responding level).
2. Play-with-it: let learners edit values/loops and see the effect (Changing level).
3. Parsons/faded Parsons as quick practice, with tap-to-place for mobile.
4. Keep the memory diagram minimal (variables and a line pointer) for early lessons.
