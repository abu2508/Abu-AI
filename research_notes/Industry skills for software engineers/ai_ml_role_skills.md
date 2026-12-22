# What employers expect from junior-to-mid AI/ML and LLM-feature engineers (2025-2026)

Note on source quality: most skill-frequency numbers below come from vendor or single-board posting analyses and secondary write-ups, not audited labour statistics. Treat percentages as directional. Primary reports (Stanford AI Index 2026 chapter 4, LinkedIn, Indeed Hiring Lab) could not be read directly in this pass; see Gaps.

## 1. Which skills appear most in 2025-2026 postings, and how do the three tracks rank?

### Takeaway
For "AI engineer" postings, Python plus LLM experience are table stakes, followed by RAG, evaluation, agents, APIs, cloud and monitoring. Classical ML (PyTorch, statistics) and MLOps/infra (Docker, Kubernetes, MLOps) appear less often and are differentiators. AI engineer postings reportedly outnumber data scientist postings since mid-2025 (vendor claim).

### Cited Findings
- 3,449 AI Engineer postings from one board (InterviewStack.io, May 2026): Python 71%, LLMs 66%, RAG 40%, GenAI 39%, ML 38%, AWS 37%, Automation 34%, APIs 33%, Azure 33%, Monitoring 31%, GCP 25%, LangChain 25%, CI/CD 24%, A/B testing 24%, PyTorch 23%, OpenAI 20%; SQL 19%, Observability 19%, Vector DBs 18%, MLOps 18%, Data pipelines 18%, Docker 18%, Kubernetes 16%, Distributed systems 7%, Spark 6%. Single job board and the publisher sells interview prep, so not a random sample — [dev.to / InterviewStack analysis](https://dev.to/gnana_6392e836fd500a957dc/ai-engineer-skills-companies-want-in-2026-3449-posting-analysis-5f9l)
- Same dataset: only 6% of postings explicitly entry-level (206 of 3,449); 54% mid, 22% senior, 18% staff/lead/principal. Seniority inferred from title keywords, default mid — same source above.
- An unnamed analysis of 390 AI engineer postings: 56% mention AI evaluation, 50% AI agents, 26% RAG (as summarised, source not named by the summariser) — [KDnuggets, Oct 2026 (secondary)](https://www.kdnuggets.com/the-ai-skills-that-actually-show-up-in-job-postings-right-now)
- Same KDnuggets piece: standalone prompt-engineering mentions about 7% of postings; Dice reports agentic AI demand up 587% YoY; AI skills required in 75% of US tech postings by mid-2026 vs 15% in Jan 2024 (Dice, 7M postings, as cited secondhand).
- Search-summary of DataCamp: AI engineer postings up 376% between early 2024 and late 2025 and outnumbered data scientist postings monthly since mid-2025; Lightcast via edX: AI-skill postings +73% (2023 to 2024) and +109% (2024 to 2025) — [edX](https://www.edx.org/resources/demand-for-ai-skills), [DataCamp whitepaper](https://www.datacamp.com/resources/whitepapers/what-is-an-ai-engineer-in-2027). I did not open these pages; figures are from search snippets/summaries.
- Stanford AI Index 2025 (Lightcast data): 1.8% of US postings asked for AI skills in 2024 vs 1.4% in 2023; Python was the top specialised skill in AI postings — [IEEE Spectrum coverage](https://spectrum.ieee.org/ai-jobs-in-2025). Lightcast's summary of the 2026 Index: 2.5% of US postings mention AI skills; agentic AI skills rose from 0.06% (2024) to 0.23% (2025) — [Lightcast blog](https://lightcast.io/resources/blog/stanford-ai-2026) (from search snippet, not opened).
- Role definitions: ML engineer builds/trains a model from data and runs it in production ("most of the actual time goes into data, not algorithms"); AI engineer starts with an existing model via API and builds a product (prompts, retrieval, evaluation, monitoring, backend; "Nobody here is training a model from scratch"); LLM engineer = AI engineer plus fine-tuning, and "good LLM Engineers spend more effort ruling out fine-tuning than doing it" — [KDnuggets](https://www.kdnuggets.com/ml-engineer-ai-engineer-or-llm-engineer-which-role-actually-builds-what-in-2026)
- roadmap.sh describes the AI Engineer as using pre-trained models and existing tools, focusing on applying AI practically rather than building models from scratch, distinct from AI researchers and ML engineers — [roadmap.sh](https://roadmap.sh/ai-engineer). The page text I retrieved did not list the roadmap topics themselves.
- Chip Huyen's AI Engineering (O'Reilly, Jan 2025) is framed around building applications on foundation models, with chapters on how AI engineering differs from ML engineering, foundation models, and evaluation; audience includes AI engineers, ML engineers, data scientists — [O'Reilly](https://www.oreilly.com/library/view/ai-engineering/9781098166298/), [companion repo](https://github.com/chiphuyen/aie-book)
- India: Naukri reports 35,000+ AI/ML jobs posted Apr-Jun 2025, +38% YoY vs +8% for non-AI tech; AI skills in 15.4% of tech job descriptions in 2026 vs 0.9% in 2020 (secondary reports); Deloitte-NASSCOM 2024 projected AI talent demand to exceed 1.25 million by 2027 (a projection) — [Naukri](https://www.naukri.com/blog/naukri-ai-jobs-report/), [Free Press Journal](https://www.freepressjournal.in/amp/business/ai-skills-appear-in-154-tech-jobs-as-demand-surges-17-fold-report). No standalone NASSCOM-Naukri GenAI skills report found.

### Inferences
Ranking by demand x foundational value for a self-taught beginner (my synthesis, not a sourced ranking):
- (a) AI application engineering — highest demand and most reachable: Python, APIs/JSON, SQL, LLM API use, prompting as a sub-skill, RAG, evals, basic agents/tool use, monitoring.
- (b) Classical ML/data science — durable foundation (train/val/test, overfitting, metrics, leakage); lower share of AI-engineer postings (ML 38%, PyTorch 23%) but underpins evals and judgement.
- (c) ML infra/MLOps — least common at junior level (MLOps 18%, Docker 18%, K8s 16%); learn Docker and CI basics, defer the rest.
- Cloud (AWS/Azure/GCP) is common, but free-tier-only learners should learn the concepts via one provider's free tier.

### Gaps
- Could not open LinkedIn Jobs on the Rise / Economic Graph, Indeed Hiring Lab, Lightcast, or the Stanford AI Index 2026 chapter text directly; figures come from snippets/secondary coverage.
- No junior-only skill frequency table; the 6% "entry" bucket is the only proxy and is from one board.
- No audited India-specific skill ranking for junior AI roles.

## 2. Expected depth for juniors and day-to-day work

### Takeaway
Interview guides emphasise applied systems thinking (RAG, evaluation, deployment) over deep theory; juniors are tested on fundamentals and coding, mid-level on RAG pipelines, embeddings and production awareness. Hiring-manager-level evidence is thin; most guides are blogs.

### Cited Findings
- "Beginners face fundamentals; seniors handle system scaling, MLOps trade-offs, and production monitoring" — [DataCamp AI engineer interview guide](https://www.datacamp.com/blog/ai-engineer-interview-questions)
- Topics in that guide: tokenization, prompts, RAG, embeddings, evaluation, hallucinations, transformers/attention/context windows/temperature, system design, deployment/MLOps, debugging scenarios — same source.
- A community playbook lists junior/intern emphasis as coding fundamentals, basic ML concepts, project enthusiasm; mid-level shifts to RAG pipelines, embeddings, production awareness — via [search summary of dev.to playbook](https://dev.to/truongpx396/the-ai-engineer-interview-playbook-45pb) (blog, not employer data; not opened).
- Common retrieval topics in guides: dense vs sparse embeddings, cosine/dot/Euclidean similarity, ANN search, hybrid search, re-ranking (search summary, same playbook family).
- Shared interview base across ML/AI/LLM roles: "SQL, data shaping, and the ability to reason clearly"; emphasis on framing the problem and avoiding data leakage over memorising algorithms — [KDnuggets](https://www.kdnuggets.com/ml-engineer-ai-engineer-or-llm-engineer-which-role-actually-builds-what-in-2026)
- Day-to-day (AI engineer): prompts, retrieval, evaluation and monitoring, backend work, prototyping — same KDnuggets source. Day-to-day (ML engineer): collect/clean data, train, validate, deploy, retrain.
- Fine-tuning vs prompting: LLM engineers spend more effort ruling out fine-tuning than doing it (KDnuggets above); Eugene Yan lists patterns as Evals, RAG, Fine-tuning, Caching, Guardrails, Defensive UX, user feedback — [Eugene Yan](https://eugeneyan.com/writing/llm-patterns/)

### Inferences
Suggested junior depth (my synthesis): can explain and implement, not derive. Python/pandas/SQL solid; train/val/test, overfitting, precision/recall/F1 and leakage understood; transformers/attention explained conceptually; build a small RAG app with chunking, embeddings, vector search, optional reranking, and a golden set eval; call an API with tool use; wrap in a FastAPI service and Docker container; know cost/latency levers (caching, smaller models, token limits) and basic logging/tracing. Guardrails, agents, fine-tuning (LoRA), Kubernetes and MLOps platforms: awareness level.

### Gaps
- No named hiring-manager quotes specific to junior AI roles found; evidence is guide-level.
- Fine-grained numbers on junior day-to-day time allocation not found.

## 3. How much maths and theory is tested versus applied engineering?

### Takeaway
For AI-engineer (LLM app) roles, sources say interviews prioritise practical systems over theory/statistics; math appears mostly as intuition (similarity metrics, precision trade-offs). ML engineer/data scientist roles retain more stats and metrics. No quantified breakdown found.

### Cited Findings
- AI engineer interviews "test practical skills in LLMs, system design, RAG, and deployment rather than deep theory or LeetCode algorithms" and "prioritize practical systems thinking over pure theory or statistical modeling" — [DataCamp](https://www.datacamp.com/blog/ai-engineer-interview-questions)
- The DataCamp guide contains no mathematical derivations; attention is explained in plain language — same source.
- In the 3,449-posting analysis, "Statistics & Experimentation" skills appeared in 37% of postings (A/B testing 24%) — [InterviewStack analysis](https://dev.to/gnana_6392e836fd500a957dc/ai-engineer-skills-companies-want-in-2026-3449-posting-analysis-5f9l)
- ML engineer validation uses metrics like RMSE and confusion matrix — [KDnuggets](https://www.kdnuggets.com/ml-engineer-ai-engineer-or-llm-engineer-which-role-actually-builds-what-in-2026)

### Inferences
Prioritise probability/statistics basics (distributions, sampling, confidence, A/B testing, metrics) over linear algebra proofs; linear algebra only to the level of vectors, dot products, cosine similarity, matrices as transformations. Data science roles likely test stats harder; I found no source to confirm that.

### Gaps
- No survey of what fraction of interviews include math/stat questions. Research-scientist roles were out of scope.

## 4. Foundations that still matter vs fads; evals as the durable AI skill

### Takeaway
Evaluation is the most consistently cited durable AI-specific skill (56% of sampled postings; central in Husain, Yan, Huyen, Anthropic docs). Standalone prompt engineering is fading as a job; software basics, SQL, APIs, testing and communication persist. Entry-level hiring in AI-exposed fields has fallen.

### Cited Findings
- Hamel Husain: three levels of eval (L1 unit-test assertions run on every change; L2 human and model/LLM review of traces; L3 A/B tests for mature products), costs rising by level — [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)
- Same post on LLM-as-judge: "'correctness' is somewhat subjective, and you must align the model with a human"; model-based evaluation "is a meta-problem"; raw agreement "can be misleading when classes are imbalanced" (use precision and recall); "You can never stop looking at data."
- Husain FAQ (via search summary): passing 100% of evals suggests tests are too easy; error analysis before picking metrics; ready-made metrics like "hallucination" are a common mistake — [Lenny's Newsletter](https://www.lennysnewsletter.com/p/building-eval-systems-that-improve-your-ai-product) (not opened).
- Anthropic docs: success criteria should be specific and measurable (e.g. F1 of at least 0.85 on a held-out test set); evals should mirror real task distribution including edge cases; volume of automated-graded questions beats fewer hand-graded; constrain the LLM grader's output; "generally best practice to evaluate with a different model from the one used to generate" — [Anthropic docs](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) (page read partially, ~100k of 170k chars).
- Eugene Yan: without evals "we would be flying blind"; measure on your own tasks not just academic benchmarks; a strong LLM judge can be expensive — [Eugene Yan talk page](https://eugeneyan.com/speaking/ai-eng-summit) (search summary).
- Prompt-only job titles: about 0.3% of AI postings per one unnamed analysis (search summary; unverified) — [search result summary](https://www.kdnuggets.com/?p=210314); KDnuggets cites prompt engineering in ~7% of postings as a skill (differing measures).
- Entry-level impact: Stanford Digital Economy Lab "Canaries" update (Aug 2026) reports lower hiring of entry-level workers in AI-exposed fields, via reduced hiring, not layoffs; Brynjolfsson cited ~20% decline for software developers aged 22-26; mid/senior stable — [Stanford DEL](https://digitaleconomy.stanford.edu/news/ai-and-labor-markets/), [GCN summary](https://gcn.com/ai-hiring-gap-workers-ages-widens/20887/) (the 20% figure is from a secondary quote). The Register notes authors dispute contrary studies; critics exist.
- IEEE Spectrum: BLS programmer employment -27.5% (2023-2025) while software developer employment -0.3%; NACE 2026: 61% of employers not replacing entry-level jobs with AI; advice to learn AI tools, build problem-solving/communication, show hands-on projects — [IEEE Spectrum](https://spectrum.ieee.org/ai-effect-entry-level-jobs)
- SQL appears in 19% of AI-engineer postings and APIs 33%, testing about 24% in a separate May 2026 analysis (summary snippet) — see source 1 and [search summary](https://dev.to/gnana_6392e836fd500a957dc/ai-engineer-skills-companies-want-in-2026-3449-posting-analysis-5f9l).

### Inferences
- Durable: Python, SQL, APIs, testing, Git, debugging, data thinking, evaluation methodology, reading traces, communication. Likely fads/volatile: specific frameworks (LangChain at 25% today), prompt tricks tied to a model version, standalone "prompt engineer" titles. This is my judgement.
- For a beginner, the junior market is tight; portfolio projects with real evals and deployment are the differentiator.

### Gaps
- No primary source labelling specific skills "fads"; judgement only.
- Did not retrieve OpenAI/Google evals guidance or Chip Huyen's eval chapter text.

## 5. Free ways to learn and practise (verified only)

### Takeaway
Free resources exist for each layer, but I verified only Colab's limits on-page; course details come from third-party listings and should be checked on official sites. Low-end hardware should rely on free cloud notebooks and hosted APIs.

### Cited Findings
- Google Colab free tier: GPU access "heavily restricted"; limits not published and fluctuate; notebooks run "at most 12 hours"; idle timeouts apply; even CPU runtimes can be unavailable at high demand — [Colab FAQ](https://research.google.com/colaboratory/faq.html). Third-party sources say a T4 (16 GB) is typical free hardware (unverified, [one summary](https://www.kdnuggets.com/?p=209794)).
- Karpathy "Neural Networks: Zero to Hero": described as free, YouTube plus notebooks, about 20 hours, advanced-leaning — [aiagentrank comparison](https://aiagentrank.io/learn/compare/huggingface-llm-course-vs-karpathy-zero-to-hero) (third-party listing).
- Hugging Face LLM Course: free at huggingface.co/learn/llm-course, covers PEFT, RLHF, deployment, about 50+ hours, intermediate-advanced — same comparison page (third-party; not opened at the official site).
- Hugging Face discussion reports GPU not found when fine-tuning on a Space (user report) — [HF forum](https://discuss.huggingface.co/t/can-i-do-finetuning-on-a-hf-space/149213).
- roadmap.sh AI Engineer roadmap is free (community stats on page) — [roadmap.sh](https://roadmap.sh/ai-engineer).

### Inferences
Suggested path (not verified as optimal): Python/pandas/SQL, then scikit-learn basics on Kaggle-style tabular data, then a RAG + eval project using a free-tier LLM API, then FastAPI/Docker. Karpathy's series is best after basic Python and calculus intuition. Phones/low-end laptops: use browser notebooks; avoid local model training.

### Gaps
- Not verified at official sites: Andrew Ng/DeepLearning.AI free access terms, fast.ai content/status, Kaggle quotas, Hugging Face free-tier limits, free LLM API tier limits (these change frequently; check before relying).
- Phone-specific free-tier usability not tested.
