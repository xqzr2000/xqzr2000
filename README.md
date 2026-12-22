# Hi, I'm Russell

**Data Scientist & AI Engineer | Applied machine learning, data systems, and reliable AI agents**

I'm a Master of Data Science student at the University of Pittsburgh. I build systems that collect and analyze data, test competing approaches, and turn the results into useful tools.

My interest sits where **data science meets AI engineering**: understanding the problem, establishing a baseline, measuring what works, and making the system reliable enough to use. I also bring 15 years of experience designing and operating data systems for analytical laboratories. That experience shaped how I think about data quality, automation, and decisions that depend on trustworthy results.

**Start here:** [Featured projects](#featured-projects) · [Selected results](#selected-results) · [AI and model-training work](#ai-engineering-and-model-training) · [What I'm building next](#what-im-building-next)

> **Portfolio website and public interactive demo:** planned. Until they're ready, the repositories, experiment reports, and walkthrough notebooks linked here are the source of truth.

## Featured projects

### 1. [Russell's BaseAgent — reliable analytical AI agents](https://github.com/xqzr2000/Russells_BaseAgent)

**AI engineering · tool use · evaluation · reproducibility**

I built a reusable Python agent framework with specialist agents, tool validation, memory management, logging, and a web chat interface. The main question is not just whether an agent can answer an analytical question, but **whether it can do so consistently and explainably**.

On the 450-question DABStep benchmark, five measured versions improved accuracy from **51.1% to 79.3%** (the final figure is the mean of two runs). Repeating an unchanged version revealed 42 questions whose outcomes flipped; changes to the tools and checks brought that down to **16**. The later improvement was as much about consistency as raw accuracy.

**Now in progress:** the same agent on the 135 SQLite questions of Spider 2.0-Lite, a text-to-SQL benchmark where it must find the right tables and columns before writing a query. The questions were split into 45 dev and 90 held-out before any run, so the final score shows whether the improvements carry over to databases the agent never saw. No result is claimed yet.

[Benchmark results and limitations](https://github.com/xqzr2000/Russells_BaseAgent/blob/main/showcase/02-dabstep/RESULTS.md) · [Reproducible walkthrough](https://github.com/xqzr2000/Russells_BaseAgent/blob/main/showcase/02-dabstep/DABStep_Walkthrough.ipynb) · [Project showcase](https://github.com/xqzr2000/Russells_BaseAgent/tree/main/showcase)

### 2. [SideKick — applied data science for digital products](https://github.com/xqzr2000/YouTube-SideKick)

**Applied ML · recommendation systems · labeling · experimentation**

SideKick started as a YouTube recommender: a local pipeline and Chrome side panel that suggests what to watch next based on a viewer's interests rather than popularity alone. I built an evaluation process around **846 manually assigned relevance labels**, compared embeddings, ranking models, and simpler baselines, and kept the simpler ranking approach when learned models failed to improve held-out results.

In a comparison covering **seven current videos**, **66%** of SideKick's top-ten recommendations were labeled good, versus **49%** of YouTube's first ten. This is a small offline comparison—not evidence of a general improvement for all users. The repository explains the experimental design and limitations.

**Now in progress:** SQL analysis of synthetic panel events, to work out what a trustworthy click rate is. A test of the ranking methods on public data is planned next. No result is claimed yet.

[Ranking experiments](https://github.com/xqzr2000/YouTube-SideKick/blob/main/reports/E4-ranker.md) · [Benchmark plan](https://github.com/xqzr2000/YouTube-SideKick/blob/main/docs/benchmark-plan.md) · [Walkthrough](https://github.com/xqzr2000/YouTube-SideKick/blob/main/notebooks/YouTube_SideKick_Project_Walkthrough.ipynb) · [Development and AI-use log](https://github.com/xqzr2000/YouTube-SideKick/blob/main/docs/devlog.md)

### 3. [Russell's Scout — automated data collection and operations](https://github.com/xqzr2000/russells-scout)

**Python · PostgreSQL · ETL · scheduling · monitoring**

Scout collects job postings, normalizes and deduplicates records, scores relevance, and produces regular reports. The data-collection scripts run on schedules without spending LLM tokens; a constrained coding agent helps maintain and repair them.

During a documented week of unattended operation, Scout completed **14/14 scheduled sweeps, seven digests, and seven backups**. Its value as a portfolio project is the full operational loop: getting useful data into a database, handling failures, and keeping the pipeline running after the initial prototype.

[Operational results](https://github.com/xqzr2000/russells-scout/blob/main/docs/phase2-results.md) · [Architecture](https://github.com/xqzr2000/russells-scout/blob/main/docs/architecture-plan.md) · [Walkthrough](https://github.com/xqzr2000/russells-scout/blob/main/notebooks/Russells_Scout_Project_Walkthrough.ipynb)

## Selected results

| Question | Evidence | What I learned |
| --- | --- | --- |
| Can an analytical agent become more reliable? | DABStep: **51.1% → 79.3%** correct; repeat-run disagreements **42 → 16** | Measure variance and trace individual failures, not just one aggregate score. |
| Does a more complex recommender help? | Seven-video comparison: **66% vs. 49%** good suggestions; learned rankers did not beat the simple shipped score on held-out pools | Strong baselines and careful labels can matter more than model complexity. |
| Can a data pipeline operate without constant supervision? | Scout: **14/14 sweeps**, seven digests and seven backups in a recorded week | Automation is an operational responsibility, not just a working script. |
| Can an evaluator's errors be measured and reduced? | CMU A2 adaptation: macro-MCC **0.5235 → 0.8726** on 110 public seed runs | An evaluation system itself needs failure analysis and testing. |

## AI engineering and model training

I also work through the foundations behind the applied projects: how models are trained, how agents use tools, and how to evaluate their behavior. These are **independent learning projects**, not claims of official course enrollment or course-equivalent grading.

| Project | What it demonstrates |
| --- | --- |
| [Stanford CS336 Llama Adaptation](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) | Trained three models from random weights, in a learn → practice → challenge sequence. A **22.7M**-parameter Transformer on TinyStories, then a **124.7M**-parameter Llama-style model on **10B FineWeb-Edu tokens** (**31.19%** HellaSwag against **29.65%** for GPT-2 124M; SST-5 fine-tune level with GPT-2 124M). Then a **1.38B**-parameter model on 6.93B ClimbMix tokens on an 8×H100 Modal node, reaching **DCLM CORE 0.2584** against GPT-2 XL's 0.2565 (one run, inside the spread of identical runs, so *level with*, not *better than*). After SFT and DPO, both chat models are [released on Hugging Face](https://huggingface.co/xqzr200/Llama-CS336-Track3-1.4B-SFT). Track 3 cost **USD 156.10** on Modal. [Training results](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation/blob/main/CS336_Colab/README.md) · [Track 3](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation#3-track-3-a-gpt-2-xl-level-model) · [Chat notebook](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation/blob/main/notebooks/Track3_Chat.ipynb). |
| [Qwen4-35B-A3B on Colab A100](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100) | Self-hosted a 35B sparse mixture-of-experts model on one Colab A100 with Ollama and a Gradio streaming chat (December 20, 2026). This is a first hosting milestone, not a benchmark. The project's real question is how sparse MoE and hybrid attention work, compared with my dense CS336 Llama. Controlled memory-placement and context-length studies are planned. [First hosting milestone](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/docs/FIRST_HOSTING_MILESTONE.md). |
| [CMU 11-768 A1 — Agent sandbox](https://github.com/xqzr2000/cmu-11-768-assignment-1) | Built a reusable Docker sandbox and studied agent tools, context compaction, and code-repair evaluation. |
| [CMU 11-768 A2 — Evaluating agents](https://github.com/xqzr2000/cmu-11-768-assignment-2) | Improved a visualization-agent evaluator, documented false positives and negatives, and tested its limits. [Report](https://github.com/xqzr2000/cmu-11-768-assignment-2/blob/main/report.pdf). |
| [CMU 11-768 A3 — Agent reinforcement learning](https://github.com/xqzr2000/cmu-11-768-assignment-3) | Implemented RL training components and post-trained Qwen3.5-4B using Modal H100s; on 50 TextCraft tasks, measured **14% → 68% pass@4** for base versus the step-41 adapter. [Report](https://github.com/xqzr2000/cmu-11-768-assignment-3/blob/main/docs/Report.md). |
| [Mario Ops](https://github.com/xqzr2000/Mario_Ops) | **Complete (December 2026)**, my first reinforcement-learning project. Compared Double DQN training and screenshot-driven vision agents in Super Mario Bros. The latest experiment records **two consecutive World 1-1 finishes**, alongside unsuccessful attempts and controller observations. [Vision-agent experiments](https://github.com/xqzr2000/Mario_Ops/blob/main/Mario_OpenAI/README.md) · [Reflection](https://github.com/xqzr2000/Russell-Study-ML/blob/main/Project_Reflections/Mario_Ops.md). |

## What I'm building next

These are **plans or work in progress**, not completed portfolio results.

1. **An applied SQL and data-quality case study.** lab-data-pipeline (private while it is being built) is a synthetic reconstruction of an analytical laboratory's data workflow: instrument records → validation → PostgreSQL → quality-control checks → client reporting. No employer data or code is used. Its first goal is a reproducible, tested data pipeline; a model-based QC experiment can follow.
2. **A broader test of the analytical agent (in progress).** BaseAgent's data analyst is now working on Spider 2.0-Lite's text-to-SQL questions, to assess where the DABStep approach transfers and where it fails. Deployment, monitoring and an A/B test of two harness versions follow, by June 2027.
3. **Ranking methods on public data.** SideKick's next study asks how much training data a learned ranker needs to beat a fixed score, starting with news clicks (MIND-small), then short videos (KuaiRec). It starts in January 2027 at the earliest.
4. **A public portfolio and bounded interactive demo.** Publish project case studies on a portfolio website and offer a safe, reproducible demonstration of Jack, the BaseAgent coordinator. This is not yet deployed.

[SmolOCR](https://github.com/xqzr2000/Russells_SmolOCR), a budget-constrained vision-language OCR training experiment, is still in its setup/planning phase; no trained result is claimed. The Qwen4 MoE architecture studies are planned too.

## How I work

- **Start with the problem and a baseline.** Define what success means before choosing the model.
- **Treat data and evaluation as engineering work.** Label examples, test assumptions, compare alternatives, and report limitations.
- **Follow failures back to the system.** Inspect logs and trajectories, reproduce mistakes, and test whether a change actually improves outcomes.
- **Make the work inspectable.** Publish walkthrough notebooks, experiment reports, runnable examples, and costs when relevant.
- **Be explicit about AI assistance.** I use coding agents in some projects and document their contributions; project READMEs distinguish my decisions, experiments, review, and implementation from AI-generated code.

**A concrete example of how I work with AI agents:** [How we work on Qwen4](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/agent-handoff/README.md) documents my collaboration with ChatGPT, a Colab agent, and Codex. In that project, **“we” means me and the AI agents**, with distinct responsibilities for choosing research questions, running notebooks, checking evidence, and approving changes. The [M0 review record](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/agent-handoff/README.md#how-a-correction-travels-from-colab-to-github) shows a concrete error caught and corrected during review. The full plan → run → results-PR sequence is the protocol for upcoming experiments, not a completed end-to-end result.

## Earlier prototypes and learning notes

I also explored product concepts and multi-agent interfaces through [SideBuySide](https://github.com/xqzr2000/SideBuySide_Blitz), [WiseShelf](https://github.com/xqzr2000/Side_Cart_Blitz), [Vibe Coded Shopper](https://github.com/xqzr2000/Vibe_Coded_Shopper), and [Focus Room](https://github.com/xqzr2000/Vibe_Coded_ADHD_Game_Room). My [machine-learning study notebooks and reflections](https://github.com/xqzr2000/Russell-Study-ML) document the lessons behind these projects.

---

**Interested in applied ML, data science, or AI engineering?** Start with one of the three featured projects above. Each links to its results, limitations, and reproducible walkthrough.
