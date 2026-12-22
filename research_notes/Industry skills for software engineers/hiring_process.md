# How employers test software engineering skills in hiring (junior/mid, 2025-2026, incl. India and AI effects)

Evidence-quality legend: [DATA] = survey/study with stated sample; [VENDOR] = vendor report/marketing, self-interested; [OFFICIAL] = company's own page; [SECONDARY] = blog/news paraphrase; [ANECDOTE] = forum/Glassdoor/Blind. I could not open several paywalled sources (Pragmatic Engineer issues) and one official TCS page (HTTP 403).

## Coding interviews (DSA): how common, difficulty, topics, criticism

### Takeaway
Algorithmic/DSA questions remain the default at big tech and in Indian campus/product screens; AI has not removed them at FAANG so far. Topic-frequency claims (arrays/strings/hash maps first) are consistent across guides but I found no rigorous company-tagged frequency dataset. Criticism is well documented: developers find DSA tests unrepresentative, and a small RCT links public whiteboarding to higher stress.

### Cited Findings
- CoderPad survey (~650 participants, developers plus recruiters/hiring managers) [VENDOR/DATA]: recruiters say live coding interviews 60% (developers 43%) reflect on-the-job ability; among recruiter-reported live-coding content, algorithmic questions 43%, real-world scenario simulations 38%, system design 38%, pair programming 30%, code review tasks 21%, debugging exercises 19%. Formats listed: technical discussion 56% (devs)/60% (recruiters); take-homes/work samples 33% (devs)/12% (recruiters). — [CoderPad State of Tech Hiring 2026](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/)
- interviewing.io survey of 67 interviewers/users, mostly FAANG [VENDOR/DATA, small sample]: 0 of 52 FAANG respondents said their company had moved away from algorithmic questions; 58% of FAANG interviewers changed which algorithmic questions they ask (variants, less common problems); only 21% deliberately made them harder; over half expect algorithmic interviews to be less prominent in 2-5 years, about 20% think they never go away. — [interviewing.io](https://interviewing.io/blog/how-is-ai-changing-interview-processes-not-much-and-a-whole-lot)
- HackerRank 2025 Developer Skills Report (survey of 13,372 developers, 102 countries, per press coverage) [VENDOR]: 78% of developers say assessments don't align with real-world tasks; 56% find algorithm-based questions irrelevant to their jobs; 62% feel forced to overprepare on algorithm-heavy assessments; 66% prefer evaluation on real-world skills; 96% say problem-solving should matter more than memorization. — [HackerRank report page](https://www.hackerrank.com/reports/developer-skills-report-2025); sample size from [press summary via search; HackerRank site](https://www.hackerrank.com/reports/developer-skills-report-2025)
- Behroozi et al. randomized trial with 48 CS students: stress and cognitive load were significantly higher in traditional public whiteboard interviews than in private ones; authors caution small sample. — [NCSU news](https://news.ncsu.edu/?p=509799); [Help Net Security](https://helpnetsecurity.com/?p=151819)
- Behroozi et al. "Hiring is Broken" (qualitative analysis of Hacker News threads): posters report technical interviews cause unnecessary anxiety and require learning arbitrary, implicit norms; paper proposes more collaborative problem-solving formats. — [paper PDF](https://web.eecs.umich.edu/~weimerw/2022-481W/readings/hiring-is-broken.pdf)
- Topics: guides consistently name arrays, strings, hash tables first (two-pointer and sliding-window patterns on arrays/strings; frequency-counting and prefix-sum hashing), then trees, graphs, DP, linked lists, sorting, recursion. One LeetCode write-up says arrays and strings are the highest-tagged topics on the platform. [SECONDARY, no company-tagged data] — [DEV Community](https://dev.to/rac/algorithms-for-coding-interviews-what-to-focus-on-2iod); [Educative hashing patterns](https://www.educative.io/courses/data-structures-for-coding-interviews/common-hashing-patterns)

### Inferences
- Practising arrays/strings/hash maps/two pointers/sliding window first, then trees, BFS/DFS graphs, and basic DP is a reasonable ordering for a junior, but this ordering rests on convention across prep guides, not measured frequency.
- Difficulty "LeetCode easy/medium" for junior is the common assumption; I did not find a primary source quantifying difficulty distribution for junior loops.

### Gaps
- No rigorous frequency-by-topic or difficulty distribution (Levels.fyi, interviewing.io, Karat, Triplebyte/Hired data not retrieved). The "10 topics cover 90% of questions" claim seen online is unsourced; do not use.
- Pragmatic Engineer's April 2025 "Reality of tech interviews" is paywalled; snippets only say junior/new-grad candidates face the biggest challenge, formats unchanged but more demanding, downleveling and team matching more common. — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/the-reality-of-tech-interviews)

## Take-home, pair programming, code review, debugging, "build a small API"

### Takeaway
Live technical discussion and live coding are more common than take-homes; take-homes are favoured by developers but rated less predictive by recruiters, and several startups are dropping them because of AI. Code-review and debugging exercises exist but are a minority format.

### Cited Findings
- Recruiter-reported content (CoderPad): pair programming 30%, code review 21%, debugging 19%; take-home/work samples cited by 12% of recruiters vs 33% of developers as reflecting on-the-job ability. — [CoderPad 2026](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/)
- interviewing.io survey: startups (67% said AI meaningfully changed their process) reported dropping take-homes, dropping algorithmic questions, and adding AI-assisted onsite rounds. — [interviewing.io](https://interviewing.io/blog/how-is-ai-changing-interview-processes-not-much-and-a-whole-lot)
- Indian GCC machine-coding rounds: 60-90 minutes to build a small working system from a problem statement; some GCCs give a find-and-fix-the-bug task. Scored (in one Pune example) on whether it runs, whether class design is coherent, and whether the candidate can explain one design choice; also how they handle underspecified requirements and unstated edge cases. [SECONDARY, training vendor] — [FACEPrep](https://faceprep.in/for-institutions/pulse/what-gcc-product-drives-screen-for/)

### Inferences
- "Build a small API" tasks and machine coding are the same skill family: decompose, model, run, explain. A self-learner can practise by timed builds (60-90 min) of small systems (parking lot, library, CRUD API with tests).

### Gaps
- No usage-rate data specific to "review this PR" or "build a small API" interviews beyond the CoderPad percentages; no published scoring rubrics found for them.

## System design (junior vs mid), OOD, behavioural, resume/ATS, portfolio/GitHub

### Takeaway
Junior system design is light or absent (sources conflict); resume screening is fast and weakly predictive per recruiters themselves; GitHub projects and internships are valued signals, standalone portfolio sites add little.

### Cited Findings
- System design for new grads: sources conflict. One guide says it is increasingly leaned on; a Blind thread says juniors often won't get it; Educative says "minimal, but not zero". Expect small-scope questions (URL shortener, rate limiter) testing structured thinking. [ANECDOTE/SECONDARY] — [TeamBlind thread](https://www.teamblind.com/post/system-design-interview-y2j5i2fo); [Educative](https://www.educative.io/blog/entry-level-software-engineer-interview-questions); [CUNY Pressbooks](https://pressbooks.cuny.edu/learners/part/system-design-vs-coding-rounds-what-new-grads-get-wrong-first/)
- CoderPad: 38% of recruiters report system design problems in live coding content; 16% of recruiters think resume review predicts performance although 69% use it. — [CoderPad 2026](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/)
- Ladders eye-tracking study (2018): average initial resume screen 7.4 seconds; recruiters focus most on job titles; clean single-column layouts with clear headings and bulleted accomplishments performed well; clutter and multiple columns performed poorly. Ladders is a career site with commercial interest; method detail limited. — [HR Dive](https://www.hrdive.com/news/eye-tracking-study-shows-recruiters-look-at-resumes-for-7-seconds/); [study PDF](https://www.bu.edu/com/files/2018/10/TheLadders-EyeTracking-StudyC2.pdf)
- HackerRank: developers report resume filters that screen out strong candidates, ghost jobs, AI-generated resumes flooding pipelines; filtering tools can create false negatives. Hiring growth year over year: junior +9%, entry-level +7%, versus lead +22% and senior +19%; 74% of developers say they struggle to land roles. — [HackerRank](https://www.hackerrank.com/reports/developer-skills-report-2025)
- CodePath survey of 200+ engineering leaders (via Fortune, Dec 2025): portfolios and internships are becoming the top readiness indicators as entry-level hiring slows; 38% reduced entry-level hires in the past year, 13% paused all entry-level hiring; personal/side projects cited by 38%. — [Fortune](https://fortune.com/2025/12/18/tech-hiring-slow-but-not-fully-stalled-exclusive-codepath-data-new-secret-to-land-tech-role/)
- Profy.dev survey of 60+ hiring managers (as reported secondhand): 93% would look at a portfolio site if provided, but 51% said chances would not be lower without one. daily.dev survey of 4,040 developers: 37% said GitHub best represents real skills. [SECONDARY, I did not open the originals] — [search summary sources: Underdog](https://underdog.io/blog/what-hiring-managers-look-for-on-github); [Fortune/CodePath](https://fortune.com/2025/12/18/tech-hiring-slow-but-not-fully-stalled-exclusive-codepath-data-new-secret-to-land-tech-role/)

### Inferences
- Resume: single column, plain headings, job titles and project outcomes up top. Projects with README, tests, and a deployed demo on GitHub are the best-supported portfolio investment.

### Gaps
- No quantitative data on behavioural/STAR round weighting or on low-level/OOD interview frequency was retrieved. No peer-reviewed evidence on GitHub profile predictiveness beyond a SANER 2025 paper title I did not read.

## Indian market: campus/service-company tests, GCC/product loops, startups

### Takeaway
Services firms (TCS etc.) use aptitude plus basic coding to select trainable candidates at scale; GCCs and product firms add machine coding, problem framing and project-depth discussion. Exact section counts and timings vary by source and change often; verify on official portals.

### Cited Findings
- TCS NQT is one integrated test with Foundation and Advanced parts used to route candidates to Ninja, Digital or Prime interviews; coding sits in Advanced. Sources disagree on duration/question counts (examples: 190 min/83 questions; 3 hours/92 questions). [coaching sites; official page returned 403] — [TCS NQT page](https://tcs.com/careers/india/tcs-fresher-hiring-nqt-2025); [FACEPrep NQT pattern](https://www.faceprep.in/article/tcs-exam-pattern/)
- One source: Foundation 75 min (numerical, verbal, reasoning) and Advanced 90 min of coding. — [FACEPrep](https://faceprep.in/for-institutions/pulse/what-gcc-product-drives-screen-for/)
- GCC fresher drives typically 4-5 rounds: communication assessment, aptitude, technical assessment (one reported test had 4 DSA questions), technical interview combining live coding with resume discussion, core subjects (OOP, DSA, SQL), then HR. A Pune training provider reported students clearing aptitude then stalling at technical/machine-coding (about 240 CSE students, about 65 cleared its machine-coding bar, 12 GCC offers). GCC fresher hiring reportedly rose about 48% in FY25 to about 1.33 lakh (TOI, as cited by vendor). [VENDOR/ANECDOTE] — [FACEPrep GCC](https://faceprep.in/for-institutions/pulse/gccs-are-the-new-campus-recruiters/); [Unstop](https://unstop.com/blog/gcc-early-career-tech-hiring)
- GCC evaluation criteria (TOI, as cited by FACEPrep): domain depth, problem-framing, ownership after delivery, practical AI tool use. — [FACEPrep](https://faceprep.in/for-institutions/pulse/what-gcc-product-drives-screen-for/)
- Business Standard (23 Oct 2025): TCS, Infosys, HCLTech and Wipro were working to meet FY26 fresher hiring targets. — [Business Standard via Magzter](https://www.magzter.com/en/stories/newspaper/Business-Standard/FRESHERS-BACK-IN-DEMAND-AS-IT-FIRMS-REVIVE-CAMPUS-HIRING-DRIVE)

### Inferences
- For a self-learner in India: aptitude (quant/logic/verbal) plus easy-level coding clears services screens; GCC/product roles additionally need machine-coding practice, one language to interview depth (Python or Java), SQL/OOP fundamentals, and the ability to discuss a project for about 40 minutes.

### Gaps
- Infosys, Wipro, startup take-home practices: no reliable current sources found (Wipro test name unconfirmed: NTH/NLTH/Elite sources conflict). No weightage percentages for any round found; do not invent.

## AI and assessment (2025-2026)

### Takeaway
Policy is split: Meta and Shopify permit AI in some rounds, Anthropic prohibits it in live interviews and (by default) take-homes, and most firms are undecided. Where AI is allowed, evaluation shifts to verifying, debugging and explaining AI output. Cheating concern is high; in-person rounds are returning.

### Cited Findings
- Anthropic official guidance: write application first drafts yourself; take-homes without AI unless told otherwise; live interviews "all you, no AI assistance unless we indicate otherwise." [OFFICIAL] — [Anthropic](https://www.anthropic.com/candidate-ai-guidance)
- Meta piloting a roughly 60-minute AI-enabled coding round in CoderPad (since Oct 2025) replacing one onsite coding round; other rounds remain AI-free. Reported competencies: problem solving, code quality, verification, communication (secondary reports; one Substack says three criteria). Shopify said candidates can use any tools (July 2025, via Pragmatic Engineer). Meta rubric not published by Meta in anything I retrieved. [SECONDARY] — [Hello Interview](https://www.hellointerview.com/learn/ai-coding); [TechRadar](https://www.techradar.com/pro/meta-is-going-to-let-candidates-use-ai-in-job-interviews); [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/the-pulse-146)
- CoderPad survey on AI in interviews (recruiters): not allowed 34%, allowed with constraints 29%, allowed broadly 17%, case by case 20%. Top 2026 cheating concern: agent-generated solutions 52%, identity fraud 20%. Signals when AI allowed: catching/fixing AI mistakes 66%, explaining trade-offs and correctness 56%, iterating on AI output 28%, edge cases 28%, security/privacy 25%. — [CoderPad 2026](https://coderpad.io/survey-reports/coderpad-state-of-tech-hiring-2026/)
- interviewing.io survey: about a third of FAANG interviewers caught a candidate cheating; 81% suspect AI cheating; only 11% say their company uses detection software (nearly all at Meta); Meta requires full screen sharing and flagging of suspected cheating; Google piloted in-person SWE rounds (2 virtual, then 3-4 in-person, per an Oct 8, 2025 edit); 75% believe AI lets weaker candidates pass; CoderPad has run 35,000+ AI-assisted interviews and 20-30% of its customers use AI in interviews. — [interviewing.io](https://interviewing.io/blog/how-is-ai-changing-interview-processes-not-much-and-a-whole-lot)
- HackerRank: 76% of developers say AI makes gaming assessments easier; 73% say it is unfair to lose to candidates who use AI; vendor claims 56% of developers admit using AI on assessments and its plagiarism detection flags 6 in 10 candidates (vendor claim). — [HackerRank](https://www.hackerrank.com/reports/developer-skills-report-2025); [HackerRank AI hiring page](https://www.hackerrank.com/solutions/ai-hiring-crisis)
- A reported Anthropic hiring manager (Pragmatic Engineer Pulse) said he stopped asking coding questions; a Towards AI write-up says this is one manager's practice, not company policy. [SECONDARY] — [Pragmatic Engineer](https://newsletter.pragmaticengineer.com/p/the-pulse-anthropic-kills-the-coding)

### Inferences
- A candidate should be able to code without AI (most screens still ban it) and also demonstrate reviewing, testing and correcting AI-generated code (the signals measured when AI is allowed).

### Gaps
- Codility and CodeSignal AI-assistant specifics, Google's published AI policy, and Indian firms' AI-in-assessment policies not retrieved. Meta's official rubric not confirmed.

## Junior-level pass signals

### Takeaway
Across rubrics, juniors are judged on correct working code, communication/clarifying questions, testing their own code, and responding productively to hints; independence in structuring work is the added mid-level expectation.

### Cited Findings
- Interviewer-written junior guide: juniors should solve simple problems, explain their thought process, ask clarifying questions when stuck, keep dialogue going and respond to hints; need not be strong communicators. A common FAANG-style rubric scores communication (clarifying, explaining while coding) and testing; a candidate who did not test code against typical cases is the cited strong-no-hire example. A junior may score well with correct code, careful tests, and productive response to guidance; mid-level is expected to structure work more independently. [SECONDARY] — [Pro tips on interviewing junior developers](https://levelup.gitconnected.com/pro-tips-on-interviewing-junior-developers-433eafa5caf3); [Tech Interview Handbook coding signals](https://www.techinterviewhandbook.org/coding-signals/); [DEPT interview rubric](https://www.deptagency.com/downloads/interview-rubric-for-jr-mid-sr-software-engineers/)
- interviewing.io analysed feedback from 100K+ interviews on whether communication matters; I only saw the introduction, not its findings. — [interviewing.io](https://interviewing.io/blog/does-communication-matter-in-technical-interviewing-we-looked-at-100k-interviews-to-find-out)
- Meta's AI round competencies (above) add verification and debugging as explicit signals. — [Hello Interview](https://www.hellointerview.com/learn/ai-coding)

### Inferences
- Practice habits that map to the signals: think aloud, restate the problem, state brute force first, write and run own test cases (including edge cases), accept hints without defensiveness, and practise reading and debugging unfamiliar code.

### Gaps
- No published Google/Meta junior-specific rubric retrieved; the Gergely Orosz junior-specific guidance is paywalled.
