# Python-only syllabus coverage: authoritative syllabi and courses (retrieved Dec 2026)

Retrieval note: pages were read via a fetch tool that summarises pages with a small model, so wording marked "verbatim" is as returned by that tool, not independently verified. Items not retrieved are listed under Gaps.

## 1. Python Institute PCEP and PCAP official syllabi

### Takeaway
PCEP-30-03 (5 blocks, 35 questions) covers fundamentals through functions, exceptions, text/CSV files and math/random. It has no OOP, no testing, no pathlib. PCAP-31-04 (6 blocks, 42 questions) is where OOP (28.5%), modules/packages/pip, comprehensions, closures, pathlib, unit tests, tracebacks/debugging, collaboration and AI-assisted coding appear. Neither official page states a Python 3.x minor version.

### Cited Findings
**PCEP-30-03** (exam code PCEP-30-03; 35 questions, 50 min, 70% pass, 5-year validity per search summary; blueprint v1.5 revised 2 Nov 2026 per the same summary; Python version not stated on the page) — [PCEP page](https://pythoninstitute.org/pcep), [PCEP syllabus](https://pythoninstitute.org/pcep-exam-syllabus), [search summary](https://pythoninstitute.org/pcep-exam-syllabus)
- Block 01 "Computer Programming and Python Fundamentals" 17% (6 q). Objectives: 1.1.1 programming language structure and code execution; 1.2.1 structural rules of Python programs; 1.3.1 literals; 1.3.2 variables and naming conventions; 1.4.1 operators and expressions; 1.4.2 console I/O and type conversions.
- Block 02 "Control Flow: Conditional Blocks and Loops" 23% (8 q). 2.1.1 if/if-else; 2.1.2 if-elif-else; 2.1.3 compound and nested conditionals; 2.2.1 while; 2.2.2 for/in over iterables; 2.2.3 range(); 2.2.4 nested loops; 2.2.5 break, continue, pass.
- Block 03 "Data Collections: Lists, Tuples, Sets, Dictionaries, and Strings" 26% (9 q). 3.1.1 construct/access lists; 3.1.2 modify, search, sort, iterate lists; 3.1.3 multidimensional lists; 3.2.1 tuples; 3.3.1 sets (unique values); 3.4.1 dictionaries; 3.5.1 construct strings and access contents; 3.5.2 process and transform strings; 3.5.3 format values as strings (f-strings per the PCEP page).
- Block 04 "Functions and Exceptions" 20% (7 q). 4.1.1 define/invoke functions; 4.1.2 return values; 4.1.3 parameters and arguments (positional, keyword, default per PCEP page); 4.1.4 variable numbers of arguments; 4.1.5 variable scope; 4.2.1 explain and recognize basic exceptions; 4.2.2 try/except.
- Block 05 "File Handling and Module Imports" 14% (5 q). 5.1.1 text files; 5.1.2 CSV files; 5.2.1 import and use modules; 5.2.2 math module; 5.2.3 random module.
- Page states weights are "blueprint scoring weights and may differ from question-count percentages". Objective titles above are verbatim from the syllabus page (sub-bullets not retrieved).

**PCAP-31-04** (exam code PCAP-31-04; 42 questions, 65 min, 72% pass, 5-year validity per search summary; Python version not named, only a reference to "Python 3" in sub-item 5.3.2.3 about map()/filter() returning iterators) — [PCAP page](https://pythoninstitute.org/pcap), [PCAP syllabus](https://pythoninstitute.org/pcap-exam-syllabus)
- Block 01 "Modules and Packages" 12% (5 q): 1.1.1 import statements and namespace rules; 1.1.2 inspect module contents, module search paths; 1.2.1 user-defined modules; 1.2.2 create/organize packages; 1.3.1 manage external packages and project dependencies (pip, per PCAP page).
- Block 02 "Exceptions" 12% (5 q): 2.1.1 handle exception types and inspect exception objects; 2.1.2 else and finally; 2.1.3 exception hierarchy; 2.1.4 raise and propagate; 2.2.1 custom exception classes.
- Block 03 "Strings" 9.5% (4 q): 3.1.1 character encoding and Unicode code points; 3.2.1 immutability and comparison; 3.2.2 is...() validation methods; 3.2.3 search and ordering.
- Block 04 "Object-Oriented Programming" 28.5% (12 q): 4.1.1 OOP principles; 4.1.2 class components and object relationships; 4.2.1 instance and class variables; 4.2.2 namespaces and name mangling; 4.3.1 instance methods; 4.4.1/4.4.2 introspection and class metadata; 4.5.1 single inheritance; 4.5.2 multiple inheritance and diamond/MRO; 4.5.3 type and identity checks in polymorphism; 4.6.1 construct and initialize instances; 4.6.2 flexible and safe initialization.
- Block 05 "Advanced Python Constructs and I/O" 24% (10 q): 5.1.1 comprehensions; 5.1.2 nested comprehensions; 5.2.1 match-case structural pattern matching; 5.2.2 else on loops; 5.3.1 lambda; 5.3.2 map() and filter(); 5.3.3 closures; 5.4.1 I/O terminology and modes; 5.4.2 text and binary file operations safely; 5.4.3 pathlib.
- Block 06 "Testing, Debugging, Collaborative Development, and AI Assistance" 14% (6 q): 6.1.1 unit testing, test cases and assertions; 6.1.2 debug and identify causes of defects (tracebacks per PCAP page); 6.2.1 shared repositories and version control; 6.2.2 review/validate changes (branches, code reviews, CI per PCAP page); 6.3.1 use AI-assisted tools to generate/improve code; 6.3.2 validate and use AI-generated code responsibly (data protection per PCAP page).
- Total 100% = 42 questions.
- Conflict: a third-party Udemy listing says PCEP-30-03 is 30 questions / 40 minutes, contradicting the official 35 / 50 (third-party, less reliable) — see search summary above.

### Inferences
- The PCEP 5-block order (fundamentals, control flow, collections, functions+exceptions, files+modules) is a good official-body reference sequence for a beginner course; note it puts collections BEFORE functions, and exceptions together with functions.
- PCAP 31-04 now bakes in AI-assisted development and git collaboration, signalling industry direction even for associate level.

### Gaps
- Exact Python minor version: neither official page states one (PCAP says only "Python 3"). Not retrieved.
- Sub-bullet wording under each objective not retrieved (tool omitted for brevity).
- PCEP-30-03 vs older PCEP-30-02 block differences not retrieved.

## 2. Official Python Tutorial (docs.python.org/3)

### Takeaway
Docs page retrieved is the Python 3.15.3 tutorial (16 items). Order: interpreter, informal intro, control flow tools, data structures, modules, I/O, errors/exceptions, classes, stdlib tours, venv/pip.

### Cited Findings
- Version shown: Python 3.15.3 documentation — [Tutorial index](https://docs.python.org/3/tutorial/index.html)
- Chapters in order: 1 Whetting Your Appetite; 2 Using the Python Interpreter; 3 An Informal Introduction to Python; 4 More Control Flow Tools; 5 Data Structures; 6 Modules; 7 Input and output; 8 Errors and Exceptions; 9 Classes; 10 Brief tour of the standard library; 11 Brief tour of the standard library, part II; 12 Virtual Environments and Packages; 13 What Now?; 14 Interactive Input Editing and History Substitution; 15 Floating-Point Arithmetic: Issues and Limitations; 16 Appendix — [Tutorial index](https://docs.python.org/3/tutorial/index.html)

### Inferences
- Chapter content (e.g. that ch.4 covers defining functions, default/keyword arguments, match; ch.5 covers list comprehensions, tuples, sets, dictionaries, looping techniques; ch.9 covers iterators/generators) is from my background knowledge, NOT retrieved this session; verify before citing.

### Gaps
- Sub-section lists per chapter not retrieved.

## 3. University and book sources, in order

### Takeaway
All retrieved intro sources teach variables/conditionals/loops/functions/strings/lists first; dictionaries, files, exceptions mid-course; classes late. Helsinki and MIT stress references/aliasing; CS50P and Crash Course emphasise testing; ATBS and CS50P emphasise regex and file I/O.

### Cited Findings
**Harvard CS50P** (page does not name a year edition; only an image path contains /2023/) — [CS50P](https://cs50.harvard.edu/python/): Week 0 Functions, Variables; 1 Conditionals; 2 Loops; 3 Exceptions; 4 Libraries; 5 Unit Tests; 6 File I/O; 7 Regular Expressions; 8 Object-Oriented Programming; 9 Et Cetera; then final project. Each week has lecture, shorts, problem set.

**MIT 6.0001** Fall 2016 (uses Python 3.5, half-semester) — [Syllabus](https://ocw.mit.edu/courses/6-0001-introduction-to-computer-science-and-programming-in-python-fall-2016/pages/syllabus/): 1 What is computation?; 2 Branching and Iteration; 3 String Manipulation, Guess and Check, Approximations, Bisection; 4 Decomposition, Abstractions, Functions; 5 Tuples, Lists, Aliasing, Mutability, Cloning; 6 Recursion, Dictionaries; 7 Testing, Debugging, Exceptions, Assertions; 8 Object Oriented Programming; 9 Python Classes and Inheritance; 10 Understanding Program Efficiency, Part 1; 11 Part 2; 12 Searching and Sorting. (This is a 2016 archived course, not current.)

**University of Helsinki Python Programming MOOC** — current 2026 edition at programming-26.mooc.fi (2025 edition programming-25.mooc.fi has same 14-part structure; 2025 part titles not exposed). Parts 1-7 "Introduction to Programming (BSCS1001)", 8-14 "Advanced Course in Programming (BSCS1002)"; part 14 is project work — [2026 index](https://programming-26.mooc.fi/), [2025 index](https://programming-25.mooc.fi/). Section titles retrieved (2026 edition unless noted):
- Part 1: Getting started; Information from the user; More about variables; Arithmetic operations; Conditional statements — [2025 part 1](https://programming-25.mooc.fi/part-1)
- Part 2: Programming terminology; More conditionals; Combining conditions; Simple loops — [part 2](https://programming-26.mooc.fi/part-2)
- Part 3: Loops with conditions; Working with strings; More loops; Defining functions — [part 3](https://programming-26.mooc.fi/part-3)
- Part 4: VS Code editor, Python interpreter and built-in debugging tool; More functions; Lists; Definite iteration; Print statement formatting; More strings and lists — [part 4](https://programming-26.mooc.fi/part-4)
- Part 5: More lists; References; Dictionary; Tuple — [part 5](https://programming-26.mooc.fi/part-5)
- Part 6: Reading files; Writing files; Handling errors; Local and global variables — [part 6](https://programming-26.mooc.fi/part-6)
- Part 7: Modules; Randomness; Times and dates; Data processing; Creating your own modules; More Python features — secondary: web-search snippet of [part 7](https://programming-26.mooc.fi/part-7), page itself not fetched
- Part 8: Objects and methods; Classes and objects; Defining classes; Defining methods; More examples of classes — [part 8](https://programming-26.mooc.fi/part-8)
- Part 9: Objects and references; Objects as attributes; Encapsulation; Scope of methods; Class attributes; More examples with classes — [part 9](https://programming-26.mooc.fi/part-9)

**Automate the Boring Stuff with Python, 3rd Edition** — [ATBS](https://automatetheboringstuff.com/): Ch1 Python Basics; 2 if-else and Flow Control; 3 Loops; 4 Functions; 5 Debugging; 6 Lists; 7 Dictionaries and Structuring Data; 8 Strings and Text Editing; 9 Text Pattern Matching with Regular Expressions; 10 Reading and Writing Files; 11 Organizing Files; 12 Designing and Deploying Command Line Programs; 13 Web Scraping; 14 Excel Spreadsheets; 15 Google Sheets; 16 SQLite Databases; 17 PDF and Word Documents; 18 CSV, JSON, and XML Files; 19 Keeping Time, Scheduling Tasks, and Launching Programs; 20 Sending Email, Texts, and Push Notifications; 21 Making Graphs and Manipulating Images; 22 Recognizing Text in Images; 23 Controlling the Keyboard and Mouse; 24 Text-to-Speech and Speech Recognition Engines; Appendix A Installing Third-Party Packages; Appendix B Answers.

**Python Crash Course, 3rd Edition (No Starch)** — [No Starch](https://nostarch.com/python-crash-course-3rd-edition): Part I Basics: 1 Getting Started; 2 Variables and Simple Data Types; 3 Introducing Lists; 4 Working with Lists; 5 if Statements; 6 Dictionaries; 7 User Input and while Loops; 8 Functions; 9 Classes; 10 Files and Exceptions; 11 Testing Your Code. Part II Projects: 12 A Ship That Fires Bullets; 13 Aliens!; 14 Scoring; 15 Generating Data; 16 Downloading Data; 17 Working with APIs; 18 Getting Started with Django; 19 User Accounts; 20 Styling and Deploying an App. Appendices A-E: Installation and Troubleshooting; Text Editors and IDEs; Getting Help; Using Git for Version Control; Troubleshooting Deployments.

**Real Python** — secondary only: search summary says the "Python Basics: Introduction to Python" learning path is the recommended start for total beginners, with one video course per chapter of the Python Basics book; 17 or 18 resources (count varies by page) — [learning path](https://realpython.com/learning-paths/python-basics), [search results](https://realpython.com/learning-paths/). Course-by-course list NOT retrieved (403).

**roadmap.sh/python** — page text (flowchart not captured) mentions: Python basics (data types, null values, functions, OOP), libraries (NumPy, Pandas, Requests), data structures (linked lists, trees, hash maps), Git, projects with APIs/automation/data processing, backend frameworks Django/Flask/FastAPI, SQL, REST, clean code, DSA, OOP or functional — [roadmap.sh](https://roadmap.sh/python). No ordered node list retrieved.

**ACM/IEEE CS2023 SDF** — only the "SIGCSE 2022 Version" page on csed.acm.org was retrieved (labelled CS2023 site; not necessarily the final CS2023 text) — [SDF page](https://csed.acm.org/knowledge-areas-software-development-fundamentals-sdf-sigcse-2022-version/). Units (hours): SDF/Fundamental Programming Concepts (10): variables and types, control flow, functions and classes, file and API I/O, structured data types, recursion, readable coding style; SDF/Fundamental Data Structures (12): standard ADTs, choosing structures, string processing, performance effects; SDF/Algorithms and Design (11): algorithm concept, efficiency, sorting/searching/traversal, measuring time and space; SDF/Development Methods (10): reading code, unit testing, basic source control, IDE and debugger, finding help online. Total 43 hours. Context: CS2023 has 17 knowledge areas; SDF sits in the Software Development competency area ([search summary](https://csed.acm.org/knowledge-areas/)). Older CS2013 had similar 43-hour SDF with different unit names.

### Inferences
- Mid-course order consensus: strings often early (Helsinki part 3, MIT lec 3, ATBS ch.8 later, CS50P folds into later weeks); dictionaries after lists in all; exceptions: CS50P week 3 (early), MIT lec 7, Helsinki part 6, PCEP with functions, PCC ch.10.
- Helsinki puts "References" (aliasing) in part 5 alongside dict/tuple; MIT lec 5 pairs aliasing/mutability/cloning with tuples and lists.

### Gaps
- Real Python path contents, roadmap.sh ordered nodes, final CS2023 SDF text (and its Python-specific mapping) not retrieved.
- Helsinki parts 7 (primary), 10-13 section titles not retrieved; 2025 part 2-14 titles not retrieved (2026 used instead; may differ).
- CS50P edition year not stated on page; MIT page is the 2016 offering.
- Per-chapter ATBS/PCC subtopics not retrieved.

## 4. Topic-by-source coverage matrix

Legend: Y = appears in retrieved lists/titles; (y) = likely but only by my background knowledge or only implied (marked inference); - = not found in retrieved lists. PCEP/PCAP = official objectives. Tut = docs tutorial 3.15 chapter titles. Hel = Helsinki 2026 retrieved parts 1-6, 8-9 (+7 secondary). RP and roadmap.sh and CS2023 columns are partial.

| Topic | PCEP | PCAP | Tut | CS50P | MIT | Hel | ATBS | PCC | CS2023 SDF | roadmap |
|---|---|---|---|---|---|---|---|---|---|---|
| variables, types, expressions, I/O | Y | - | Y(ch3) | Y wk0 | Y | Y p1 | Y ch1 | Y ch2 | Y | Y |
| conditionals | Y | - | Y ch4 | Y wk1 | Y | Y p1-2 | Y ch2 | Y ch5 | Y | - |
| loops/range | Y | - | Y ch4 | Y wk2 | Y | Y p2-4 | Y ch3 | Y ch4,7 | Y | - |
| functions, args, scope | Y | - | Y ch4 | Y wk0 | Y | Y p3-4,6 | Y ch4 | Y ch8 | Y | Y |
| strings, slicing, formatting | Y | Y (encoding) | Y ch3 | (y) | Y lec3 | Y p3-4 | Y ch8 | Y ch2 | Y | - |
| lists | Y | - | Y ch5 | (y) | Y | Y p4-5 | Y ch6 | Y ch3-4 | Y | - |
| tuples, sets, dicts | Y | - | Y ch5 | (y) | Y tuples,dict | Y p5 | Y ch7 | Y ch6 | Y | - |
| aliasing / references | (y) | - | - | - | Y lec5 | Y p5,9 | - | - | - | - |
| exceptions (try/except) | Y | Y deep | Y ch8 | Y wk3 | Y lec7 | Y p6 | - | Y ch10 | - | - |
| debugging / testing | - | Y blk6 | - | Y wk5 unit tests | Y lec7 | Y p4 debugger | Y ch5 | Y ch11 | Y Dev Methods | - |
| file I/O | Y text+CSV | Y +binary,pathlib | Y ch7 | Y wk6 | - | Y p6 | Y ch10-11 | Y ch10 | Y | - |
| JSON/CSV | CSV | - | (y) | - | - | (y) | Y ch18 | Y ch16 | - | - |
| modules/imports | Y | Y deep | Y ch6 | Y wk4 libraries | - | Y p7 | App A | - | - | Y libs |
| pip/venv/packages | - | Y | Y ch12 | - | - | - | App A | App A | - | - |
| classes/OOP | - | Y 28.5% | Y ch9 | Y wk8 | Y lec8-9 | Y p8-9 | - | Y ch9 | Y (classes) | Y |
| dataclasses | - | - | - | - | - | - | - | - | - | - (not found in any retrieved list) |
| comprehensions | - | Y | (y) | - | - | (y) | - | (y) | - | - |
| lambda/map/filter/closures | - | Y | (y) | - | - | - | - | - | - | - |
| iterators/generators | - | partial (map/filter iterators) | (y) | - | - | - | - | - | - | - |
| context managers (with) | - | (y, I/O safely) | (y) | - | - | - | - | - | - | - |
| type hints | - | - | - | - | - | - | - | - | - | - |
| unit testing | - | Y | - | Y | Y (testing) | - | - | Y ch11 | Y | - |
| logging | - | - | - | - | - | - | - | - | - | - |
| tracebacks | - | Y | - | - | - | Y (error messages page) | - | - | - | - |
| PEP 8 / linters | - | - | - | - | - | - | - | - | Y "readable coding style" | Y "clean code" |
| decorators | - | - | - | - | - | - | - | - | - | - |
| async | - | - | - | - | - | - | - | - | - | - |
| regex | - | - | - | Y wk7 | - | - | Y ch9 | - | - | - |
| HTTP/APIs | - | - | - | - | - | - | Y ch13 scraping | Y ch17 | Y API I/O | Y |
| pandas/NumPy | - | - | - | - | - | - | (charts ch21) | Y ch15-16 data viz | - | Y |
| version control/git | - | Y | - | - | - | - | - | Y App D | Y | Y |
| recursion | - | - | - | - | Y lec6 | - | - | - | Y | - |
| searching/sorting/efficiency | - | - | - | - | Y lec10-12 | - | - | - | Y | Y DSA |
| stdlib tours (math/random/datetime) | Y math,random | - | Y ch10-11 | Y wk4 (random, statistics per my knowledge) | - | Y p7 random, times | Y ch19 | - | - | - |

Notes on matrix: "-" means not found in the retrieved headings only; deeper section text was not retrieved, so a "-" may hide coverage inside a chapter (e.g. CS50P week 9 "Et Cetera", Tutorial ch5 comprehensions). Cells marked (y) rely on background knowledge. Dataclasses, type hints, logging, decorators, async were absent from every retrieved title/objective list.

### Frequency tiers (inference from matrix)
- Core (nearly all sources): variables/types/I-O, conditionals, loops, functions, strings, lists, dictionaries, exceptions (all but a few), file I/O.
- About half: tuples/sets as named units, classes/OOP (PCAP, Tut, CS50P, MIT, Helsinki, PCC; not PCEP, ATBS), modules/imports, unit testing/debugging, aliasing/references (MIT, Helsinki only explicit).
- Few: regex (CS50P, ATBS), pip/venv (Tutorial, PCAP, ATBS/PCC appendix), comprehensions, lambda/closures, pathlib (PCAP only retrieved), git (PCAP, PCC, CS2023), JSON/CSV (PCEP CSV; ATBS), APIs (PCC, ATBS, CS2023), pandas/NumPy (roadmap, PCC data chapters), recursion/efficiency (MIT, CS2023).
- Absent from retrieved lists: dataclasses, type hints, logging, decorators, async, PEP 8 as an explicit unit (only "readable coding style"/"clean code").

## 5. Comparison with the app's existing 16 lessons

(Lesson list is as given in the task prompt.)

### Takeaway
All 16 lessons map to PCEP-level or common beginner material; there is no gap in PCEP blocks 1-4 except named items below. Missing relative to sources: file I/O (text/CSV), modules/import (math/random), f-string/print formatting as its own unit, variable-length args (*args/**kwargs) and scope, multidimensional lists, classes, testing, plus roadmap-level items.

### Cited Findings (mappings are my comparison against the cited lists above)
- Covered: variables/expressions (PCEP 1.3-1.4); types and conversion (1.4.2); conditions/booleans (2.1); loops/range (2.2); lists/indexing (3.1); functions/return (4.1.1-4.1.2); strings/slicing (3.5); tuples/unpacking (3.2); dictionaries (3.4); sets (3.3); exceptions (4.2); debugging with observed values (ATBS ch5 Debugging, MIT lec7, PCAP 6.1.2, Hel p4 debugger); list comprehensions (PCAP 5.1); aliasing/shallow copies (MIT lec5, Hel p5 References); sequence unpacking (no retrieved source lists it as a unit; the PCEP tuple objective sub-bullets not retrieved); default/keyword arguments (PCEP 4.1.3, Tut ch4).
- Missing vs PCEP: print/string formatting (3.5.3), break/continue/pass and nested loops (2.2.4-2.2.5, if not folded into loops lesson), multidimensional lists (3.1.3), variable-length arguments (4.1.4), variable scope (4.1.5), text files and CSV (5.1), modules, math, random (5.2).
- Missing vs wider sources: classes/OOP (CS50P wk8, MIT 8-9, Hel p8-9, PCC ch9), unit testing (CS50P wk5, PCC ch11, PCAP 6.1.1), modules/packages/pip/venv (Tut ch6, 12; PCAP blk 1), regex (CS50P wk7, ATBS ch9), recursion (MIT lec6), lambda/closures (PCAP 5.3).
- Ordering differences: app places exceptions after sets and before debugging; CS50P puts exceptions at week 3 (right after loops), PCEP groups exceptions with functions, MIT after dicts/recursion. App places aliasing and default/keyword args late (lessons 14, 16); PCEP covers default/keyword args inside functions block, so they would normally follow functions/return directly. Dictionaries after tuples is the reverse of Hel p5 (dictionary, then tuple). List comprehension (PCAP-level) comes before aliasing, whereas Helsinki/MIT teach aliasing/references with lists. Strings: the app teaches functions before strings/slicing; MIT (strings lec3, functions lec4) and Helsinki (strings p3, functions p3 last section) teach strings first or alongside, while PCEP lists strings last of block 3.

### Inferences
- The app's 16 lessons ≈ PCEP blocks 1-4 + a few early-PCAP items; a "PCEP-complete" Python-only syllabus needs about 4-6 additions (formatting, scope/*args, files+CSV, modules/math/random, nested/2D lists, loop control).
- Highest-value additions beyond PCEP, by cross-source frequency: file I/O (already PCEP), basic classes, unit testing/pytest basics, venv/pip. Others (dataclasses, type hints, logging, decorators, async) have no support in these sources and should be treated as industry-driven extras requiring other evidence.

### Gaps
- Industry-demand evidence (job postings, surveys) was outside this task's source list and not gathered.
- Lessons' internal content not inspected; comparison is by title only.
