<h1>Eranki Aditya</h1>

<p>
<b>AI · Backend Engineering</b> &nbsp;·&nbsp; Kaiserslautern, Germany &nbsp;·&nbsp; Open to full-time AI engineering roles
<br>
<a href="mailto:erankiaditya27de@gmail.com">erankiaditya27de@gmail.com</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/erankiaditya">LinkedIn</a>
</p>

I'm a software engineer working on one question: **how do you make a model or an agent reliable for a specific business task?**

I start with evaluation: a fixed benchmark, a baseline and results I can repeat. On top of that I'm now learning **post-training (SFT, LoRA, DPO)**, to adapt a general model to a company's task and measure it against the same benchmark it failed before.

I also bring almost two years of backend engineering in Java, Spring Boot and Oracle SQL, so I build the service around the model too, not just the notebook.

## How I work

<table>
<tr>
<td width="33%" valign="top">

**Measure first**

Benchmark before solution: 5 vision-language models, 8 zero-shot conditions, 100 videos, scored automatically, before any fine-tuning plan.

</td>
<td width="33%" valign="top">

**Report what didn't work**

A planner–coder agent did not beat one direct model call. Open VLMs scored near chance on deepfakes. Those results decide what I build next.

</td>
<td width="33%" valign="top">

**Debug to the cause**

I traced a failed coding task to a rule the planner invented and the coder copied. In backend work, I fixed report defects at their source.

</td>
</tr>
</table>

## Selected work

### Single-agent vs. multi-agent code generation
<sub><code>Python</code> <code>Qwen2.5-Coder</code> <code>DeepSeek-Coder</code> <code>MBPP</code> <code>Google Colab</code></sub>

Does splitting code generation into a planner and a coder help small models? I ran 20 MBPP tasks with 3 seeds each through a direct call and two planner–coder setups, logging pass rate, tokens, time and confidence intervals.

| Pass rate | Qwen2.5-Coder-1.5B | DeepSeek-Coder-1.3B |
| :-- | :-: | :-: |
| Direct call | **75.0%** | 60.0% |
| Planner–coder (two setups) | 73.3% / 71.7% | 63.3% / 65.0% |
| 7B planner | **85.0%** <sub>+13.3 pts over small planner–coder</sub> | – |

- **Finding:** splitting the work did not beat a direct call; DeepSeek's small gain is within noise. Only a stronger 7B planner clearly helped.
- **Failure analysis:** MBPP task 77 failed because the planner invented a wrong rule and the coder followed it, in both model families. Planners also renamed functions; stating the function name in every prompt fixed that.

### Zero-shot video deepfake detection with vision-language models &nbsp;<sub>project at DFKI</sub>
<sub><code>Python</code> <code>PyTorch</code> <code>Hugging Face Transformers</code> <code>PyAV</code> <code>Slurm</code></sub>

<table>
<tr><td><b>Question</b></td><td>Can open VLMs spot deepfake videos without any training?</td></tr>
<tr><td><b>Built</b></td><td>A benchmark on Celeb-DF-v2: frame sampling, one adapter per model family, a fixed prompt, automatic scoring. Runs on the Pegasus GPU cluster with Slurm and containers.</td></tr>
<tr><td><b>Tested</b></td><td>Qwen2.5-VL 7B / 32B, Gemma 4 12B / 31B, InternVL3.5-8B<br>8 zero-shot conditions · 100 videos</td></tr>
<tr><td><b>Found</b></td><td>All near chance (0.35–0.54 accuracy), labeling most fakes as real. Two few-shot examples raised Gemma 4 31B's caught fakes from 10 to 26 of 50, but accuracy only moved from 0.54 to 0.55.</td></tr>
<tr><td><b>Next</b></td><td>SFT and LoRA fine-tuning of a VLM so it explains <i>why</i> a video is fake and <i>where</i>: which part, at what time. This is my thesis direction.</td></tr>
</table>

### Automated topic labeling for content moderation
<sub><code>Python</code> <code>BERTopic</code> <code>LLMs</code> <code>embeddings</code></sub>

- Grouped 20,000+ multilingual harmful-content posts into topics with BERTopic, and improved the LLM-generated topic labels by choosing example posts for relevance, diversity and distinctiveness.
- Added image captions, OCR and moderation summaries so images also shape the topics.

<details>
<summary><b>Hackathons</b> &nbsp;<sub>2 projects</sub></summary>
<br>

**AI agent safety layer for a data center** &nbsp;<sub>hackaTUM 2026 · Siemens Challenge</sub><br>
A layer that checks every command an AI agent sends to a data-center controller, across 7 systems (gas, doors, alarms, sprinklers, power, HVAC, exhaust). 31 unit tests and 352 simulated episodes with zero simulated casualties. I also built the demo dashboard and pitch deck.

**Regional AI advisor** &nbsp;<sub>Smart Innovation Challenge 2026 · Halerium AI, LangGraph</sub><br>
Designed the LangGraph flow and prompts for a copilot that reviews regional project proposals, compares scenarios and writes decision reports. Defined KPIs and an experiment plan to evaluate it, and presented the working demo to industry partner DE Group.

</details>

## Experience

**Research Assistant** · ML Group, RPTU Kaiserslautern &nbsp;<sub>Nov 2025 – Jul 2026</sub>
- Built a FastAPI service that brings 30+ time-series anomaly-detection datasets, previously scattered across files, into one place to browse, search and download. Tested the endpoints and fixed the bugs that blocked data access.
- Ran a self-supervised model on five sensor channels to separate real anomalies from normal phase changes; found it needed more context to do so reliably.

**Software Engineer** · LTIMindtree, client Clarios LLC, Hyderabad &nbsp;<sub>Aug 2022 – Apr 2024</sub>
- Developed the Java and Spring Boot backend, REST endpoints and database schemas for an internal application used by Clarios staff.
- Built and changed 25+ Oracle SQL reports for E-Business Suite, used for financial close and production planning. Traced reporting defects back to the backend with functional teams and fixed them at the source.

## Stack

<table>
<tr><td><b>AI&nbsp;&amp;&nbsp;LLMs</b></td><td>RAG · LangGraph · LangChain · MCP · multi-agent workflows · embeddings · prompt engineering · LLM APIs · LLM evaluation</td></tr>
<tr><td><b>ML</b></td><td>PyTorch · Hugging Face Transformers · vision-language models · NLP · BERTopic</td></tr>
<tr><td><b>Post&#8209;training</b></td><td>SFT · LoRA · DPO &nbsp;<sub><i>learning now, next step</i></sub></td></tr>
<tr><td><b>Backend</b></td><td>Python · FastAPI · Java · Spring Boot · REST APIs · database design · Oracle SQL · SQLite · MongoDB · React · Node.js</td></tr>
<tr><td><b>Delivery</b></td><td>unit and API testing · Postman · Git · Docker · Jenkins (CI/CD) · Linux · Slurm · Claude&nbsp;Code</td></tr>
</table>

<sub><b>Education</b> &nbsp; M.Sc. Computer Science, RPTU Kaiserslautern (2024&nbsp;–&nbsp;present) &nbsp;·&nbsp; B.Tech Computer Science, Guru Nanak Institutions (2018&nbsp;–&nbsp;2022)</sub><br>
<sub><b>Languages</b> &nbsp; English (C1) &nbsp;·&nbsp; German (B1, actively learning)</sub>

---

<p align="center">
<b>Hiring an AI engineer in Germany? I'd be glad to talk.</b><br>
<a href="mailto:erankiaditya27de@gmail.com">Email me</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/erankiaditya">Connect on LinkedIn</a>
</p>
