## Hi, I'm Aditya 👋

**AI · Backend Engineering** · Kaiserslautern, Germany
[LinkedIn](https://www.linkedin.com/in/erankiaditya) · erankiaditya27de@gmail.com

**I want to improve models and agents for real business use cases with post-training.**

I'm a software engineer with nearly two years of production backend experience at LTIMindtree, now doing an M.Sc. in Computer Science at RPTU Kaiserslautern. I build LLM, RAG and agent systems in Python, and I care about the part after the demo: tested APIs, honest evaluation and results that hold up the second time.

### 🎯 Questions I'm working on

- **When is post-training worth it?** For a real business task, when does fine-tuning (SFT, LoRA, preference tuning such as DPO) beat a better prompt or RAG, and when is it wasted effort?
- **Making agents dependable.** Agents often break on a wrong step early in a task that every later step copies. How much can fine-tuning on a company's own task examples cut those mistakes?
- **Small models that are good at one job.** Can a post-trained small open model match a large API model on one business task, at a fraction of the cost and latency?
- **Measure first.** A baseline you trust before any fine-tuning, because an improvement is only real if the evaluation is.

---

### 💼 Experience

**Research Assistant, ML Group** · *RPTU Kaiserslautern* · Nov 2025 – Jul 2026
- Built a FastAPI service that brings 30+ time-series anomaly-detection datasets, previously scattered across files, into one place where researchers can browse, search and download them.
- Tested the API endpoints, fixed the bugs that blocked data access, and structured the datasets so they can be reused across experiments.
- Ran experiments with a self-supervised model on five sensor channels to tell real anomalies apart from normal phase changes, and found it needed more context to separate the two reliably.

**Software Engineer** · *LTIMindtree (Client: Clarios LLC), Hyderabad* · Aug 2022 – Apr 2024
- Developed the Java and Spring Boot backend, with REST endpoints and database schemas, for an internal application used by Clarios staff.
- Built and changed 25+ Oracle SQL reports for E-Business Suite from finance and supply-chain requirements, used for financial close and production planning.
- Traced reporting defects back to the backend together with the functional teams, and fixed them at the source.

### 🔬 Projects

**Single-Agent vs. Multi-Agent Code Generation** · *Python, Qwen2.5-Coder, DeepSeek-Coder, MBPP*
- Ran 20 MBPP tasks (3 seeds each) through direct and planner–coder setups on Qwen2.5-Coder-1.5B and DeepSeek-Coder-1.3B, logging pass rate, tokens, time and confidence intervals.
- Splitting the work did not beat a direct call (Qwen: 75.0% vs 73.3% and 71.7%); only a 7B planner clearly helped, reaching 85.0% (+13.3 points).
- Traced a failed task to a wrong rule the planner invented, which the coder copied in both model families.

**Zero-Shot Video Deepfake Detection with Vision-Language Models** · *DFKI · PyTorch, Transformers, Slurm*
- Built a zero-shot benchmark for open VLMs on Celeb-DF-v2: frame sampling, one adapter per model family, a fixed prompt and automatic scoring.
- Compared 5 models (Qwen2.5-VL 7B/32B, Gemma 4 12B/31B, InternVL3.5-8B) in 8 conditions on 100 videos; all stayed near chance (0.35–0.54 accuracy).
- Few-shot prompting raised Gemma 4 31B's caught fakes from 10 to 26 of 50, but accuracy barely moved, which is why this task needs post-training.
- Next step: fine-tune a VLM with SFT and LoRA so it says *why* a video is fake and *where*.
- Ran all jobs on the Pegasus GPU cluster with Slurm and containers.

**Automated Topic Labeling for Content Moderation** · *BERTopic, LLMs, embeddings*
- Grouped 20,000+ multilingual harmful-content posts into topics, and improved LLM-generated labels by picking example posts for relevance, diversity and distinctiveness.
- Added image captions, OCR and moderation summaries so images also shape the topics.

### 🏁 Hackathons

- **AI Agent Safety Layer for a Data Center**, hackaTUM 2026 (Siemens Challenge): a layer that checks every command an AI agent sends to a data-center controller across 7 systems, tested with 31 unit tests and 352 simulated episodes.
- **Regional AI Advisor**, Smart Innovation Challenge 2026: designed the LangGraph flow and prompts for a copilot that reviews regional project proposals, and presented the demo to DE Group.

### 🛠️ Skills

| | |
|---|---|
| **AI & LLM** | RAG, LangGraph, LangChain, MCP, agent workflows, embeddings, LLM evaluation, prompt engineering |
| **Machine learning** | PyTorch, Hugging Face Transformers, vision-language models, NLP |
| **Post-training** *(now learning)* | SFT, LoRA, preference tuning (DPO) |
| **Backend** | Python, FastAPI, Java, Spring Boot, REST APIs, SQL (Oracle, SQLite), MongoDB, React, Node.js |
| **Delivery** | Git, Docker, Jenkins (CI/CD), Linux, Slurm, Postman, Claude Code |
| **Languages** | English C1 · German B1 (actively learning) |

### 🎓 Education

- **M.Sc. Computer Science**, RPTU Kaiserslautern, Germany · Apr 2024 – Present
- **B.Tech Computer Science**, Guru Nanak Institutions, Hyderabad, India · Aug 2018 – Aug 2022

### 📫 Let's talk

Open to full-time AI engineering roles in Germany, especially teams building agents, AI systems or post-training for real business problems.
