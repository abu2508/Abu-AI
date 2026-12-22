# Novice misconceptions and best visual models for four beginner Python concepts

Evidence-strength legend used below:
- WELL-SUPPORTED = I opened the source (full text or abstract page) in this session and it reports the empirical result.
- LEAD-ONLY = I saw the source only via search snippets or abstract; details unverified.
- FOLKLORE / BACKGROUND = widely repeated teaching claim, or something I know from general background, with no source retrieved in this session. Do not present as research.

Caveat on tooling: several PDFs (Sorva thesis, Qian and Lehman full text, Ma et al., Python Tutor paper) were NOT read in full. Where I name them, only what the search results or abstracts said is reported.

---

## 1. Variables and assignment/expressions

### Takeaway
The best-documented misconceptions are: a variable holds several values / remembers history; assignment is read as a math equation or runs right-to-left-reversible; and (mildly) that assignment moves rather than copies. One controlled experiment (n=496) shows "variable = label on a value" beats "variable = box" on the multiple-values misconception, but box is slightly better on simple one-assignment questions. The "total = a*b updates itself" (spreadsheet/formula) misconception is widely taught about but I found no primary source for it in this session.

### Cited Findings
- Sorva's misconception catalogue has a VarAssign category with 14 misconceptions (secondary report: a Leiden thesis); examples include "a variable can hold multiple values", "assignment works in the opposite direction", "assignment swaps values", "assignment moves a value instead of copying". The full catalogue is in Appendix A of Sorva's doctoral thesis (a blog gives p. 359; 162 misconceptions in total). — [Sorva thesis (copy)](https://drlabratory.github.io/training-course/uploads/2012/08/sorva-thesis-1.pdf) (not read in full); category count via [Leiden thesis, Dubbeldam](https://theses.liacs.nl/pdf/2018-2019-DubbeldamS.pdf) (snippet only)
- Controlled experiment, 496 novices (322 children, adults too): one group taught "variable is a box that contains a value" ("x contains 5"), the other "variable is a label on a value" ("x is 5"). For simple single-assignment questions the box group performed better; for two consecutive assignments (x = 5; x = 7, testing "multiple values") the label group outperformed the box group. The effect was mainly for string variables (significant for several string questions, e.g. z = 2.128, p = 0.033; z = 2.506, p = 0.012; z = 2.12, p = 0.034); for integers many subjects thought consecutive assignments are added. — [Hermans et al., "Thinking out of the Box" (WiPSCE 2018)](https://www.felienne.com/wp-content/uploads/2018/08/box-label-vars.pdf) (I read the text)
- Same paper describes the "reversed direction" misconception (`temperature = 5` read as equivalent to `5 = temperature`) and hypothesises it comes from math, where both sides of = can be swapped. This is the authors' hypothesis, not a test result. — same source
- Same paper cites the notional machine (du Boulay) as the origin of many misconceptions, and cites studies in Pascal, BASIC, Prolog, Java as early misconception research. — same source
- Scratch study, 145 children aged 7 to 17, 11 known misconceptions: three most common were sequential execution, "a variable holds only one value" (as phrased by the TU Delft abstract record), and interactivity. Scratch-only students did worse than students who also used another language; older students did better on variables and control structures. NOTE: the abstract-record phrasing of the variables misconception is ambiguous (the underlying item may relate to the multiple-values idea); verify in the paper before quoting. — [Swidan, Hermans, Smit, ICER 2018 (TU Delft record)](https://repository.tudelft.nl/record/uuid:e94d570b-6217-49cb-96f4-1c81e9a50588)
- Teach Computing (NCCE) cites the classic reading of `score = score - 1` as "score is the same as score - 1" (equation reading). Practitioner article, not a study. — [Teach Computing](https://teachcomputing.org/blog/make-your-teaching-misconception-sensitive)
- Raspberry Pi Foundation quick read lists "a variable can store multiple values; it may store the history of values assigned" as a documented alternate conception and recommends peer instruction, concept maps, MCQ formative assessment; notes misconceptions can be persistent and learners may discard conflicting information. — [RPF Pedagogy Quick Read](https://static.raspberrypi.org/files/curriculum/quickreads/19-Pedagogy_Summary_Alternative_Conceptions_V3_2023.pdf)
- Guzdial (CACM blog) says the box metaphor is very frequently used and leads to a variety of misconceptions, e.g. `a=2; a=3` read as holding both. — via search snippet of [CACM blog](https://cacm.acm.org/?p=105913) (LEAD-ONLY)
- Sajaniemi/Kuittinen: explicitly teaching "roles of variables" (stereotypical uses: stepper, fixed value, most-recent holder, accumulator/gatherer, etc.) gave better mental models of programs; PlanAni role-based animation assisted adoption of role knowledge. Evidence is mostly from the authors' own classroom experiments; no independent replication seen. Role count is reported inconsistently (nine vs ten roles). — [Byckling & Sajaniemi PPIG 2005](https://ppig.org/papers/2005-ppig-17th-byckling/), [ICER 2006 talk slides](https://www.cs.kent.ac.uk/events/conf/2006/icer/icer-talks/2006-icer-byckling-sajaniemi.pdf) (LEAD-ONLY, abstracts/snippets)

### Inferences
- For adult beginners, avoid "contains" language; say "x is 5" / "x now refers to 5" and show the old value as dropped (greyed or faded), to directly attack the multiple-values idea. The integer result (learners summing consecutive assignments) suggests ALSO showing an explicit "x = x + 1 means: compute right side, then re-point x" step.
- The box metaphor's advantage on simple questions suggests box is not "wrong" for first contact; the harm shows when reassignment appears. A sequence "label first, never box" is the safer design given the experiment, but a single study with a particular lesson design does not prove it generalises.
- Equation-reading (`x = x + 1`) is best repaired with a "value changes over time" table plus a two-phase animation (evaluate right side into a temporary, then re-bind left name). This is design inference; no study retrieved comparing these.

### Concrete predict-then-reveal items (Python)
1. `x = 5` / `x = 7` / `print(x)`: predict 7, or "5 and 7", or 12. Reveal: only 7; the 5 vanishes from the diagram.
2. `a = 3` / `b = a` / `a = 10` / `print(b)`: does b follow a? (3, not 10.) Exposes "assignment links the two" and "total = a*b stays live".
3. `a = 4; b = 5; total = a * b; a = 10; print(total)`: predict 20 vs 50. Exposes "formula that updates itself" (spreadsheet model). Reveal: 20, total is a snapshot.
4. `n = 5; n = n + 1; print(n)` vs the reading "n equals n+1" (impossible): shows the equation reading fails.
5. `x = 5; 5 = x` (SyntaxError) to challenge the reverse-direction reading.

### Backfire risks
- Box metaphor: see experiment above (box group worse on consecutive assignments). WELL-SUPPORTED for this one measure.
- Equating `=` with math equality: hypothesised by Hermans et al. and Teach Computing; no direct controlled test found.

### Interactive manipulation ideas (design, not evidence)
- Name tags drag from value to value; old value fades. Re-assign buttons ("x = 7"), a slider for the value.
- Two-phase `x = x + 1` stepper: highlight right side, compute, then move the tag.
- "Formula vs snapshot" toggle: change `a`, watch `total` stay put; then a "rerun the line" button to update it.
- A history table (value over time) filled in as the learner steps.

### Gaps
- No primary source retrieved for "total = a*b is a live formula" misconception in programming (commonly said to come from spreadsheets/algebra); treat as folklore until verified in Sorva's catalogue.
- Du Boulay 1986 (Some difficulties of learning to program) and Sorva 2012/2013 full texts not read; claims about them rest on secondary citations.
- No data on adults specifically beyond the Hermans sample (which includes adults but results are not broken out in what I read).

---

## 2. Loops (for / range / accumulator)

### Takeaway
Direct research I could retrieve on loops is thin. The solid points are: novices hold odd beliefs about when a loop condition is checked (halts as soon as the condition becomes false mid-body) and about range/boundary specification; accumulator/"gatherer" patterns map to Sajaniemi's roles. Off-by-one with `range` is extremely common in practice, but I found only a practitioner/forum level source, plus a CS Education paper abstract.

### Cited Findings
- Hermans et al. state as an example misconception that some novices believe a loop halts as soon as the loop condition becomes false, rather than after finishing the body. — [Hermans et al. 2018](https://www.felienne.com/wp-content/uploads/2018/08/box-label-vars.pdf)
- A 2004 Computer Science Education paper studied CS2 students on four enumeration tasks requiring different loop boundary specifications and argues errors reflect a gap in how novices conceive of ranges in loop design. Abstract only. — found via search; see [search result list](https://par.nsf.gov/servlets/purl/10329375) (LEAD-ONLY; exact citation not confirmed, verify before citing)
- A classification of novice logic errors lists "loop counter" errors as a large category (27 reported) vs "array/string indexing" (5); examples include a loop stopping one short of the last element. Only snippet seen. — [ASEE paper](https://peer.asee.org/36814.pdf) (LEAD-ONLY)
- Common off-by-one forms in Python: `range(len(items)+1)` (IndexError) and `range(len(x) - 1)` (skips last element); `range(10, 20)` surprising beginners by not reaching 20. — practitioner/forum sources: [python-list thread](https://www.python.org/pipermail/python-list/2016-April/857513.html), [dev.to](https://dev.to/alex_hunter_44f4c9ed6671e/off-by-one-errors-on-leetcode-why-they-happen-and-how-to-stop-them-pai) (FOLKLORE-grade, not research)
- Swidan et al.: sequential execution was among the most common misconceptions in Scratch learners; older children did better on loops/conditionals. — [TU Delft record](https://repository.tudelft.nl/record/uuid:e94d570b-6217-49cb-96f4-1c81e9a50588)
- NCCE practitioner advice: introduce loops with the question "How often do you want that code to run?" and have learners trace, read code aloud, use unplugged/role play for hidden mechanisms. — [Teach Computing](https://teachcomputing.org/blog/make-your-teaching-misconception-sensitive)
- Sajaniemi roles relevant to loops: stepper (loop counter) and gatherer/accumulator; role-based animation (PlanAni) evaluated against traditional teaching, with positive reports from the authors. — [Byckling & Sajaniemi 2005](https://ppig.org/papers/2005-ppig-17th-byckling/) (LEAD-ONLY)

### Inferences
- Likely documented misconceptions to design against (from the sources above plus general background; verify in Sorva's catalogue): (a) range stop is inclusive; (b) loop variable does not exist/keep its value after the loop (in Python it persists with the last value); (c) forgetting accumulator initialisation, or initialising inside the loop (resets each pass); (d) loop body "runs all at once" rather than sequentially; (e) condition checked continuously (documented in Teach Computing for `if`, analogously `while`).
- Best representation: a tracing table (one row per iteration: i, total) with a "bar chart / bars growing" view; and a number line with ticks for `range(start, stop)` that shows the stop tick as an open (excluded) end. These are my design recommendations; I did not find controlled comparisons.
- Python-specific: `range` stop exclusivity is a notation issue (half-open interval), not purely a mental-model one, so a ruler visual with "up to but not including" is a good fit.

### Concrete predict-then-reveal items (Python)
1. `for i in range(3): print(i)`: predict 1,2,3 / 0,1,2,3 / 0,1,2. Then `range(2, 5)`; count how many outputs vs stop-start.
2. `total = 0` outside vs inside loop: `for i in range(1, 4): total = 0; total = total + i` → print(total) = 3, not 6. Contrast with initialising outside.
3. `for i in range(3): pass` then `print(i)` → 2 (loop variable persists in Python). Predict: error / 3 / 2.
4. `i = 10; for i in range(3): pass; print(i)`: shows the loop reassigns an existing name.

### Backfire risks
- None found in research specifically for loops. Folklore concern: the "for loop is a counting machine" metaphor may hide that `i` is just an ordinary variable being reassigned each pass (inference).

### Interactive manipulation ideas
- Sliders for start, stop, step on a number line that shows which ticks are visited; code line `range(a, b, c)` rewrites live.
- "Step" button animates one iteration at a time with the table row filling in and an accumulator bar growing.
- Toggle "initialise total inside/outside loop" and replay.
- Predict-before-run prompt before each animation.

### Gaps
- No primary study found measuring range/off-by-one misconception rates in Python specifically.
- The 2004 CSE range-conception paper not opened; citation unconfirmed.
- Loop-variable-persistence misconception not found in a retrieved source.

---

## 3. Lists and indexing (zero-based, append, slicing)

### Takeaway
I found no retrieved primary study on zero-based indexing or slicing misconceptions. What exists in my retrieved sources is indirect: an off-by-one example attributed to Lewis's list ("student believes arrays are indexed from 1"), and practitioner reports. Zero-based indexing and slice endpoints should be treated as plausible-but-weakly-sourced design targets.

### Cited Findings
- A curated misconception inventory (Chiodini et al., 2021) notes that an off-by-one error, "described in Lewis' list", could indicate a belief that arrays are indexed from 1, and notes Sorva's list includes entries on arrays/objects; 70% of Sorva's entries meet the authors' stricter definition of misconception. — [Chiodini et al. 2021](https://luce.si.usi.ch/assets/publications/chiodiniCuratedInventoryProgramming2021.pdf) (I read the text lines; fuller details not extracted)
- The same inventory includes language-specific misconception items for Python, e.g. NoAtomicExpression ("in Python, expressions must consist of more than one piece") and an example for JavaScript AssignmentCopiesObject. — same source
- Loop/index bound errors (`len(x)+1`, `len(x)-1`) reported in practitioner sources. — [dev.to](https://dev.to/alex_hunter_44f4c9ed6671e/off-by-one-errors-on-leetcode-why-they-happen-and-how-to-stop-them-pai) (FOLKLORE-grade)

### Inferences
- Likely misconceptions to design around (background knowledge, not verified in a retrieved source): the first item is index 1; `lst[len(lst)]` is valid; `append` returns the new list (so `lst = lst.append(1)` gives None); slice end index is inclusive; slicing changes the original list; negative indices are errors.
- Best representation: an indexed row of cells with numbers shown BELOW the boundaries/at the cell start; for slicing, the "indices point between elements" ruler (a fence-post / ruler model) makes `lst[1:3]` exclude the end naturally and explains `len(lst)` as the end tick. This is a widely used teaching device (folklore-grade here; no study retrieved).
- Python Tutor-style diagrams show lists as indexed boxes with indices, which supports this representation. The Python Tutor paper (Guo, SIGCSE 2013) is an adoption/tool paper (usage by over 200,000 people over three years; used in CS1 at a dozen universities) rather than a controlled learning study. — [Guo 2013 PDF](https://pg.ucsd.edu/publications/Online-Python-Tutor-web-based-program-visualization_SIGCSE-2013.pdf) (via search summary; I did not open the PDF)

### Concrete predict-then-reveal items (Python)
1. `a = ["x", "y", "z"]; print(a[0], a[len(a)-1])`; then `a[3]` to see IndexError.
2. `a[1:3]` on `[10,20,30,40]`: predict `[20,30]` vs `[20,30,40]`; reveal exclusive end. Add `a[:2] + a[2:] == a`.
3. `b = a.append(4); print(b)` → None; shows append mutates and returns nothing.
4. `a[-1]` on a 4-item list.

### Backfire risks
- Counting-from-1 everyday metaphors (house numbers, "first, second") conflict with 0-based; teach "index = how many items come before" (inference).

### Interactive manipulation ideas
- Draggable start/stop handles on a ruler under a list; live slice result and code `a[i:j]`.
- Click a cell to see `a[k]`; button "append" grows the row; button "a[5]" triggers a visible IndexError.

### Gaps
- No primary studies retrieved for zero-based indexing or slicing misconceptions, or for ruler vs box-row representations.
- Sorva's catalogue entries for arrays/lists not read directly.

---

## 4. Aliasing and shallow copies (b = a, copy, nested lists)

### Takeaway
There is real evidence that aliasing is poorly understood even by experienced students, and that cognitive-conflict plus visualisation helps repair reference-assignment models better than visualisation alone. Direct data on Python `b = a` is thin in what I retrieved; most Python-specific claims are folklore-grade.

### Cited Findings
- Ma et al. (2011, Computer Science Education 21(1)): novices hold "non-viable" mental models of value and reference assignment; students with viable models performed significantly better on programming tasks. Preliminary study of 90 first-year students, multiple-choice mapped to models. Teaching model combining cognitive conflict with visualisation: 14 of 18 students with non-viable assignment models moved to viable ones. A 2008 conference version found visualisation alone or conflict+visualisation helps value assignment; conflict+visualisation appeared better for the harder object-reference assignment. Authors are Ma, Ferguson, Roper, Wood (not "Wilson"). — [Strathprints record](https://strathprints.strath.ac.uk/id/eprint/32926), [Strathclyde portal](https://pureportal.strath.ac.uk/en/publications/using-cognitive-conflict-and-visualisation-to-improve-mental-mode/) (abstract/snippets only)
- Tunnell Wilson and Krishnamurthi, "Student Understanding of Aliasing and Procedure Calls" (Brown): in an upper-level programming-languages class, roughly 30% of students got each aliasing question wrong on the first quiz, half the class missed at least one; "misunderstandings around aliasing are thus common in this population, despite their experience". About 25% chose an incorrect visual model of aliasing in the diagram question, even when their earlier answers were right, because the diagram notation was not taught. They distinguish variable aliasing (limited to scope; C pointers) from object aliasing (Java, and by extension Python). — [Wilson & Krishnamurthi paper](https://world.cs.brown.edu/~sk/Publications/Papers/Published/tfk-stu-underst-alias-proc-calls/paper.pdf) (I read the text; note audience was college CS students using Pyret/Java, not Python adult beginners)
- Hermans et al. report from earlier work (Sorva, via their references) that errors include "two variables may not refer to the same object". — [Hermans et al. 2018](https://www.felienne.com/wp-content/uploads/2018/08/box-label-vars.pdf)
- Sorva (2008) "The Same but Different: Students' Understandings of Primitive and Object Variables" (Koli Calling) is cited in the Chiodini inventory's reference list; content not read. — [Chiodini et al. 2021](https://luce.si.usi.ch/assets/publications/chiodiniCuratedInventoryProgramming2021.pdf) (LEAD-ONLY)
- Python-specific explanatory material for names/references (MIT 6.0001 "list aliasing mutation", Williams College, IceCube bootcamp slides) exists and treats aliasing as a common confusion point; a Python mailing-list thread debates whether "aliasing" is even the right word for Python name binding. These are course materials/discussions, not studies. — [MIT OCW](https://ocw.mit.edu/courses/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/resources/list-aliasing-mutation), [python-list thread](https://www.python.org/pipermail/python-list/2017-September/876969.html)
- I found no controlled study of novice understanding of `b = a` vs `b = a.copy()`, nested-list shallow copy, or `+=` mutate-vs-rebind in Python.

### Inferences
- The Ma et al. result supports a "predict, see the conflict, then see the arrows diagram" loop for reference assignment. This matches the user's interactive-play goal, but the studies were Java-era with small samples.
- The Brown result suggests that arrow/object diagrams should be explained once explicitly (what a box, arrow, and shared target mean) rather than assumed to be self-explanatory.
- Name-tag/label model (names as tags attached to objects, two tags on one object) is the most consistent mental model for Python, and is the same label metaphor that did better on multiple values for variables (Hermans). For integers/strings (immutable) the model does not expose aliasing; contrast with lists to show why mutation is the difference. Design inference.
- "Does `+=` mutate or rebind" is a notorious Python trap (`lst += [x]` mutates in place; `n += 1` rebinds) but I have no retrieved source; treat as background knowledge and test in the app by showing object identity (id/arrow target).

### Concrete predict-then-reveal items (Python)
1. `a = [1, 2]; b = a; b.append(3); print(a)` → [1, 2, 3]. Contrast with `b = a.copy()` (or `list(a)`, `a[:]`) → a unchanged.
2. `x = 5; y = x; y = y + 1; print(x)` → 5, then the list case, to show why ints "behave differently" (rebinding vs mutation).
3. Shallow copy: `a = [[1], [2]]; b = a.copy(); b[0].append(9); print(a)` → [[1, 9], [2]]; then `b.append([3])` leaves a unchanged. Contrast with `copy.deepcopy`.
4. `def f(lst): lst.append(1)` vs `lst = lst + [1]`: shows mutation visible to caller vs rebind not (BACKGROUND, unsourced).
5. `a = [1]; b = a; a = a + [2]; print(b)` → [1] (rebind breaks the link) versus `a += [2]` → b sees [1, 2].

### Backfire risks
- Box metaphor with "box contains the list" implies b = a copies the contents; Hermans et al. show box-model teaching correlates with worse performance on a related variables test; direct evidence of the box model causing aliasing errors was NOT found (Hermans measured multiple values, not aliasing). Do not claim it.
- Guzdial/others argue box metaphor yields a "wide variety" of misconceptions (blog-level, snippet only).
- Terminology: the word "alias" itself is contested for Python (python-list thread); prefer "two names, one object".

### Interactive manipulation ideas
- Toggle "alias (b = a)" vs "copy (b = a.copy())" vs "deep copy" then press mutate buttons (append, assign element, `+=`); watch arrows to shared or separate objects light up, with a "who changed?" prompt first.
- Drag a name tag from one list object to another to see rebinding vs mutation.
- Nested-list view where inner lists show as separate objects, with a "copy" slider showing which layers are duplicated.
- Show object identity badges (#1, #2) rather than raw `id()` numbers.

### Gaps
- No controlled study found on Python aliasing for beginners.
- No retrieved source on `+=` semantics misconceptions or nested-list copy errors.
- Ma et al. and Sorva 2008 full texts not read; sample sizes reported only as in abstracts.

---

## Cross-cutting: which representations are recommended, and what is the evidence

### Takeaway
Best-supported: (1) label/"is" language over box/"contains" language for reassignment; (2) cognitive-conflict + visualisation over visualisation alone for reference assignment (Ma et al., small samples); (3) explicit teaching of notional machines (Sorva 2013) and of variable roles (Sajaniemi, authors' own studies). Python Tutor is widely used but I did not find a controlled learning-effect result in the retrieved material.

### Cited Findings
- Sorva (2013, ACM TOCE 13) argues notional machines are a major challenge and should be an explicit learning objective; paper listed as pp. 1-31. Details not read. — [Crossref record](https://api.crossref.org/works/10.1145%2F2483710.2483713) (LEAD-ONLY)
- Qian and Lehman (2017, ACM TOCE 18(1), DOI 10.1145/3077618): review concludes students show misconceptions and difficulties across syntactic, conceptual and strategic knowledge; argues instructors need pedagogical content knowledge of misconceptions. Full taxonomy not read. — [dblp](https://dblp.uni-trier.de/rec/journals/jeric/QianL17.html), [Springer Professional](https://www.springerprofessional.de/doi/10.1145/3077618) (abstract level)
- Sorva's Visual Program Simulation (VPS): learners act as the machine, manipulating diagram elements, with feedback aimed at suspected misconceptions (this is the "play with the model" approach). Koli Calling 2012 paper on student mistakes in VPS; claims here are from abstract-level text. — [Sorva thesis (copy)](https://drlabratory.github.io/training-course/uploads/2012/08/sorva-thesis-1.pdf) (not read in full)
- Python Tutor: step through code and see variable/object diagrams; 200,000+ users over three years per Guo's paper; no outcome data in what I saw. — [Guo 2013](https://pg.ucsd.edu/publications/Online-Python-Tutor-web-based-program-visualization_SIGCSE-2013.pdf)
- RPF recommends predict/discuss approaches (peer instruction, MCQs, concept maps) and warns that learners may discard conflicting evidence rather than update; analogies should be explicitly distinguished from the concept. — [RPF](https://static.raspberrypi.org/files/curriculum/quickreads/19-Pedagogy_Summary_Alternative_Conceptions_V3_2023.pdf)
- Swidan et al. recommend varied exercises per concept and early intervention. — [TU Delft record](https://repository.tudelft.nl/record/uuid:e94d570b-6217-49cb-96f4-1c81e9a50588)

### Inferences
- Combine: label/arrow object diagram + "predict first" prompt + stepping control + tracing table. This lines up with Ma et al. (conflict + visualisation) and the RPF warning.
- Hold the animation to one concept per scene; the Brown finding shows unexplained diagram notation produces misreadings.

### Gaps
- No controlled evidence retrieved on tracing tables, number-line/ruler, or bar charts for loops; treat as design hypotheses.
- Not retrieved: Qian and Lehman concept-level details, du Boulay 1986 primary text, Kohn's work on variable misconceptions, any evidence specific to adult self-learners using interactive tools.

---

## Notes for the main session (no memory-derived items used)
- Source-quality summary: strongest retrieved primary evidence = Hermans et al. box vs label experiment (n=496) and Ma et al. conflict+visualisation (n=90 preliminary, 14 of 18 shifted) and Wilson and Krishnamurthi (aliasing, college CS students). Everything on slicing, `range` boundaries and `+=` is background/folklore-level in these notes.
