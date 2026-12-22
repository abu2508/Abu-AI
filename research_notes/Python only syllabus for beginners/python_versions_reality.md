# Python version reality (as of 2026-12-22) for a Python-only beginner syllabus

All facts below were fetched on 2026-12-22 from the cited official pages. Page text was fetched through a summarising tool, so quotes are as relayed; items marked UNVERIFIED were not confirmed on an official page.

## Which Python versions are current / supported / EOL, and is 3.15 out?

### Takeaway
As of Dec 2026, 3.15 is already final (released 2026-10-09), not beta/RC. 3.15 and 3.14 are in bugfix, 3.13/3.12/3.11 are security-only, and 3.10 went EOL on 2026-10-01. A syllabus should target "Python 3.13 or newer" and be written to run on 3.14 (the version Pyodide currently ships).

### Cited Findings
- devguide status table: 3.15 = bugfix (PEP 790), first release 2026-10-09, EOL scheduled 2031-10; 3.14 = bugfix (PEP 745), first release 2025-10-07, EOL 2030-10; 3.13 = security (PEP 719), released 2024-10-07, EOL 2029-10; 3.12 = security (PEP 693), released 2023-10-02, EOL 2028-10; 3.11 = security (PEP 664), EOL 2027-10; 3.10 = end-of-life, EOL 2026-10-01; 3.9 EOL 2025-10-31; main = 3.16 feature branch (PEP 826), first release scheduled 2027-10-06 — [devguide versions](https://devguide.python.org/versions/)
- PEP 790 lists all 3.15.0 milestones as actual: beta 1 2026-05-07, rc1 2026-08-04, rc3 2026-10-02, final 2026-10-09; bugfix 3.15.1 (2026-10-21), 3.15.2 (2026-10-26), 3.15.3 (2026-12-08) done; 3.15.4 expected 2027-02-02 — [PEP 790](https://peps.python.org/pep-0790/)
- python.org/downloads latest listed: 3.15.3 (Dec 8, 2026); 3.14.11 (Dec 8, 2026); 3.13.18, 3.12.16, 3.11.18 (Oct 25, 2026); 3.10.22 (Oct 1, 2026, end-of-life) — [python.org downloads](https://www.python.org/downloads/)
- Annual cycle: PEP 602 (not fetched directly; devguide dates are consistent with annual October releases and 5-year support) — UNVERIFIED on PEP 602 page itself.
- Python 2.7 EOL 2020-01-01 — [devguide versions](https://devguide.python.org/versions/)

### Inferences
- Because 3.15 is only ~2.5 months old and library wheels lag, "teach on 3.13/3.14, avoid 3.15-only features" is the safe baseline; 3.14 is also what the browser runner uses (see Pyodide section).
- Any content saying "3.10+" as minimum is now below the security-supported floor (3.11).

### Gaps
- What's New for 3.15 was not read, so 3.15 features are unreviewed.
- PEP 602/745/719/693 pages not individually fetched; the devguide table (which links them) was used instead.

## Which language/tooling features to include (3.10 to 3.14)

### Takeaway
Must-know for beginners: better error messages/tracebacks (3.10-3.13), f-strings, `match` (as an intro-level item), `X | Y` and builtin generic type hints, the 3.13 REPL. Nice-to-have: PEP 695 `type` statement/generic syntax, exception groups, deferred annotations. Not for beginners: free-threading, JIT, t-strings internals.

### Cited Findings
- 3.10: structural pattern matching (PEP 634/635/636), better SyntaxError messages ("'{' was never closed"), "Did you mean" suggestions for NameError/AttributeError, `X | Y` union types (PEP 604, also usable in `isinstance`), parenthesized context managers — [What's New 3.10](https://docs.python.org/3/whatsnew/3.10.html)
- Tutorial documents `match` (section 4.7: literals, `_` wildcard, `|` patterns, capture, class patterns, guards, dotted constants) — [Tutorial: control flow](https://docs.python.org/3/tutorial/controlflow.html)
- 3.11: fine-grained error locations in tracebacks (PEP 657, `^^^^` markers); ExceptionGroup/`except*` (PEP 654); `add_note()` (PEP 678); `tomllib` (PEP 680); "between 10-60% faster than 3.10, 1.25x average" — [What's New 3.11](https://docs.python.org/3/whatsnew/3.11.html)
- 3.12: PEP 701 f-strings (reuse same quote type, multi-line, comments, backslashes inside expressions); PEP 695 `def max[T](...)` and `type Point = ...` statement; NameError "Did you forget to import 'sys'?"; invalid escape sequences like "\d" now SyntaxWarning (use raw strings); `distutils` removed; `venv` no longer installs setuptools — [What's New 3.12](https://docs.python.org/3/whatsnew/3.12.html)
- 3.13: new REPL (multiline editing, history, `help`/`exit`/`quit` without calling, colored prompts/tracebacks, F1/F2/F3); colored tracebacks (`NO_COLOR`, `PYTHON_COLORS`); suggestion that a script named like a stdlib module (e.g. `random.py`) be renamed; "free-threaded mode is experimental ... expect some bugs and a substantial single-threaded performance hit"; JIT (PEP 744) only with `--enable-experimental-jit`, disabled by default; PEP 594 removed 19 "dead battery" modules (cgi, telnetlib, etc.); 2to3 removed; `copy.replace()` added — [What's New 3.13](https://docs.python.org/3/whatsnew/3.13.html)
- 3.14 (released 2025-10-07): PEP 779 "Free-threaded Python is officially supported"; single-thread penalty "roughly 5-10%"; t-strings (PEP 750, `t'...'` returns `string.templatelib.Template`); deferred annotation evaluation (PEP 649/749), forward references no longer need string quotes, new `annotationlib`; REPL syntax highlighting; macOS/Windows binaries "support the experimental just-in-time compiler"; PEP 758 `except A, B:` without parentheses (no `as`); PEP 765 SyntaxWarning for return/break/continue leaving `finally`; `compression.zstd`; multiprocessing default on Linux changed to `forkserver` — [What's New 3.14](https://docs.python.org/3/whatsnew/3.14.html)
- PEP 779: "supported" = Phase II, "officially supported but still optional"; Phase III (free-threaded as default) is left to a future PEP and has not happened; reported costs ~10% slower single-thread, 15-20% more memory — [PEP 779](https://peps.python.org/pep-0779/)

### Inferences
- Must-know: tracebacks/error-message reading, f-strings, type hints in `list[int]`/`X | Y` form, REPL use, basic `match` (one lesson). Skip for beginners: `except*`, PEP 695 generics, `annotationlib`, t-strings, free-threading, JIT, `forkserver`.
- Mention only as "good to know exists": free-threaded build is optional and not default; the GIL is still on in the default build as of 3.14 (per PEP 779 Phase III not reached). Whether 3.15 changed this is UNVERIFIED.
- PEP 758 (`except A, B:`) in 3.14 conflicts visually with old Python 2 `except A, e:` syntax; teach parenthesised form `except (A, B):` for compatibility with 3.13 and below (inference, not an official recommendation).

### Gaps
- Exact 3.14 body text of the PEP 779 section was truncated; the PEP itself was used.
- 3.15 What's New not read.
- Only the first ~100k characters of each What's New page were read.

## Verified behaviours (with docs and version)

### Takeaway
Each classic pitfall is documented officially; none changed recently except dict ordering (language guarantee since 3.7).

### Cited Findings
- Mutable default args: "The default value is evaluated only once ... mutable object such as a list, dictionary..."; fix with `None` sentinel — [Tutorial 4.9.1 Default Argument Values](https://docs.python.org/3/tutorial/controlflow.html#default-argument-values); [FAQ: Why are default values shared between objects?](https://docs.python.org/3/faq/programming.html#why-are-default-values-shared-between-objects)
- Shallow vs deep copy: "A shallow copy constructs a new compound object and then ... inserts references"; "A deep copy ... recursively, inserts copies" — [copy module](https://docs.python.org/3/library/copy.html)
- Slicing copies: FAQ says "Sequences can be copied by slicing: `new_l = l[:]`"; the `copy()` sequence method is documented as "a shallow copy ... equivalent to `sequence[:]`" — [FAQ: How do I copy an object](https://docs.python.org/3/faq/programming.html#how-do-i-copy-an-object-in-python); [Built-in types: sequences](https://docs.python.org/3/library/stdtypes.html)
- `==` vs `is`: "`a is b` is equivalent to `id(a) == id(b)`"; identity tests should not be used on int/str constants; use `is` for `None` per PEP 8 — [FAQ: identity tests](https://docs.python.org/3/faq/programming.html#when-can-i-rely-on-identity-tests-with-the-is-operator)
- `range` stop exclusive: "The given end point is never part of the generated sequence"; `range` is not a list — [Tutorial 4.3](https://docs.python.org/3/tutorial/controlflow.html#the-range-function); formula `r[i] = start + step*i`, `r[i] < stop` — [stdtypes ranges](https://docs.python.org/3/library/stdtypes.html#ranges)
- Floor division `//` "always rounded towards minus infinity: `1//2` is 0, `(-1)//2` is -1" — [stdtypes numeric types](https://docs.python.org/3/library/stdtypes.html#numeric-types-int-float-complex). Version in which `/` became true division (3.0, PEP 238): UNVERIFIED on a fetched page.
- Strings: "Strings are immutable sequences of Unicode code points"; build with `str.join()` or `io.StringIO` — [stdtypes text sequence type](https://docs.python.org/3/library/stdtypes.html#text-sequence-type-str)
- Dict insertion order: 3.7 What's New says insertion-order preservation "has been declared to be an official part of the Python language spec" — [What's New 3.7](https://docs.python.org/3/whatsnew/3.7.html). CPython 3.6 did it as an implementation detail: UNVERIFIED on a fetched page (the dict section of stdtypes was not retrieved).
- Tuple augmented assignment surprise (`t[0] += [...]` raises TypeError but mutates list) — [FAQ](https://docs.python.org/3/faq/programming.html#why-does-a-tuple-i-item-raise-an-exception-when-the-addition-works)
- Printf-style `%` formatting docs warn of "a variety of quirks that lead to a number of common errors" and point to f-strings, `str.format()`, `string.Template` — [stdtypes printf-style formatting](https://docs.python.org/3/library/stdtypes.html#printf-style-string-formatting)
- Sequence patterns in `match` don't match strings/iterators; True/False/None compared by identity — [What's New 3.10](https://docs.python.org/3/whatsnew/3.10.html)

### Inferences
- A beginner "Gotchas" module can cite exactly these pages: defaults, aliasing/copy, `is` vs `==`, immutability, exclusive range end.

### Gaps
- Official doc text for the dict-ordering guarantee in the `dict` type docs was not retrieved (only the 3.7 What's New).
- Integer-division change (3.0) not verified here.

## What to avoid teaching and current tooling

### Takeaway
Python 2 idioms, `import *`, bare `except`, `setup.py install`, easy_install, `%`/`.format()` as primary are to be avoided or minimised. Official beginner tooling: `python -m venv` + `python -m pip`. uv/ruff are not mentioned in the packaging pages that were read except uv as a build backend/package manager in pyproject guide; no official recommendation for uv as a beginner tool was found.

### Cited Findings
- Tutorial teaches `python -m venv`, activation, `python -m pip install/freeze/-r requirements.txt`, and names no other tools — [Tutorial: venv and pip](https://docs.python.org/3/tutorial/venv.html)
- Packaging guide: "pip is the recommended installer"; venv built-in; Pipenv and virtualenv mentioned; uv not mentioned; "Do not run any of the commands in this tutorial with sudo" — [Installing packages](https://packaging.python.org/en/latest/tutorials/installing-packages/)
- PyPA says it "purposefully does not make a blanket recommendation" for many tasks; tool page lists many tools, not uv or ruff; says "Do not use `python setup.py install` or `python setup.py develop`, which are deprecated" — [Tool recommendations](https://packaging.python.org/en/latest/guides/tool-recommendations/)
- `pyproject.toml` "is a configuration file used by packaging tools, as well as other tools such as linters, type checkers, etc."; `[build-system]` "strongly recommended"; tables `[project]`, `[dependency-groups]`, `[tool]`; uv-build listed as a build backend option and uv listed among package managers supporting extras — [Writing pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)
- Since 3.12 `venv` doesn't preinstall setuptools; `distutils` and `easy_install` unavailable by default — [What's New 3.12](https://docs.python.org/3/whatsnew/3.12.html)
- 2to3 removed in 3.13 — [What's New 3.13](https://docs.python.org/3/whatsnew/3.13.html)

### Inferences
- Official stance: no endorsement of uv found in pages read, and uv/ruff are third-party tools; present them as optional "later" tools. Ruff status in official docs: UNVERIFIED (not on pages read).
- `pyproject.toml` is the modern project-config file, but a first course only needs `requirements.txt`/venv; mention pyproject at the end.
- Python 2 idioms (print statement, xrange, raw_input), `import *`, bare `except`: no official page was fetched about these; they are teaching-judgement items, UNVERIFIED against a doc here (PEP 8 recommends avoiding wildcard imports and bare except, but PEP 8 was not fetched).

### Gaps
- PEP 8 not fetched, so wildcard-import and bare-except advice is not sourced.
- Whether packaging.python.org has a newer page recommending uv (e.g. a projects/uv guide): not found in pages read.

## Pyodide (in-browser Python) constraint

### Takeaway
Pyodide switched to a 314.x.y version scheme tracking Python 3.14; latest is 314.0.8 (2026-11-13). Its first 314 release shipped Python 3.14.2. So an in-browser runner supports 3.14 semantics, not 3.15.

### Cited Findings
- Changelog: 314.0.8 (Nov 13, 2026) latest; 314.0.0 (June 9, 2026) ships Python 3.14.2; 0.28.0 (July 4, 2025) shipped Python 3.13.2; versioning changed from 0.x.y to 314.x.y — [Pyodide changelog](https://pyodide.org/en/stable/project/changelog.html)
- Current docs header shows Pyodide 314.0.8 — [Pyodide packages page](https://pyodide.org/en/stable/usage/packages-in-pyodide.html)

### Inferences
- Syllabus code in the browser runner must work on 3.14 and should avoid 3.15-only syntax; free-threading/threads/multiprocessing are not meaningful there (Pyodide thread limits UNVERIFIED).

### Gaps
- Python patch version for 314.0.1-314.0.8 not stated in the changelog text retrieved.
- The app's own package.json / runner config was not checked (not examined in this task), so the version the app actually pins is unknown.
