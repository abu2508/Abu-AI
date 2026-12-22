# Skill demand data for junior and mid-level software engineers (2025-2026)

Legend: [USE] = developer self-report (what people use), [DEMAND] = job postings/hiring data, [2ND] = secondary summary (not verified against primary). Notes written December 2026. About 15 tool calls used; several key sources (Dice, Lightcast, foundit, Instahyre, TeamLease, NASSCOM, RedMonk, LinkedIn PDF) were not retrieved - see Gaps.

## 1. Most used / wanted languages, databases, cloud, tools and AI use (surveys, TIOBE, Octoverse, JetBrains)

### Takeaway
Developer surveys (self-reported use, not demand) show a stable core: JavaScript, HTML/CSS, SQL, Python, Bash, TypeScript, with PostgreSQL, Docker and AWS dominant. AI assistants are near-universal (84% use or plan to use) but trusted by only about a third.

### Cited Findings
- [USE] Stack Overflow 2025, all respondents, languages: JavaScript 66%, HTML/CSS 61.9%, SQL 58.6%, Python 57.9%, Bash/Shell 48.7%, TypeScript 43.6%, Java 29.4%, C# 27.8% — [SO 2025 Technology](https://survey.stackoverflow.co/2025/technology)
- [USE] SO 2025 professional developers: JavaScript 68.8%, HTML/CSS 63%, SQL 61.3%, Python 54.8%, Bash 48.8%, TypeScript 48.8%, C# 29.9%, Java 29.6% — [SO 2025 Technology](https://survey.stackoverflow.co/2025/technology)
- [USE] SO 2025 databases (professionals): PostgreSQL 58.2%, MySQL 39.6%, SQLite 36.9%, SQL Server 30.9%, Redis 30.7%, MongoDB 24.3% (all respondents: PostgreSQL 55.6%) — [SO 2025 Technology](https://survey.stackoverflow.co/2025/technology)
- [USE] SO 2025 cloud/tools (professionals): Docker 73.8%, npm 59.3%, AWS 45.9%, Pip 39.4%, Kubernetes 30.1%, Azure 27.2%, Google Cloud 24.3%. VS Code 75.9% (all). GitHub 81.1% (listed as collaboration tool; no separate Git-usage figure retrieved because the page was truncated) — [SO 2025 Technology](https://survey.stackoverflow.co/2025/technology)
- [USE] SO 2025 LLMs used for development (all): OpenAI GPT 81.4%, Claude Sonnet 42.8%, Gemini Flash 35.3% — [SO 2025 Technology](https://survey.stackoverflow.co/2025/technology)
- [USE] SO 2025 AI: 84% use or plan to use AI tools (76% prior year); 47.1% of all and 50.6% of professionals use daily; favorable sentiment 59.7% (was 70%+ in 2023/2024); trust accuracy 32.7% vs distrust 45.7% — [SO 2025 AI](https://survey.stackoverflow.co/2025/ai)
- [USE] SO 2025 top frustration: "almost right, but not quite" 66%; debugging AI code more time-consuming 45.2%; less confident in own problem-solving 20% — [SO 2025 AI](https://survey.stackoverflow.co/2025/ai)
- [USE] SO 2025 early-career (1-5 yrs) vs experienced (10+): daily AI use 55.5% vs 47.3%; distrust 43.2% vs 47.4% — [SO 2025 AI](https://survey.stackoverflow.co/2025/ai)
- [USE] SO 2025 assistants: ChatGPT 81.7%, GitHub Copilot 67.9%, Gemini 47.4%, Claude Code 40.8% (among respondents answering that question) — [SO 2025 AI](https://survey.stackoverflow.co/2025/ai)
- [USE] GitHub Octoverse 2025: TypeScript became the most used language on GitHub by contributor count (Aug 2025), overtaking Python and JavaScript, adding over 1M contributors in the year; GitHub ties it to type-safe scaffolding and AI tools — [GitHub Blog Octoverse 2025](https://github.blog/news-insights/octoverse/octoverse-a-new-developer-joins-github-every-second-as-ai-leads-typescript-to-1/)
- [USE] Octoverse 2025, India: over 5M new developers in the year (about 14% of new accounts), more than 21.9M total, second-largest after US; coverage conflicts on whether India or US leads contributions - treat "largest" claims cautiously — [Business World](https://www.businessworld.in/article/github-developer-count-in-india-crosses-21-9-mn-up-31-yoy-577531); GitHub blog above [2ND for the India figures]
- [USE] JetBrains State of Developer Ecosystem 2025: 24,534 respondents, 194 countries; about 85% use AI tools regularly (15% not); TypeScript, Rust, Go top "Language Promise Index"; PHP and Ruby described as in long-term decline; JetBrains admits user-base bias — [JetBrains blog](https://blog.jetbrains.com/research/2025/10/state-of-developer-ecosystem-2025/), [The Register](https://www.theregister.com/2025/10/21/massive_jetbrains_dev_survey) (85% figure via [Le Monde Informatique](https://www.lemondeinformatique.fr/actualites/lireamp-85-des-developpeurs-utilisent-regulierement-l-ia-98280.html) [2ND])
- [USE-ish, search-engine popularity, not demand] TIOBE Dec 2026: Python 22.49%, C 12.13%, Java 9.39%, C++ 8.04%, C# 2.99%, JavaScript 2.72%, R 2.08%, SQL 1.77%, Rust 1.69%, PHP 1.65%; Go at 13 — [TechRepublic Dec 2026](https://www.techrepublic.com/article/news-tiobe-december-2026-rust-php/) [figures via dev.co aggregator, 2ND]

### Inferences
- Core stack for hireability overlaps with survey leaders: JS/TS, Python, SQL, plus Postgres, Docker, one cloud (AWS most likely), Git/GitHub.
- Survey "use" figures overstate junior-relevant demand for niche items; they are what working developers touch, not what postings require.

### Gaps
- SO 2025 "most admired/wanted" and Git-specific usage numbers: page truncated in fetch.
- RedMonk ranking and JetBrains per-language percentages not retrieved.
- Octoverse primary page not fetched directly (search summaries only).

## 2. Job-posting analyses: most requested skills (demand)

### Takeaway
No source retrieved gives a clean top-15 skill list with percentages for junior/mid SWE roles. Available demand data: Python appears in about 35% of SWE postings in one third-party sample, no skill is in a majority, and AI mentions are rising fast.

### Cited Findings
- [DEMAND, 2ND/vendor] InterviewStack analysis of 48,207 Software Engineer postings (May 2026): Python the most-demanded skill at 34.8%; no individual skill in a majority of SWE postings; SQL above 80% only in Data Analyst postings — via search summary of [DEV Community post](https://dev.to/gnana_6392e836fd500a957dc/software-engineer-skills-companies-want-in-2026-48k-posting-analysis-2i61) (methodology not verified)
- [DEMAND] LinkedIn Economic Graph US software engineer talent landscape (Feb 2026): top skills in SWE postings include software development, Java, JavaScript, Python (list truncated in snippet) — [LinkedIn PDF](https://economicgraph.linkedin.com/content/dam/me/economicgraph/en-us/PDF/us-software-engineer-talent-landscape-2026.pdf) (redirected; not read in full)
- [DEMAND] Indeed Hiring Lab 2026: software development postings up about 15% from their low while overall postings fell 7%, yet still about 27.5% below pre-pandemic; 71% of the May 2025-May 2026 increase came from senior roles and 37% from AI-titled jobs; over 47% of software development postings mentioned AI by April 2026 — [Hiring Lab](https://www.hiringlab.org/2026/01/22/january-labor-market-update-jobs-mentioning-ai-are-growing-amid-broader-hiring-weakness) and [Hiring Lab p=20708](https://www.hiringlab.org/?p=20708) (via search summary; figures not individually verified on page)
- [DEMAND, 2ND] A Qarera analysis of 360,000+ postings (Dec 2025-Jun 2026) found AI the most requested hard skill; Dice reportedly said 75% of US tech openings required AI fluency in June, up 178% YoY — [DEV Community](https://dev.to/nitin_singh_44dfd28c4929f/we-counted-the-skills-in-360000-job-postings-ai-was-the-most-requested-hard-skill-1146) (vendor/blog, treat as weak; Dice claim unverified)
- [DEMAND, India] Naukri JobSpeak: AI/ML hiring +41% YoY (Jul 2025), +53% across sectors (Dec 2025), +40% in IT (Feb 2026) — [Naukri JobSpeak Feb 2026](https://www.naukri.com/blog/naukri-jobspeak-it-hiring-shows-meaningful-recovery-and-ai-momentum-continues-white-collar-market-posts-12-yoy-growth-in-february-2026/amp) (via search summary)

### Inferences
- Demand is fragmented: breadth across Python/Java/JS plus cloud matters more than any single tool. AI literacy is moving from differentiator to baseline expectation.
- Postings growth is skewed to senior and AI-titled roles, so juniors face more competition per opening.

### Gaps
- No verified top-15 with percentages from Dice, Lightcast, Burning Glass, or LinkedIn; no Docker/AWS/Git posting shares found.
- Backend vs full-stack vs data/AI role-level breakdowns not found.

## 3. Entry-level hiring changes and AI effect

### Takeaway
Early-career employment in AI-exposed jobs, software development included, has fallen markedly since late 2022 while older workers' employment held or grew. Authors present this as descriptive, not proven causal.

### Cited Findings
- Stanford Digital Economy Lab "Canaries in the Coal Mine" (Nov 2025 draft, ADP payroll data): 16% relative employment decline for ages 22-25 in AI-exposed occupations after firm controls; about 6% absolute decline since late 2022 vs 6-9% rise for older workers — [Stanford PDF](https://digitaleconomy.stanford.edu/app/uploads/2025/11/CanariesintheCoalMine_Nov25.pdf) (figures from search summary; PDF text could not be extracted)
- August 2026 update: gap widened to about 19% below baseline; authors say no widespread economy-wide displacement and results are descriptive — [Stanford news Aug 2026](https://digitaleconomy.stanford.edu/news/canariesaug26/)
- Software developers aged 22-25 employment index about 81.4 (down almost a fifth since Nov 2022) per a DataHub summary of ADP data — [DataHub](https://datahub.io/blog/junior-dev-hiring) [2ND]
- Indeed: software postings still about 27.5% below pre-pandemic; senior roles took 71% of recent growth — [Hiring Lab](https://www.hiringlab.org/?p=20708)
- SO 2025: early-career developers use AI daily more (55.5%) and distrust it less — [SO 2025 AI](https://survey.stackoverflow.co/2025/ai)

### Inferences
- What changed vs about 2020: baseline expectations now include working effectively with AI tools and the ability to verify/debug AI output (66% say AI is "almost right"), plus fundamentals to judge it. That "expected of juniors" claim is my synthesis, not a measured survey finding.

### Gaps
- No direct data found on 2020 vs 2026 junior job-requirements; new-grad hiring rates (e.g., NACE, Handshake) not retrieved.

## 4. Indian market (reported separately)

### Takeaway
Indian IT services fresher hiring collapsed from FY22 peak and moved to just-in-time hiring; Naukri shows overall fresher hiring growing but led by non-IT and AI/ML roles. No retrieved source gives the specific stack asked by TCS/Infosys/GCCs.

### Cited Findings
- [DEMAND] Fresher hiring in India's IT sector fell from about 600,000 (FY22 peak) to about 120,000 (FY25), -80%, per Xpheno; shift from bench-building to demand-linked hiring; AI expected to hit entry-level testing, support and basic programming first — [Business Today, Mar 2026](https://www.businesstoday.in/technology/story/indian-its-fresher-hiring-slump-signals-structural-shift-not-just-slowdown-521374-2026-03-21)
- Infosys held its 20,000 fresher target (18,000 onboarded at the time); Wipro cut guidance to 7,500-8,000 from 10,000; over 200 Wipro recruits faced deferred onboarding — [Business Today](https://www.businesstoday.in/technology/story/indian-its-fresher-hiring-slump-signals-structural-shift-not-just-slowdown-521374-2026-03-21)
- Top-5 IT firms' combined headcount fell by roughly 7,000 in FY26 (estimates 6,981-7,389) vs +12,718 net adds in FY25; HCLTech onboarded 7,180 freshers in H1, Wipro 5,900 — [IANS Live](https://ianslive.in/top-it-firms-hiring-turns-negative-as-headcount-falls-over-7000-in-fy26--20260425104000) [2ND, search summary]
- [DEMAND] Naukri JobSpeak: IT hiring +5% YoY Jun 2025, -15% Oct 2025 (festive), +6% Feb 2026 with IT fresher hiring +8%; overall fresher (0-3 yrs) hiring +17% YoY Feb 2026, +18% Dec 2025; Hospitality and Insurance +56% fresher roles in Dec 2025 — [Naukri Dec 2025](https://www.naukri.com/blog/naukri-jobspeak-white-collar-hiring-ends-2025-with-13-growth-in-december-making-oct-dec-the-years-strongest-quarter/), [Naukri Feb 2026](https://www.naukri.com/blog/naukri-jobspeak-it-hiring-shows-meaningful-recovery-and-ai-momentum-continues-white-collar-market-posts-12-yoy-growth-in-february-2026/amp) (via search summary)
- Xpheno's Karanth: firms prioritise freshers with "future-ready skillsets"; Accenture CEO says freshers remain important for AI-tool comfort — [Business Today](https://www.businesstoday.in/technology/story/indian-its-fresher-hiring-slump-signals-structural-shift-not-just-slowdown-521374-2026-03-21)

### Inferences
- Services-company entry is now scarcer and slower (deferred joinings); GCC/product routes likely more selective. Common Java/Spring, Python, React, SQL, cloud stack is widely assumed but I found no cited source for it.

### Gaps
- No data retrieved on GCC hiring, product/startup fresher asks, 2-4 year skills, NASSCOM, foundit, Instahyre, Hirist, TeamLease Digital.
- Naukri monthly skill rankings (top skills with percentages) not found.

## 5. Foundational vs trend-driven; required vs nice to have

### Takeaway
Sources retrieved support only indirect conclusions; no hiring-survey source ranks DSA, Git, testing or communication. The split below is partly my synthesis and labelled as such.

### Cited Findings
- Survey shares show durable fundamentals (SQL 61.3%, Bash 48.8%, Docker 73.8%, JS/Python as top languages among professionals) — [SO 2025 Technology](https://survey.stackoverflow.co/2025/technology)
- Debugging/verification burden of AI code (45.2% say more time-consuming; 66% "almost right") — [SO 2025 AI](https://survey.stackoverflow.co/2025/ai)
- Trend-driven signals: TypeScript #1 on GitHub; AI/ML postings +40-53% (Naukri); AI mentioned in 47%+ of software postings (Indeed) — sources above.

### Inferences (my synthesis, not cited data)
- Required to get hired: one mainstream language (Python/Java/JS-TS), SQL, Git, data structures/algorithms (for screening), HTTP/REST APIs, debugging, basic testing, reading code, communication.
- Strong differentiators/likely expected by 2-4 yrs: Docker, one cloud (AWS), Postgres/ORM, CI/CD, system-design basics, effective and critical use of AI assistants.
- Nice to have/trend-driven: specific frameworks (Spring, React, FastAPI), Kubernetes (30.1% pro use), LangChain/RAG, Rust/Go.

### Gaps
- No primary hiring-manager survey (e.g., on DSA or testing weight) retrieved; this section needs validation before being presented as fact.
