# Technologies beyond Python expected of entry-to-mid level software engineers (as of Dec 2026)

Evidence note: I made about 15 tool calls. Primary sources were reachable for the Stack Overflow 2025 survey, roadmap.sh (thin text only), the CS2023 site, the Amazon SDE II prep page, GitHub docs, the AWS free tier and SQLite WASM. Several primary pages blocked or returned little (SWEBOK topics page 403, Careers360 403, SO "admired" section missing from the fetch). Where I had no source, I put the item in Gaps or marked it as inference.

## 1. What do formal curricula, roadmaps and big-company ladders say about the core?

### Takeaway
The formal and community sources agree on a broad core: one general-purpose language, relational data, Git, APIs, auth, networking, OS and systems basics, security, testing and software-engineering practice. None of them rank tools such as Go, Rust or React as core. Big-company ladders are published only as third-party summaries and describe scope and independence rather than named technologies.

### Cited Findings
- CS2023 (ACM/IEEE-CS/AAAI) lists 17 knowledge areas. These include Data Management, Networking and Communication, Operating Systems, Parallel and Distributed Computing, Security, Software Development Fundamentals, Software Engineering and Systems Fundamentals. [csed.acm.org knowledge areas](https://csed.acm.org/knowledge-areas/)
- The CS2023 report was endorsed by ACM (18 Jan 2024), IEEE-CS (22 Jan 2024) and AAAI (22 Feb 2024). [csed.acm.org](https://csed.acm.org/)
- I could not retrieve CS2023 core-hours figures. The fetched page does not include them.
- SWEBOK V4.0 has 18 Knowledge Areas plus a new Appendix on Standards. The IEEE site says it is now identified as v4.0a, with minor revisions on 25 Sept 2025. [Search result summary of computer.org SWEBOK](https://www.computer.org/swebok); topics page: [computer.org topics](https://computer.org/education/bodies-of-knowledge/software-engineering/topics)
- Wikipedia lists the 18 areas starting with requirements, architecture and design. One IEEE Blended Learning page claims three new KAs (Software Architecture, Software Engineering Operations, Software Security). That claim did not match the other sources, so treat it as unverified. [Wikipedia](https://en.wikipedia.org/wiki/Software_Engineering_Body_of_Knowledge)
- roadmap.sh backend (page text only): pick a backend language (Python, Java, Ruby, PHP, JavaScript/Node, .NET named), learn the package manager, a relational database such as PostgreSQL with CRUD, optionally a web framework, build a RESTful API, add simple authentication and authorization, learn Git and GitHub, and build many projects. It recommends no single language. [roadmap.sh/backend](https://roadmap.sh/backend)
- roadmap.sh DevOps (page text only): scripting in Python or JavaScript, Ansible, Terraform, Docker and Kubernetes, AWS, CI/CD (Jenkins named), Git, and monitoring/logging/alerting. [roadmap.sh/devops](https://roadmap.sh/devops)
- roadmap.sh AI Engineer: defines the role as applying pre-trained models and existing AI tools, not building models. The page text I got has no roadmap steps or prerequisites. [roadmap.sh/ai-engineer](https://roadmap.sh/ai-engineer)
- Amazon's own SDE II interview-prep page says candidates should write syntactically correct code (not pseudo code) that is "scalable, robust, and well-tested", check edge cases and bad input, design practical, reliable and scalable systems, and show the Leadership Principles with STAR examples. [Amazon SDE II prep](https://atoz.amazon/en-us/jobs/hiring-process/interview-prep/software-development-engineer-ii)
- Google ladder (opinion/third-party, not official). The article says it is based on Reddit and Dev.to discussion. L3 is learning, delivering well-scoped tasks and becoming independent in familiar problem spaces. L4 leads complex projects start to finish, makes decisions under ambiguity and communicates across teams. [ShiftMag](https://shiftmag.dev/google-career-ladder-explained-for-engineers-10368/). A search summary also notes that no official Google document describes L3, and that sources conflict on titles (SWE II vs I). [Search results](https://shiftmag.dev/google-career-ladder-explained-for-engineers-10368/)
- Amazon levels (third-party): SDE I is internally L4 and SDE II is L5. Sources conflict on experience bands (0-2 or 0-3 years for SDE I; 2-5 for SDE II) and on typical promotion time (about 18 months to 2 years in one source). [Levels.fyi Amazon leveling](https://www.levels.fyi/blog/amazon-leveling-progress.html)
- The open-source Engineering Ladders framework (jorgef) scores Technology, System, People, Process and Influence over levels 1-7, with Senior from level 4. It is a generic framework, not tied to a company. [GitHub](https://github.com/jorgef/engineeringladders)

### Inferences
- Ladders at every company I could see separate levels by scope and independence (guided small tasks, then owned features and design), not by language or tool lists. Tool depth is therefore set by the team's stack.
- Both curricula and roadmaps put data, networking, security, OS and testing in the core. This supports treating SQL, HTTP/networking, Git, security basics and testing as language-independent core.

### Gaps
- I did not retrieve Microsoft's published level ladder. Microsoft has no official public ladder that I could find in this pass.
- I could not read the CS2023 Software Development Fundamentals and Software Engineering competency details, or the full SWEBOK v4 KA names. The topics page returned 403.
- roadmap.sh's graphic text (node-level topics such as caching, queues, CI/CD) was not in the fetched text. For the backend roadmap I could not confirm those topics from the fetch.
- GitLab, Dropbox, Sourcegraph and Rent the Runway ladders: my Sourcegraph URL 404'd and I did not retry. No data for those.

## 2. Per-technology depth: junior vs mid, and strength of evidence

### Takeaway
Only usage and market figures are cited here. The junior vs mid depth bands below are my synthesis from the curricula, roadmaps and ladder wording above, not a surveyed standard. No hiring survey or bootcamp outcome report with per-technology depth expectations was found in this pass.

### Cited Findings
- Stack Overflow 2025, all respondents: JavaScript 66%, SQL 58.6%, Python 57.9%, TypeScript 43.6%, Java 29.4%, C# 27.8%, C++ 23.5%, Go 16.4%, Rust 14.8%; Docker 71.1%, AWS 43.3%, Azure 26.3%, PostgreSQL 55.6%. [SO 2025 Technology](https://survey.stackoverflow.co/2025/technology)
- SO 2025, professional developers: JavaScript 68.8%, SQL 61.3%, Python 54.8%, Bash/Shell 48.8%, TypeScript 48.8%, C# 29.9%, Java 29.6%, C++ 21.8%, C 19.1%, Go 17.4%, Rust 14.5%. Learning-to-code respondents differ: Python 71.8%, Java 40.8%, C 48%, C++ 44.6%. [SO 2025](https://survey.stackoverflow.co/2025/technology#2-programming-scripting-and-markup-languages)
- SO 2025 cloud, professional developers: AWS 45.9%, Azure 27.2%, Google Cloud 24.3%. [SO 2025](https://survey.stackoverflow.co/2025/technology#2-programming-scripting-and-markup-languages)
- SO 2025 web frameworks, professional developers: Node.js 49.1%, React 46.9%, ASP.NET Core 21.3%, Spring Boot 15.6%. [SO 2025](https://survey.stackoverflow.co/2025/technology#2-programming-scripting-and-markup-languages)
- Amazon SDE II prep stresses tested, robust code and scalable system design, which is the closest primary evidence of mid-level depth in testing and system design. [Amazon](https://atoz.amazon/en-us/jobs/hiring-process/interview-prep/software-development-engineer-ii)

### Inferences (my synthesis; label as opinion, not sourced depth standards)
| Area | Junior (first job) | Mid | Evidence strength |
|---|---|---|---|
| SQL / relational DBs | Joins, aggregates, GROUP BY, CRUD, primary/foreign keys, basic normalisation | Indexing and reading query plans, transactions and isolation, schema design, migrations | Strong on prevalence (SO: 58.6% overall, 61.3% pro; PostgreSQL 55.6%); roadmap.sh backend names relational DB; CS2023 has a Data Management KA. Depth split is inference. |
| Git and pull-request flow | Branch, commit, rebase/merge basics, open and respond to PRs | Resolve conflicts, review others' PRs, release flow | Roadmap names Git/GitHub; depth is inference. |
| Shell / Linux CLI | Navigate, grep, pipes, permissions, run scripts | Debug servers, write bash scripts, processes and logs | Bash/Shell 48.8% among pros (SO 2025); CS2023 has an OS KA. |
| JavaScript / TypeScript, React | Needed for web or full-stack roles; JS fundamentals, async, basic React | TypeScript, state management, performance, testing | Strong on usage (JS 66%, TS 43.6%, React 46.9% among pros). Whether it is "required" depends on role. |
| HTTP / REST / JSON | Build and call a REST API, status codes, JSON | API design, versioning, pagination, idempotency; GraphQL if the team uses it | Roadmap backend names REST API. GraphQL evidence not found. |
| Auth basics | Hashing, sessions vs tokens, what JWT/OAuth are | Implement OAuth/OIDC flows correctly, authorization models | Roadmap backend names simple authentication. Depth is inference. |
| Testing | Write unit tests | Integration tests, mocks, test design, CI gating | Amazon SDE II prep ("well-tested code"); CS2023 SE KA. |
| Docker / containers | Run and write a Dockerfile | Compose, image hygiene, deploy | Docker is 71.1% among all respondents (SO 2025); roadmap DevOps names it. |
| Cloud (compute, storage, IAM) | Know one provider's core services conceptually | Deploy and operate a service, IAM policies | AWS leads (45.9% pros), then Azure (27.2%), GCP (24.3%). |
| CI/CD | Understand what a pipeline does, read GitHub Actions YAML | Author and maintain pipelines | Roadmap DevOps names CI/CD (Jenkins). Actions-specific evidence not found. |
| System design | Vocabulary (cache, queue, load balancer) | Design a component and justify trade-offs; CAP-level ideas | Amazon SDE II page requires scalable design; CS2023 PDC KA. |
| Security (OWASP Top 10) | Injection, XSS, secrets handling | Threat-model a feature, secure code review | CS2023 has a Security KA; I did not retrieve the OWASP page, so the specific list is not sourced here. |
| Observability | Read logs | Metrics, alerts, tracing | Roadmap DevOps names monitoring/logging/alerting. |
| Networking | TCP/IP, DNS, HTTP basics | Debug latency, TLS, proxies | CS2023 Networking and Communication KA. |
| Concurrency / async | Async/await, threads vs processes, race conditions | Locking, queues, backpressure | CS2023 Parallel and Distributed Computing KA. |
| C/C++, Rust | Not a must for a typical backend or web first job | Role-specific (systems, embedded, performance) | Usage: C++ 21.8% and C 19.1% among pros; Rust 14.5%. Learners over-index on C/C++/Java vs pros (C 48% vs 19.1%). |

### Gaps
- No hiring-survey, job-posting-requirement or bootcamp-outcome source gave per-technology depth at junior vs mid. The table is inference.
- OWASP Top 10 official list and GraphQL, JWT/OAuth and GitHub Actions job-demand data were not fetched.

## 3. Must-have for a first job vs learn on the job

### Takeaway
Based on the sources I could read: the broadly shared, language-independent items (one language well, SQL, Git, basic HTTP/API, testing) are the best-supported "must have". Cloud, containers, CI/CD, observability and system design appear in roadmaps and big-company interview material but I found no data proving employers require them at entry level. Treat them as "learn early / on the job".

### Cited Findings
- Indian tech hiring: a Careers360 headline says entry-level job roles slipped to 4.3% in 2026 and data engineering share nearly doubled. I could not open the article (403), so I rely on the headline only. [Careers360](https://news.careers360.com/tech-hiring-india-2026-entry-senior-level-jobs-data-engineering-share-doubles-freshers-experienced-linkedin-naukri-job-posting)
- Indeed reported that software development job postings in India fell 12.3% over the previous three months (via a search snippet; period and date not verified). [People Matters](https://www.peoplematters.in/news/recruiting-and-onboarding/software-job-postings-fall-123percent-as-ai-reshapes-tech-hiring-in-india-indeed-50486)
- The Google L3 summary says expectations are not always clearly communicated and managers sometimes treat L3s as L4s (forum posts, low reliability). [Search results](https://shiftmag.dev/google-career-ladder-explained-for-engineers-10368/)

### Inferences
- My proposed split (opinion): Must-have at hire = one language well, data structures, SQL, Git, REST/JSON basics, unit testing, shell basics. Learn on the job = cloud IAM details, CI/CD authoring, observability tooling, system design depth, GraphQL, Kubernetes. This is a synthesis, not a measured finding.
- A tight junior market (per the headlines above) raises the bar for demonstrable projects. This is a hypothesis.

### Gaps
- No hiring survey (for example the NACE or Stack Overflow hiring data) or bootcamp outcome report was found that ranks skills for first jobs.

## 4. Best second backend language (Java vs TypeScript vs Go vs C#), India and global

### Takeaway
No single source settles it. Global usage data favour TypeScript/JavaScript and (separately) Java/C# for enterprise; Go is smaller but present. The tentative pick below is my judgement and needs the caveats attached.

### Cited Findings
- SO 2025 among pros: TypeScript 48.8% (all respondents 43.6%), Java 29.6%, C# 29.9%, Go 17.4%. Node.js 49.1% beats ASP.NET Core 21.3% and Spring Boot 15.6% among web frameworks. [SO 2025](https://survey.stackoverflow.co/2025/technology#2-programming-scripting-and-markup-languages)
- Learners favour Java (40.8%) far more than pros use it (29.6%), which suggests Java is the common course language. [SO 2025](https://survey.stackoverflow.co/2025/technology#2-programming-scripting-and-markup-languages)
- India (job-board snippets, not a systematic count): Java appears often in enterprise and fintech backend postings (Spring Boot and microservices, 4-10 years' experience in one example), Node.js often appears alongside Python, and Go appears in cloud-native roles. One low-authority aggregator claims Python is the most-requested skill at about 28.2% of tech postings. [Search results](https://bestjobsearchapps.com/articles/en/top-programming-languages-for-india-tech-jobs-on-naukricom-linkedin-founditin-2026-demand-data-for-us-job-seekers)

### Inferences (opinion)
- For someone who knows Python and wants the widest entry market, TypeScript (with Node.js) is best supported by global usage; Java (Spring Boot) is the stronger bet for enterprise, banks and IT-services hiring in India (inference from snippets, not counted). Go and Rust are better as a later third language. C# is strong in Microsoft-centric enterprises.
- A fair caveat: if the goal is full-stack roles, TypeScript also covers the front end, which is why I lean to it. If the goal is large Indian IT or banking employers, Java may win.

### Gaps
- No per-language Naukri/LinkedIn posting counts by city; no 2026-dated India language-demand dataset from a primary source. Stack Overflow "admired/desired" data was not available in my fetch.

## 5. Free practice on a phone or low-end laptop (verified items only)

### Takeaway
Only three free options were verified in this pass: SQLite in the browser, GitHub Actions on public repos, and the AWS free plan. Others are unverified.

### Cited Findings
- SQLite publishes an official WebAssembly build with JavaScript APIs that runs in WASM-capable browsers (also on npm), so SQL can be practised in a browser. [SQLite WASM docs](https://www.sqlite.org/wasm/doc/trunk/index.md)
- GitHub Actions: standard GitHub-hosted runners are free for public repos. The Free plan on private repos includes $12 of compute per month (about 2,000 Linux minutes at $0.006/min, by my calculation from the page). [GitHub Docs](https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions)
- AWS Free Tier: up to $200 in credits for new accounts ($100 on sign-up plus up to $100 for exploring services). The free-plan account closes after 6 months or when credits run out, with no charge unless upgraded. More than 30 services are "always free" within limits. [AWS Free](https://aws.amazon.com/free/)

### Inferences
- Because the AWS free plan ends after 6 months, it is not a long-term practice base. Public-repo GitHub Actions is the more durable free CI practice.

### Gaps
- Not verified: phone-friendly coding sandboxes, free Docker/Linux sandboxes (for example browser-based terminals), free GCP or Azure tiers, free Postgres hosting. I did not fetch these.
