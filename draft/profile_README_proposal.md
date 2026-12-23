<!--
Draft profile README for review.
Source: main/README.md as reviewed in December 2026.
Do not use as the live profile until approved and copied to /README.md.
-->

# Hi, I'm Russell

**Data Scientist & AI Engineer | Applied ML · Data Systems · Reliable AI Agents**

I'm a Master of Data Science student at the University of Pittsburgh. I build systems that collect and analyze data, test competing approaches, and turn results into useful tools. I also bring **15 years of experience designing and operating data systems for analytical laboratories**. That work shaped how I think about data quality, automation, and decisions that depend on trustworthy results.

My work connects **training language models to understand their foundations (CS336)**, **studying inference and architecture in larger models (Qwen4)**, and **building useful, measurable AI and data systems (BaseAgent, SideKick, Scout)**. Across these projects, I focus on clear questions, strong baselines, reproducible evidence, and documented limitations.

## Results at a glance

| Area | Evidence | Context |
| --- | --- | --- |
| **AI agent reliability** | [DABStep accuracy **51.1% → 79.3%**](https://github.com/xqzr2000/Russells_BaseAgent/blob/main/showcase/02-dabstep/RESULTS.md) | Five measured versions on 450 questions; the final accuracy is the mean of two runs. |
| **Model training** | [Trained a **1.38B-parameter** language model from random weights](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) | DCLM CORE **0.2584**, at GPT-2 XL's level (**0.2565**) within run-to-run variation; chat models released on Hugging Face. |
| **Applied recommendations** | [**66% vs. 49%** good top-ten suggestions](https://github.com/xqzr2000/YouTube-SideKick) | SideKick vs. YouTube in a small offline comparison across seven current videos, not a general performance claim. |
| **Data operations** | [**14/14** scheduled Scout sweeps](https://github.com/xqzr2000/russells-scout/blob/main/docs/phase2-results.md) | One documented unattended week, including seven digests and seven backups. |

**Explore:** [Featured projects](#featured-projects) · [More experimental evidence](#additional-experiments-and-lessons) · [Model training and inference](#ai-engineering-and-model-training) · [How I work](#how-i-work) · [What I'm building next](#what-im-building-next)

## Featured projects

Six places to start, spanning applied machine learning, reliable agents, operational data systems, model training and inference. Each repository links to its code, walkthroughs, results and documented limitations.

<table>
  <tr>
    <td width="104" align="center"><a href="https://github.com/xqzr2000/Russells_BaseAgent"><img src="./assets/baseagent.svg" alt="BaseAgent illustration" width="88" height="88"></a></td>
    <td><strong><a href="https://github.com/xqzr2000/Russells_BaseAgent">1. BaseAgent</a></strong><br>AI agents, benchmarking, tool use and reliability.</td>
  </tr>
  <tr>
    <td width="104" align="center"><a href="https://github.com/xqzr2000/YouTube-SideKick"><img src="./assets/sidekick.svg" alt="SideKick illustration" width="88" height="88"></a></td>
    <td><strong><a href="https://github.com/xqzr2000/YouTube-SideKick">2. SideKick</a></strong><br>Applied data science, recommendation systems, experimentation and product thinking.</td>
  </tr>
  <tr>
    <td width="104" align="center"><a href="https://github.com/xqzr2000/russells-scout"><img src="./assets/scout.svg" alt="Scout illustration" width="88" height="88"></a></td>
    <td><strong><a href="https://github.com/xqzr2000/russells-scout">3. Scout</a></strong><br>Data engineering and unattended system operations.</td>
  </tr>
  <tr>
    <td width="104" align="center"><a href="https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation"><img src="./assets/cs336.svg" alt="CS336 Llama Adaptation illustration" width="88" height="88"></a></td>
    <td><strong><a href="https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation">4. CS336 Llama Adaptation</a></strong><br>Understanding and training language models from first principles.</td>
  </tr>
  <tr>
    <td width="104" align="center"><a href="https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100"><img src="./assets/qwen4.svg" alt="Qwen4 Inference Study illustration" width="88" height="88"></a></td>
    <td><strong><a href="https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100">5. Qwen4 Inference Study</a></strong><br>Inference architecture, measurement and evidence-backed human–AI collaboration.</td>
  </tr>
  <tr>
    <td width="104" align="center"><a href="https://github.com/xqzr2000/Mario_Ops"><img src="./assets/mario-ops.svg" alt="Mario Ops illustration" width="88" height="88"></a></td>
    <td><strong><a href="https://github.com/xqzr2000/Mario_Ops">6. Mario Ops</a></strong><br>Reinforcement learning, computer vision, agent design and a personal learning journey.</td>
  </tr>
</table>

### Applied project case studies

The first three projects show the applied side of my work: making an analytical agent more reliable, evaluating a recommendation system and keeping a data pipeline running. The model-training and inference studies appear in the [section below](#ai-engineering-and-model-training).

### [Russell's BaseAgent — reliable analytical AI agents](https://github.com/xqzr2000/Russells_BaseAgent)

**AI engineering · tool use · evaluation · reproducibility**

Working with AI coding agents, we developed a reusable Python agent framework with specialist agents, tool validation, memory management, logging, and a web chat interface. The main question is not just whether an agent can answer an analytical question, but **whether it can do so consistently and explainably**.

On the 450-question DABStep benchmark, five measured versions improved accuracy from **51.1% to 79.3%** (the final figure is the mean of two runs). Repeating an unchanged version revealed 42 questions whose outcomes flipped; changes to the tools and checks brought that down to **16**. The later improvement was as much about consistency as raw accuracy.

**Now in progress:** the same agent on the 135 SQLite questions of Spider 2.0-Lite, a text-to-SQL benchmark where it must find the right tables and columns before writing a query. The questions were split into 45 dev and 90 held-out before any run, so the final score shows whether the improvements carry over to databases the agent never saw. No result is claimed yet.

[Benchmark results and limitations](https://github.com/xqzr2000/Russells_BaseAgent/blob/main/showcase/02-dabstep/RESULTS.md) · [Reproducible walkthrough](https://github.com/xqzr2000/Russells_BaseAgent/blob/main/showcase/02-dabstep/DABStep_Walkthrough.ipynb) · [Project showcase](https://github.com/xqzr2000/Russells_BaseAgent/tree/main/showcase)

### [SideKick — applied data science for digital products](https://github.com/xqzr2000/YouTube-SideKick)

**Applied ML · recommendation systems · labeling · experimentation**

SideKick started as a YouTube recommender: a local pipeline and Chrome side panel that suggests what to watch next based on a viewer's interests rather than popularity alone. I built an evaluation process around **846 manually assigned relevance labels**, compared embeddings, ranking models, and simpler baselines, and kept the simpler ranking approach when learned models failed to improve held-out results.

In a comparison covering **seven current videos**, **66%** of SideKick's top-ten recommendations were labeled good, versus **49%** of YouTube's first ten. This is a small offline comparison—not evidence of a general improvement for all users. The repository explains the experimental design and limitations.

**Now in progress:** SQL analysis of synthetic panel events, to work out what a trustworthy click rate is. A test of the ranking methods on public data is planned next. No result is claimed yet.

[Ranking experiments](https://github.com/xqzr2000/YouTube-SideKick/blob/main/reports/E4-ranker.md) · [Benchmark plan](https://github.com/xqzr2000/YouTube-SideKick/blob/main/docs/benchmark-plan.md) · [Walkthrough](https://github.com/xqzr2000/YouTube-SideKick/blob/main/notebooks/YouTube_SideKick_Project_Walkthrough.ipynb) · [Development and AI-use log](https://github.com/xqzr2000/YouTube-SideKick/blob/main/docs/devlog.md)

### [Russell's Scout — automated data collection and operations](https://github.com/xqzr2000/russells-scout)

**Python · PostgreSQL · ETL · scheduling · monitoring**

Scout collects job postings, normalizes and deduplicates records, scores relevance, and produces regular reports. The data-collection scripts run on schedules without spending LLM tokens; a constrained coding agent helps maintain and repair them.

During a documented week of unattended operation, Scout completed **14/14 scheduled sweeps, seven digests, and seven backups**. Its value as a portfolio project is the full operational loop: getting useful data into a database, handling failures, and keeping the pipeline running after the initial prototype.

[Operational results](https://github.com/xqzr2000/russells-scout/blob/main/docs/phase2-results.md) · [Architecture](https://github.com/xqzr2000/russells-scout/blob/main/docs/architecture-plan.md) · [Walkthrough](https://github.com/xqzr2000/russells-scout/blob/main/notebooks/Russells_Scout_Project_Walkthrough.ipynb)

## Additional experiments and lessons

The headline numbers are only part of the story. These smaller investigations document what changed, what did not, and what our measurements can support.

| Question | Evidence | What I learned |
| --- | --- | --- |
| Can an evaluator's errors be measured and reduced? | [CMU A2 adaptation](https://github.com/xqzr2000/cmu-11-768-assignment-2): macro-MCC **0.5235 → 0.8726** on 110 public seed runs | An evaluation system itself needs failure analysis and testing. |
| What is the memory–speed cost of requesting CPU expert layers? | [Qwen4 M2](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/results/m2_20261222T194723Z_731d00/README.md): **3,354 MiB less highest sampled GPU memory**, but median decode **106.74 → 72.27 tokens/s** | The configuration trade-off is measurable; exact final tensor placement was not traced. |
| Is reserved context capacity the same as processing longer prompts? | [Qwen4 M3](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/results/m3_20261223T024704Z_cf433b/README.md): configuring **4K → 8K** with the same **299 tokens** added **100 MiB** at readiness | Separate reserved cache capacity from actual prompt-processing cost. |

## AI engineering and model training

The applied case studies focus on useful systems. The work below explores their foundations: training Transformer models, understanding inference on larger architectures, and learning how tool-using agents behave under evaluation. The progression from **CS336 model training → Qwen4 inference experiments → applied AI systems** is part of how I learn. These are **independent learning projects**, not claims of official course enrollment or course-equivalent grading.

| Project | What it demonstrates |
| --- | --- |
| [Stanford CS336 Llama Adaptation](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) | Trained three models from random weights, in a learn → practice → challenge sequence. A **22.7M**-parameter Transformer on TinyStories, then a **124.7M**-parameter Llama-style model on **10B FineWeb-Edu tokens** (**31.19%** HellaSwag against **29.65%** for GPT-2 124M; SST-5 fine-tune level with GPT-2 124M). Then a **1.38B**-parameter model on 6.93B ClimbMix tokens on an 8×H100 Modal node, reaching **DCLM CORE 0.2584** against GPT-2 XL's 0.2565 (one run, inside the spread of identical runs, so *level with*, not *better than*). After SFT and DPO, both chat models are [released on Hugging Face](https://huggingface.co/xqzr200/Llama-CS336-Track3-1.4B-SFT). Track 3 cost **USD 156.10** on Modal. [Training results](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation/blob/main/CS336_Colab/README.md) · [Track 3](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation#3-track-3-a-gpt-2-xl-level-model) · [Chat notebook](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation/blob/main/notebooks/Track3_Chat.ipynb). |
| [Qwen4-35B-A3B on Colab A100](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100) | **Complete (December 2026).** Building on my earlier CS336 study of a 1.38B dense Transformer, we explored Qwen4's sparse MoE routing, hybrid attention, quantized weights, and inference memory. The first **Ollama + Gradio** chat was a qualitative hosting milestone; controlled **`llama.cpp`** experiments then tested predictions on Colab A100s. In M2, requesting eight CPU expert layers saved **3,354 MiB of highest sampled GPU memory**, with median decode changing **106.74 → 72.27 tokens/s** (exact tensor placement unverified). In M3, 4K → 8K configured context added **100 MiB** at readiness for the same 299-token prompt. M4 reconstructed the evidence on CPU, with **119 archive file digests verified** and documented corrections from independent review. The project also documents the human–AI collaboration workflow behind the study. [Illustrated walkthrough](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/notebooks/README.md) · [Synthesis](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/docs/M4_SYNTHESIS.md) · [Independent review](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/results/m4_review/README.md). |
| [CMU 11-768 A1 — Agent sandbox](https://github.com/xqzr2000/cmu-11-768-assignment-1) | Built a reusable Docker sandbox and studied agent tools, context compaction, and code-repair evaluation. |
| [CMU 11-768 A2 — Evaluating agents](https://github.com/xqzr2000/cmu-11-768-assignment-2) | Improved a visualization-agent evaluator, documented false positives and negatives, and tested its limits. [Report](https://github.com/xqzr2000/cmu-11-768-assignment-2/blob/main/report.pdf). |
| [CMU 11-768 A3 — Agent reinforcement learning](https://github.com/xqzr2000/cmu-11-768-assignment-3) | Implemented RL training components and post-trained Qwen3.5-4B using Modal H100s; on 50 TextCraft tasks, measured **14% → 68% pass@4** for base versus the step-41 adapter. [Report](https://github.com/xqzr2000/cmu-11-768-assignment-3/blob/main/docs/Report.md). |
| [Mario Ops](https://github.com/xqzr2000/Mario_Ops) | **Complete (December 2026)**, my first reinforcement-learning project. Compared Double DQN training and screenshot-driven vision agents in Super Mario Bros. The latest experiment records **two consecutive World 1-1 finishes**, alongside unsuccessful attempts and controller observations. [Vision-agent experiments](https://github.com/xqzr2000/Mario_Ops/blob/main/Mario_OpenAI/README.md) · [Reflection](https://github.com/xqzr2000/Russell-Study-ML/blob/main/Project_Reflections/Mario_Ops.md). |

## What I'm building next

These are **plans or work in progress**, not completed portfolio results.

1. **An applied SQL and data-quality case study.** lab-data-pipeline (private while it is being built) is a synthetic reconstruction of an analytical laboratory's data workflow: instrument records → validation → PostgreSQL → quality-control checks → client reporting. No employer data or code is used. Its first goal is a reproducible, tested data pipeline; a model-based QC experiment can follow.
2. **A broader test of the analytical agent (in progress).** BaseAgent's data analyst is now working on Spider 2.0-Lite's text-to-SQL questions, to assess where the DABStep approach transfers and where it fails. Deployment, monitoring and an A/B test of two harness versions follow, by June 2027.
3. **Ranking methods on public data.** SideKick's next study asks how much training data a learned ranker needs to beat a fixed score, starting with news clicks (MIND-small), then short videos (KuaiRec). It starts in January 2027 at the earliest.
4. **A public portfolio and bounded interactive demo.** Publish project case studies on a portfolio website and offer a safe, reproducible demonstration of Jack, the BaseAgent coordinator. Both are planned and not yet deployed; the repositories, experiment reports, and walkthroughs remain the published evidence.

[SmolOCR](https://github.com/xqzr2000/Russells_SmolOCR), a budget-constrained vision-language OCR training experiment, is still in its setup/planning phase; no trained result is claimed.

## How I work

- **Start with the problem and a baseline.** Define what success means before choosing the model.
- **Treat data and evaluation as engineering work.** Label examples, test assumptions, compare alternatives, and report limitations.
- **Follow failures back to the system.** Inspect logs and trajectories, reproduce mistakes, and test whether a change actually improves outcomes.
- **Make the work inspectable.** Publish walkthrough notebooks, experiment reports, runnable examples, and costs when relevant.
- **Be explicit about AI assistance.** I use coding agents in some projects and document their contributions; project READMEs document my responsibilities and the AI agents' contributions to implementation, analysis, and writing.

**An example of this approach:** My [Qwen4 project](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100) documents the journey from experimental planning to execution, independent review, and release. The reviews caught substantive issues, including [an architecture diagram error](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/agent-handoff/README.md#how-a-correction-travels-from-colab-to-github) and [mistakes in token accounting and cache interpretation](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/results/m4_review/README.md). The published work preserves the evidence, corrections, and limitations alongside the results.

### Who We Are

This is my personal GitHub profile. I use **“I”** when describing my own learning, decisions, and reflections, and **“we”** when referring to the collaborative work between myself and a team of AI agents. This does not mean every contributor participated in every task.

In the Qwen4 project, I defined the learning goals, made GPU-budget and acceptance decisions, and collaborated with the Colab agent on experiments. **ChatGPT** helped develop research plans, design experiments, and explain technical concepts. The **Gemini-powered Colab agent** helped prepare and execute notebooks. **Codex** independently reviewed archived evidence, identified and corrected errors, and prepared repository changes for review.

The AI agents contributed substantial technical implementation, analysis, and writing. My role was to guide the learning direction, question assumptions, evaluate results, and make final decisions. Together, we developed a workflow in which human judgment and AI capabilities complement each other, with our contributions, corrections, and limitations documented openly.

The project's [Who We Are section](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/agent-handoff/README.md#who-we-are) explains our respective roles and shared writing conventions in greater detail.

## Earlier prototypes and learning notes

I also explored product concepts and multi-agent interfaces through [SideBuySide](https://github.com/xqzr2000/SideBuySide_Blitz), [WiseShelf](https://github.com/xqzr2000/Side_Cart_Blitz), [Vibe Coded Shopper](https://github.com/xqzr2000/Vibe_Coded_Shopper), and [Focus Room](https://github.com/xqzr2000/Vibe_Coded_ADHD_Game_Room). My [machine-learning study notebooks and reflections](https://github.com/xqzr2000/Russell-Study-ML) document the lessons behind these projects.

---

**Interested in applied ML, data science, or AI engineering?** Start with the six featured projects above, or explore the three detailed applied case studies. For the model-engineering path, follow [CS336 training](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) into the completed [Qwen4 inference study](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/releases/tag/v1.0.0). Each project links to results, limitations, and a walkthrough.
