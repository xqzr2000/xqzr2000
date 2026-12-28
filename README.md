# Hi, I'm Russell

I'm a Master of Data Science student at the University of Pittsburgh. I build systems that collect and analyze data, test competing approaches, and turn the results into useful tools.

My interest sits where **data science meets AI engineering**: understanding the problem, establishing a baseline, measuring what works, and making the system reliable enough to use. I also bring 15 years of experience designing and operating data systems for analytical laboratories. That experience shaped how I think about data quality, automation, and decisions that depend on trustworthy results. It also leads to my main project now: a [lab data pipeline](https://github.com/xqzr2000/lab-data-pipeline) that checks water-test results and says when a test can't answer the question.

My projects connect three parts of that work: **training models to understand their foundations (CS336)**, **studying how larger models behave during inference (Qwen4)**, and **building useful, measurable systems around models (BaseAgent, SideKick, and Scout)**. Across all three, I try to keep the question, baseline, evidence, and limitations visible.

I build these projects with a team of agents, who write most of the code. [Here is what that shows about me](#who-we-are).

**Start here:** [Featured projects](#featured-projects) · [Selected results](#selected-results) · [Model training and inference](#ai-engineering-and-model-training) · [How I work](#how-i-work) · [What I'm building next](#what-im-building-next)

> <a href="https://xqzr2000.github.io/ask-jack/"><img src="https://xqzr2000.github.io/ask-jack/jack-icon.png" width="36" height="36" align="absmiddle" alt="Ask Jack" /></a> **Short on time? [Ask Jack instead](https://xqzr2000.github.io/ask-jack/)**: ready-made cards with the results, pictures and caveats of `BaseAgent`, `Mario Ops` and `Stanford CS336`.
> Pick a card:
> - [📈 BaseAgent: did it really get better?](https://xqzr2000.github.io/ask-jack/?q=Walk+me+through+BaseAgent%3A+did+the+agent+really+get+better%3F)
> - [🍄 Mario Ops main finding](https://xqzr2000.github.io/ask-jack/?q=Walk+me+through+Mario+Ops%3A+what+was+the+main+finding%3F)
> - [🤗 CS336 22.7M to 1.38B](https://xqzr2000.github.io/ask-jack/?q=Walk+me+through+CS336%3A+how+did+the+3+tracks+scale+from+22.7M+to+1.38B%3F)

## Featured projects

These four projects show the applied side of my work: building a regulated lab data pipeline, making an analytical agent more reliable, evaluating a recommendation system, and keeping a data pipeline running. The model-training and inference studies that inform that work appear below.

### 1. [Lab data pipeline: water-quality validation, QC, and reporting](https://github.com/xqzr2000/lab-data-pipeline)

**Python · PostgreSQL · SQL views · data quality · automated testing**

A three-layer PostgreSQL pipeline (`raw`, `validated`, `reporting`) that takes raw water-test records to a compliance and turnaround report. It checks each row against database and quality rules, routes bad records to a quarantine queue with a plain reason, holds only the results affected by a failed batch QC check, and reports elevated `<LOR` detection limits as **inconclusive** rather than a pass. Groups with fewer than five results are suppressed in the compliance view.

**Working today (synthetic data, 50 automated tests):** full ingest-to-report path using Health Canada drinking-water limits and deliberate synthetic errors, with no proprietary or confidential material. **Next (planned, not built yet):** a reviewer step for reruns and two-person releases, loading a real public BC water-quality download, and a Power BI dashboard.

[Walkthrough notebook](https://github.com/xqzr2000/lab-data-pipeline/blob/main/notebooks/01_v1_walkthrough.ipynb) · [Design decisions](https://github.com/xqzr2000/lab-data-pipeline/blob/main/docs/decisions.md) · [Architecture](https://github.com/xqzr2000/lab-data-pipeline/blob/main/docs/architecture.md) · [Roadmap](https://github.com/xqzr2000/lab-data-pipeline/blob/main/docs/roadmap.md)

### 2. [Russell's BaseAgent — reliable analytical AI agents](https://github.com/xqzr2000/Russells_BaseAgent)

**AI engineering · tool use · evaluation · reproducibility**

I built a reusable Python agent framework with specialist agents, tool validation, memory management, logging, and a web chat interface. The main question is not just whether an agent can answer an analytical question, but **whether it can do so consistently and explainably**.

On the 450-question DABStep benchmark, five measured versions improved accuracy from **51.1% to 79.3%** (the final figure is the mean of two runs). Repeating an unchanged version revealed 42 questions whose outcomes flipped; changes to the tools and checks brought that down to **16**. The later improvement was as much about consistency as raw accuracy.

**Spider 2.0-Lite, closed December 23:** the same agent on the 135 SQLite questions of a text-to-SQL benchmark, where it must find the right tables and columns before writing a query. On the 45 questions we worked with, it went from **78% to 89%** over four versions. On 90 held-out questions about databases it had never seen, the gain **did not show** (53.5 correct before, 51.0 after, inside the noise). [Spider results](https://github.com/xqzr2000/Russells_BaseAgent/blob/main/showcase/03-spider/RESULTS.md)

[Benchmark results and limitations](https://github.com/xqzr2000/Russells_BaseAgent/blob/main/showcase/02-dabstep/RESULTS.md) · [Reproducible walkthrough](https://github.com/xqzr2000/Russells_BaseAgent/blob/main/showcase/02-dabstep/DABStep_Walkthrough.ipynb) · [Project showcase](https://github.com/xqzr2000/Russells_BaseAgent/tree/main/showcase)

### 3. [SideKick — applied data science for digital products](https://github.com/xqzr2000/YouTube-SideKick)

**Applied ML · recommendation systems · labeling · experimentation**

SideKick started as a YouTube recommender: a local pipeline and Chrome side panel that suggests what to watch next based on a viewer's interests rather than popularity alone. I built an evaluation process around **846 manually assigned relevance labels**, compared embeddings, ranking models, and simpler baselines, and kept the simpler ranking approach when learned models failed to improve held-out results.

In a comparison covering **seven current videos**, **66%** of SideKick's top-ten recommendations were labeled good, versus **49%** of YouTube's first ten. This is a small offline comparison—not evidence of a general improvement for all users. The repository explains the experimental design and limitations.

**Now in progress:** SQL analysis of synthetic panel events, to work out what a trustworthy click rate is. A test of the ranking methods on public data is planned next. No result is claimed yet.

[Ranking experiments](https://github.com/xqzr2000/YouTube-SideKick/blob/main/reports/E4-ranker.md) · [Benchmark plan](https://github.com/xqzr2000/YouTube-SideKick/blob/main/docs/benchmark-plan.md) · [Walkthrough](https://github.com/xqzr2000/YouTube-SideKick/blob/main/notebooks/YouTube_SideKick_Project_Walkthrough.ipynb) · [Development and AI-use log](https://github.com/xqzr2000/YouTube-SideKick/blob/main/docs/devlog.md)

### 4. [Russell's Scout — automated data collection and operations](https://github.com/xqzr2000/russells-scout)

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
| What is the memory–speed cost of a CPU expert-layer request? | [Qwen4 M2](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/results/m2_20261222T194723Z_731d00/README.md): **3,354 MiB less highest sampled GPU memory**, but median decode **106.74 → 72.27 tokens/s** | A configuration-level trade-off is measurable even when final tensor placement is not traced. |
| Is reserving context capacity the same as processing a longer prompt? | [Qwen4 M3](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/results/m3_20261223T024704Z_cf433b/README.md): **4K → 8K** with the same **299 tokens** added **100 MiB** at readiness | Separate reserved cache capacity from the cost of actual token processing. |

## AI engineering and model training

The featured projects focus on useful systems. The work below explores their foundations: training Transformer models, understanding inference on larger architectures, and learning how tool-using agents behave under evaluation. The progression from **CS336 model training → Qwen4 inference experiments → applied AI systems** is part of how I learn. These are **independent learning projects**, not claims of official course enrollment or course-equivalent grading.

| Project | What it demonstrates |
| --- | --- |
| [Stanford CS336 Llama Adaptation](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) | Trained three models from random weights, in a learn → practice → challenge sequence. A **22.7M**-parameter Transformer on TinyStories, then a **124.7M**-parameter Llama-style model on **10B FineWeb-Edu tokens** (**31.19%** HellaSwag against **29.65%** for GPT-2 124M; SST-5 fine-tune level with GPT-2 124M). Then a **1.38B**-parameter model on 6.93B ClimbMix tokens on an 8×H100 Modal node, reaching **DCLM CORE 0.2584** against GPT-2 XL's 0.2565 (one run, inside the spread of identical runs, so *level with*, not *better than*). After SFT and DPO, both chat models are [released on Hugging Face](https://huggingface.co/xqzr200/Llama-CS336-Track3-1.4B-SFT). Track 3 cost **USD 156.10** on Modal. [Training results](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation/blob/main/CS336_Colab/README.md) · [Track 3](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation#3-track-3-a-gpt-2-xl-level-model) · [Chat notebook](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation/blob/main/notebooks/Track3_Chat.ipynb). |
| [Qwen4-35B-A3B on Colab A100](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100) | **Complete (December 2026).** Building on my earlier CS336 study of a 1.38B dense Transformer, we explored Qwen4's sparse MoE routing, hybrid attention, quantized weights, and inference memory. The first **Ollama + Gradio** chat was a qualitative hosting milestone; controlled **`llama.cpp`** experiments then tested predictions on Colab A100s. In M2, requesting eight CPU expert layers saved **3,354 MiB of highest sampled GPU memory**, with median decode changing **106.74 → 72.27 tokens/s** (exact tensor placement unverified). In M3, 4K → 8K configured context added **100 MiB** at readiness for the same 299-token prompt. M4 reconstructed the evidence on CPU, with **119 archive file digests verified** and documented corrections from independent review. The project also documents the human–AI collaboration workflow behind the study. [Illustrated walkthrough](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/notebooks/README.md) · [Synthesis](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/docs/M4_SYNTHESIS.md) · [Independent review](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/results/m4_review/README.md). |
| [CMU 11-768 A1 — Agent sandbox](https://github.com/xqzr2000/cmu-11-768-assignment-1) | Built a reusable Docker sandbox and studied agent tools, context compaction, and code-repair evaluation. |
| [CMU 11-768 A2 — Evaluating agents](https://github.com/xqzr2000/cmu-11-768-assignment-2) | Improved a visualization-agent evaluator, documented false positives and negatives, and tested its limits. [Report](https://github.com/xqzr2000/cmu-11-768-assignment-2/blob/main/report.pdf). |
| [CMU 11-768 A3 — Agent reinforcement learning](https://github.com/xqzr2000/cmu-11-768-assignment-3) | Implemented RL training components and post-trained Qwen3.5-4B using Modal H100s; on 50 TextCraft tasks, measured **14% → 68% pass@4** for base versus the step-41 adapter. [Report](https://github.com/xqzr2000/cmu-11-768-assignment-3/blob/main/docs/Report.md). |
| [Mario Ops](https://github.com/xqzr2000/Mario_Ops) | **Complete (December 2026)**, my first reinforcement-learning project. Compared Double DQN training and screenshot-driven vision agents in Super Mario Bros. In 21 controlled games on World 1-1, GPT-6.3 Astra reached the flag in **5 of 9** and two smaller models in **0 of 12**. The model mattered; the in-game notes showed no measurable gain. [Vision-agent experiments](https://github.com/xqzr2000/Mario_Ops/blob/main/Mario_OpenAI/README.md) · [Reflection](https://github.com/xqzr2000/Russell-Study-ML/blob/main/Project_Reflections/Mario_Ops.md). |

## What I'm building next

These are **plans or work in progress**, not completed portfolio results.

1. **Lab data pipeline next steps (in progress, my main project now).** With the v1 synthetic ingest-to-report pipeline working in PostgreSQL, next comes a reviewer step for held results (reruns and two-person releases), loading a real public BC water-quality download, and a Power BI dashboard.
2. **Teaching the analytical agent lab judgment.** With DABStep and Spider 2.0-Lite closed, BaseAgent's next task is learning how I judge laboratory data: when a result can be trusted, and when it needs checking first. The agent will answer the same questions without and with that judgment, with some questions held back, to measure what it adds.
3. **Ranking methods on public data.** SideKick's next study asks how much training data a learned ranker needs to beat a fixed score, starting with news clicks (MIND-small), then short videos (KuaiRec). It starts in January 2027 at the earliest.
4. **Ask Jack.** [Ask Jack](https://xqzr2000.github.io/ask-jack/) is live with three projects today (BaseAgent, Mario Ops and CS336). Adding more project cards is paused for now while I focus on the projects above.

[SmolOCR](https://github.com/xqzr2000/Russells_SmolOCR), a budget-constrained vision-language OCR training experiment, is still in its setup/planning phase; no trained result is claimed.

## How I work

- **Start with the problem and a baseline.** Define what success means before choosing the model.
- **Treat data and evaluation as engineering work.** Label examples, test assumptions, compare alternatives, and report limitations.
- **Follow failures back to the system.** Inspect logs and trajectories, reproduce mistakes, and test whether a change actually improves outcomes.
- **Make the work inspectable.** Publish walkthrough notebooks, experiment reports, runnable examples, and costs when relevant.
- **Be explicit about AI assistance.** Agents write most of the code in these projects; project READMEs document my responsibilities and the AI agents' contributions to implementation, analysis, and writing.

**An example of this approach:** My [Qwen4 project](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100) documents the journey from experimental planning to execution, independent review, and release. The reviews caught substantive issues, including [an architecture diagram error](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/agent-handoff/README.md#how-a-correction-travels-from-colab-to-github) and [mistakes in token accounting and cache interpretation](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/results/m4_review/README.md). The published work preserves the evidence, corrections, and limitations alongside the results.

### Who We Are

We are Russell and a team of agents: ChatGPT, Codex, Claude, Antigravity and the Gemini-powered Colab agent. The agents write most of the code, so coding doesn't hold a project up. For my own coding, see my [study notes](https://github.com/xqzr2000/Russell-Study-ML), or ask me in an interview.

What these projects show is project experience:

- **Seeing the whole picture.** I decide what to build, in what order, and what counts as done. In [CS336](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) we went from a 22.7M model to 124.7M, then 1.38B.
- **Choosing which details to learn.** I can't go deep on everything, so I pick. In [Qwen4](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100) I focused on mixture of experts and hybrid attention, and stopped when another tool wouldn't have taught me more.
- **Putting computing power to work with a team of agents.** Together we use local and cloud machines, from my own Ubuntu server to AWS and Modal Labs. Most of this was out of my reach before.

I set the budgets, question the results and make the final decisions, and I answer for them.

**Our cloud experience so far.** We keep "cloud-walker" journals of what we ran, what it cost and what went wrong:

| Platform | What we have done | Record |
| --- | --- | --- |
| **Modal Labs** | Trained a 1.38B model on eight H100s (USD 156.10), and post-trained a 4B model with reinforcement learning on up to four H100s per run (about USD 262) | Cloud-walker: [CS336](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation/blob/main/docs/cloud-walker-Modal.md) · [CMU A3](https://github.com/xqzr2000/cmu-11-768-assignment-3/blob/main/docs/cloud-walker-Modal.md) |
| **AWS** | Set up IAM roles, built and smoke-tested a training container on EC2, pushed it to ECR and shut the machine down. CPU only, no GPU training yet | Cloud-walker: [Mario Ops](https://github.com/xqzr2000/Mario_Ops/blob/main/Mario_AWS/docs/cloud-walker-AWS.md) |
| **Google Colab** | Trained models on T4 and L4 GPUs, and ran a 4-bit 35B model on an A100 | [CS336](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation/blob/main/CS336_Colab/README.md) · [Qwen4](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/notebooks/README.md) |
| **GitHub Codespaces** | Our control room for writing, testing and launching the cloud jobs | Dev containers in most projects |

*Planned, not started: Hugging Face compute, Azure and Google Cloud (GCP).*

I use **“I”** for my own learning and decisions, and **“we”** for work shared with the agents. Who did what differs by project. [Qwen4's Who We Are section](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/agent-handoff/README.md#who-we-are) has the most detailed record, including what the reviews caught.

## Earlier prototypes and learning notes

I also explored product concepts and multi-agent interfaces through [SideBuySide](https://github.com/xqzr2000/SideBuySide_Blitz), [WiseShelf](https://github.com/xqzr2000/Side_Cart_Blitz), [Vibe Coded Shopper](https://github.com/xqzr2000/Vibe_Coded_Shopper), and [Focus Room](https://github.com/xqzr2000/Vibe_Coded_ADHD_Game_Room). My [machine-learning study notebooks and reflections](https://github.com/xqzr2000/Russell-Study-ML) document the lessons behind these projects.

---

**Interested in applied ML, data science, or AI engineering?** Start with one of the four featured projects for applied work. For the model-engineering path, follow [CS336 training](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) into the completed [Qwen4 inference study](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/releases/tag/v1.0.0). Each project links to results, limitations, and a walkthrough.
