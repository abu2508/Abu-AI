# Python industry usage and junior expectations (research as of Dec 2026)

Evidence key: [P] primary survey/official doc fetched; [S] secondary summary/blog; [G] interview-guide consensus. Usage surveys measure what developers use, NOT hiring demand.

## 1. JetBrains/PSF Python Developers Survey

### Takeaway
The most complete fetched data is the 2024 survey (published 2025). Web dev is the top primary use; pytest dominates testing; FastAPI overtook Django/Flask in usage; venv+pip are still the default, uv is rising fast. A 2026 edition (collected Jan-Apr 2026, 15,000+ responses) exists but its page rendered few numbers.

### Cited Findings
- 2024 survey, main use of Python: web dev 23% (21% in 2023), machine learning 13%, data analysis 10%, academic research 8%, education 8%, data engineering 7%, DevOps/sysadmin/automation 6% — [JetBrains 2024 survey](https://lp.jetbrains.com/python-developers-survey-2024/) [P]
- Frameworks/libs 2024 (2023): FastAPI 38% (29%), Django 35% (33%), Flask 34% (33%), Requests 33% (30%), asyncio 23%, Django REST Framework 20%, Streamlit 12%; "none" 19% — same source [P]
- Testing: pytest 53%, unittest 23%, mock 11%, doctest 6%, tox 5%, Hypothesis 4%, none 36% — same source [P]
- Environments: venv 62% (55% in 2023), virtualenv 25%, Conda 19%, Poetry 18%, uv 11% (first year), Pipenv 8%. Dependency mgmt: pip 74%, Poetry 20%, Conda 18%, uv 12%. Files: requirements.txt 59%, pyproject.toml 36%, setup.py 16% — same source [P]
- Editors (main): VS Code 48%, PyCharm 25%, Neovim 4%, Jupyter 4%, Vim 3% — same source [P]
- Versions: 3.12 35% (most used), 3.11 21%, 3.13 15%, 3.10 15%, 3.9 6%; Python 2 still 4% — same source [P]
- 2026 edition (9th): collected Jan-Apr 2026, 15,000+ responses, 180+ countries — [JetBrains 2026 answers](https://www.jetbrains.com/lp/python-developers-survey-2026/answers/) [P]
- 2026 edition fragments: uv used by 39% for environments; type checkers Mypy 22%, IDE built-in 19%, Pyright 13%, ty 11%; Python-only developers 23% (15% in 2024); 20% use no AI tools; ChatGPT, Copilot, Claude Code main AI tools; cloud for web apps AWS 26%, GCP 17%, Azure 12% — [JetBrains 2026 survey page](https://www.jetbrains.com/lp/python-developers-survey-2026/) [P, page truncated, many values failed to render]
- Secondary: FastAPI 38% / Django 35% / Flask 34%, uv ~11% — [The Register](https://www.theregister.com/software/2025/08/19/python-usage-growing-while-foundation-struggles-for-funds/937983) [S]

### Inferences
- Junior minimum stack = venv+pip, pytest, one web framework (Django or Flask or FastAPI), Requests. uv is worth teaching as the modern default tool given the jump 11% -> 39% (different survey years, different question wording; treat as directional).
- The 36% "no testing framework" shows testing is a differentiator, not universal.

### Gaps
- Type hint adoption percentage: not on fetched pages. 2025-edition (blog) pages returned 403 (blog.jetbrains.com/pycharm). Years-of-experience split (a Japanese news summary claims about half have 2 years or less, unfetched) not verified. 2026 framework/testing/version numbers not rendered.

## 2. Stack Overflow Developer Survey 2025

### Takeaway
Python used by 57.9% of all respondents (+7 pts vs 2024), 54.8% of professionals. FastAPI grew 5 pts; Docker had the largest gain (+17 pts).

### Cited Findings
- Python 57.9% all / 54.8% professional — [SO 2025 Technology](https://survey.stackoverflow.co/2025/technology) [P]
- FastAPI 14.8% all / 15.1% pro; Flask 14.4% / 13.2%; Django 12.6% / 11.7%; FastAPI +5 pts YoY — same [P]
- Docker 71.1% / 73.8% (+17 pts YoY, biggest gain); SQL 58.6% / 61.3%; PostgreSQL 55.6% / 58.2%; AWS 43.3% / 45.9% — same [P] (these are all-language usage, not Python-only)

### Inferences
- Docker, SQL/PostgreSQL, AWS are broad-industry baselines that Python juniors will meet; Docker basics are a sensible add-on.

### Gaps
- NumPy and pandas percentages not on the fetched section; blog summaries gave none. Per-framework 2024 values not retrieved.

## 3. Job-posting analyses (hiring demand)

### Takeaway
Weak, mixed-quality evidence. Python and SQL are the most requested; Django/AWS/Docker moderately supported; FastAPI and India-specific numbers not found.

### Cited Findings
- Search summary of an analysis of 800,000+ US tech postings (Jan 2025-Mar 2026): Python in 46%, SQL 45% of listings — surfaced via web search only, original not opened; low confidence [S] (see [Dice Python skills](https://www.dice.com/career-advice/python-developer-skills-what-you-need-to-know) for related Dice material)
- 2024 study of ~24,000 US listings: Python and SQL most frequent — [WashU McKelvey](https://mckelveyconnect.washu.edu/blog/2024/09/24/these-are-the-top-tech-skills-employers-want-the-most-according-to-a-new-examination-of-24000-job-listings/) [S, 2024]
- Jobscan: Django 28% among Python developer hard skills (resume/JD matching, not posting counts; vendor) — [Jobscan](https://www.jobscan.co/skills/python-developer) [S, vendor]
- Docker/Airflow paired with Python in pipeline/DevOps jobs — [Plain English analysis of 1000 posts](https://python.plainenglish.io/analyzing-1000-job-posts-to-discover-what-python-skills-are-actually-in-demand-7cc06f8ae535) [S, blog]
- India: Indeed India fresher listings mention Python with Django/Flask, APIs, data processing; Naukri guide says database knowledge (PostgreSQL/MySQL) fundamental and claims Python is top-3 in demand with no cited data — [Naukri campus guide](https://www.naukri.com/campus/career-guidance/?p=9079) [S, marketing]; [Indeed India](https://in.indeed.com/Python-Developer-Fresher-jobs) [anecdotal listings]

### Inferences
- Learn SQL alongside Python; Django/Flask appear more in fresher postings than FastAPI even though FastAPI leads in developer usage (usage vs hiring divergence; based on thin search sampling).

### Gaps
- No rigorous 2025-26 posting counts for FastAPI, pytest, Git, REST in Python roles; no quantified India data (Naukri/Lightcast not accessible).

## 4. Typical junior Python interview topics (guide consensus, NOT measured frequency)

### Takeaway
Guides converge on: mutability and data types, list vs tuple, *args/**kwargs, shallow vs deep copy, decorators, generators/iterators, comprehensions, scope (LEGB), OOP basics, exceptions, GIL.

### Cited Findings
- Toptal's 30+ visible topics include: built-in types and mutability, *args/**kwargs, lambdas, LEGB scope, docstrings, closures/late binding, mutable default arguments, shared references in nested lists, shallow vs deep copy, list/dict comprehensions, generators vs list comprehensions, iterables vs iterators, modules vs packages, decorators, context managers, inheritance/MRO — [Toptal](https://www.toptal.com/developers/python/interview-questions) [G]
- factohr (fresher-oriented, 64 Qs, 2026 update): list vs tuple, __init__, decorators, GIL, is vs ==, lambdas, memory management, *args/**kwargs, generators, mutable vs immutable, type hints, Timsort, try/except, shallow vs deep copy, pip, pickling, unit tests, multiprocessing vs multithreading, OOP (static/class/instance methods). It does NOT cover mutable default arguments and does not mention free-threading — [factohr](https://factohr.com/python-interview-questions-answers/) [G]
- Search summary of other guides (upGrad, Masai, GoLinuxCloud): mutable default as "classic trap" (default evaluated once at def time; fix with None); decorators with functools.wraps; iterator protocol __iter__/__next__ — [Masai School](https://www.masaischool.com/resources/python-interview-questions) [G]
- GIL status: free-threaded build officially supported (still optional) from Python 3.14 via PEP 779; GIL build remains default; phase III (default) undecided — [PEP 779](https://peps.python.org/pep-0779/), [Python 3.14.0 release](https://python.org/downloads/release/python-3140) [P]. PEP 779 performance criteria summarized as up to ~15% slower / 20% more memory (second-hand, [atmarkit](https://atmarkit.itmedia.co.jp/ait/articles/2510/09/news014.html)) [S]

### Inferences
- Rough guide-consensus ranking (appears in most guides read): mutable vs immutable/list vs tuple; *args/**kwargs; decorators; generators/iterators; shallow vs deep copy; is vs ==; comprehensions; GIL; exceptions; context managers; mutable default args (in Toptal, absent from factohr). Only 2 guides read in full, so ranking is indicative.
- Answer on GIL should be: still default in CPython; threads do not speed CPU-bound code; use multiprocessing/async; free-threaded 3.14 build is optional.

### Gaps
- Real Python, GeeksforGeeks, InterviewBit not opened; no measured frequency data exists.

## 5. "Good Python" at junior level

### Takeaway
Expect PEP 8 style, docstrings, basic type hints, pytest tests, a formatter/linter, venvs, pyproject.toml. Evidence below is tooling docs and survey data; PEP 8/PEP 484/pytest/packaging.python.org pages were not fetched this session.

### Cited Findings
- Ruff can replace Flake8, isort, and Black; its formatter is a drop-in Black replacement (>99.9% lines identical on Black-formatted Django/Zulip) — [Ruff FAQ](https://docs.astral.sh/ruff/faq/) [P]
- pytest 53% vs unittest 23% (2024) — JetBrains 2024 survey above [P]
- pyproject.toml 36% vs requirements.txt 59% (2024); venv 62% — same [P]
- Type checking in 2026 survey: Mypy 22%, Pyright 13%, ty 11% — JetBrains 2026 page above [P, partial]
- Reference standards (not fetched, from knowledge; verify): [PEP 8](https://peps.python.org/pep-0008/), [PEP 484](https://peps.python.org/pep-0484/), [pytest docs](https://docs.pytest.org/), [Python Packaging User Guide](https://packaging.python.org/)

### Inferences
- Reasonable junior bar: run ruff (lint+format), annotate function signatures, write pytest tests with fixtures/parametrize, use logging not print, pyproject.toml project layout, uv or venv+pip. Logging/project layout claims are not backed by a fetched source.

### Gaps
- No survey figure for type-hint adoption or logging; no hiring evidence that ruff/uv are expected (adoption evidence only).

## 6. Data/AI-adjacent Python

### Takeaway
Little hard evidence fetched; supportable points are that ML (13%) and data analysis (10%) + data engineering (7%) together are ~30% of primary use, and Requests (33%) is a top library.

### Cited Findings
- ML 13%, data analysis 10%, data engineering 7%; Requests 33%; Streamlit 12%; Jupyter 4% main / 21% additional editor — [JetBrains 2024](https://lp.jetbrains.com/python-developers-survey-2024/) [P]
- 2026: ChatGPT, GitHub Copilot, Claude Code are main AI tools used by Python developers; 20% use none — [JetBrains 2026](https://www.jetbrains.com/lp/python-developers-survey-2026/) [P]
- Pydantic named for data validation in 2026 survey (percentage not rendered) — same [P]

### Inferences
- Juniors in data/AI roles: NumPy/pandas basics, Jupyter, requests + JSON handling, calling an LLM HTTP/SDK API, Pydantic validation are plausible expectations; deep ML (training, PyTorch internals), async at scale, MLOps can wait. These are inferences, not measured.

### Gaps
- No fetched source on NumPy/pandas adoption (SO 2025 section lacked them) or on LLM-API skills in junior postings.
