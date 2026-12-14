# Hi, I’m Russell

I’m a data science student at Pitt. I design experiments and build agents that gather and analyze data.

[Current work](#current-work-and-whats-next) · [Study notebooks and reflections](#study-notebooks-and-reflections)

## Applied data science

- **Data-analysis agent on DABStep (Russell’s BaseAgent).** My agent answered all 450 questions of the DABStep benchmark unattended, and I improved it over five measured versions, from 51.1% to 79.3% correct (mean of two runs). Running the same code twice showed that a single score was mostly noise, so the last version changed the tools until the slips I found in the logs could no longer happen silently. That cut the questions that flipped between two runs from 42 to 16. Each full run cost about $1.50. [Results](https://github.com/xqzr2000/Russells_BaseAgent/tree/main/showcase/02-dabstep) · [Walkthrough](https://github.com/xqzr2000/Russells_BaseAgent/blob/main/showcase/02-dabstep/DABStep_Walkthrough.ipynb) · [All seven runs](https://github.com/xqzr2000/Russells_BaseAgent/blob/main/showcase/02-dabstep/RESULTS.md)
- **Data-visualization agent evaluation (CMU 11-768 A2).** In this independent course adaptation, I used human labels and an error taxonomy to diagnose the evaluator’s mistakes. The final evaluator scored 0.8726 macro-MCC on 110 public seed runs, up from 0.5235 at baseline. [Repository](https://github.com/xqzr2000/cmu-11-768-assignment-2) · [Final report](https://github.com/xqzr2000/cmu-11-768-assignment-2/blob/main/report.pdf) · [Walkthrough](https://github.com/xqzr2000/cmu-11-768-assignment-2/blob/main/notebooks/CMU_11_768_Assignment_2_Project_Walkthrough.ipynb)
- **YouTube-SideKick.** A recommendation engine with hand-labeled data, offline ranking experiments, and a Chrome side panel. In a seven-video comparison, 66% of SideKick’s top-ten suggestions and 49% of YouTube’s were labeled good. [Repository](https://github.com/xqzr2000/YouTube-SideKick) · [Ranking experiments](https://github.com/xqzr2000/YouTube-SideKick/blob/main/reports/E4-ranker.md)
- **Russell’s Scout.** A scheduled pipeline that collects, deduplicates, and scores Vancouver job postings and stores them in PostgreSQL. It completed 14 sweeps, seven digests, and seven backups in a week of unattended operation, and an agent on a timer now repairs its scrapers for about $2 a month. [Repository](https://github.com/xqzr2000/russells-scout) · [Walkthrough](https://github.com/xqzr2000/russells-scout/blob/main/notebooks/Russells_Scout_Project_Walkthrough.ipynb) · [Run results](https://github.com/xqzr2000/russells-scout/blob/main/docs/phase2-results.md)

## Current work and what's next

- **Next: text-to-SQL.** With DABStep closed, my agent moves on to the SQLite part of Spider 2.0-Lite, where it has to find the right tables and columns before it writes a query. It is also a test of whether the DABStep harness carries over to new data. After Spider, my agent meets the new version of DABStep on questions it hasn’t seen, with a Kaggle Playground competition in the meantime if that version isn’t out yet. Then comes deployment, monitoring, and an A/B test of two harness versions, with Jack, BaseAgent’s coordinator, at a public URL by June 2027.
- **Walkthrough notebooks.** I’ve reworked the A1 and A2 walkthroughs so I can explain each project from them, and their READMEs now link the assignments to each other and to the DABStep work. A3 is next. A3 and SmolOCR will each get a Cloud Walker notebook on renting GPUs from Modal: what it cost, what broke, and what I’d do differently.
- **Russell’s Scout, Phase 4.** I label postings on my phone, and the matching rules are measured against my labels. Next comes a quarterly report on what Vancouver data jobs ask for.
- **Planning: [SmolOCR](https://github.com/xqzr2000/Russells_SmolOCR).** My first vision-language model: a budget-limited document OCR model compared with PaddleOCR-VL. No model has been trained yet.

## Agent systems and model training

- **Russell’s BaseAgent.** A reusable Python ReAct framework with a chat room where Jack, a coordinator, hands tasks to specialists: a data scientist that explores data in Jupyter and trains models on a Colab GPU, a data analyst built on DABStep, and a chess coach. Each task the agent takes on is documented in the showcase, with every failure and the change that fixed it. [Repository](https://github.com/xqzr2000/Russells_BaseAgent) · [Showcase](https://github.com/xqzr2000/Russells_BaseAgent/tree/main/showcase)
- **Agent harness (CMU 11-768 A1).** An independent course adaptation using a Docker sandbox to study tool design, context compaction, and token usage. [Repository](https://github.com/xqzr2000/cmu-11-768-assignment-1)
- **Language modeling from scratch (CS336 adaptation).** I trained a 22.7M-parameter Transformer on TinyStories and a 124.7M-parameter Llama-style model on 10B FineWeb-Edu tokens, which scored 31.19% on HellaSwag against 29.65% for OpenAI’s GPT-2 124M. Fine-tuned for SST-5 sentiment classification, it reached 52.2% test accuracy, level with GPT-2 124M. A script reproduces each 124.7M release’s result on a CPU. [Repository](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) · [Training results](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation/blob/main/CS336_Colab/README.md)
- **Agent reinforcement learning (CMU 11-768 A3).** An independent course adaptation that post-trained Qwen3.5-4B on Modal H100s. On 50 TextCraft tasks, pass@4 went from 14% for the base model to 68% for the step-41 adapter. [Repository](https://github.com/xqzr2000/cmu-11-768-assignment-3) · [Final report](https://github.com/xqzr2000/cmu-11-768-assignment-3/blob/main/docs/Report.md)
- **Mario Ops.** Cloud experiments with Double DQN in Colab, Codespaces, and AWS, plus a vision model that plays from screenshots. [Repository](https://github.com/xqzr2000/Mario_Ops)

## Product prototypes

- **WiseShelf.** A Pitt Blitz prototype for a unified shopping cart with AI-assisted budgeting. [Repository and demo](https://github.com/xqzr2000/Side_Cart_Blitz)
- **SideBuySide.** A Chrome side-panel shopping shelf that collects product cards from retailer pages. [Repository and demo](https://github.com/xqzr2000/SideBuySide_Blitz)
- **Vibe Coded Shopper.** A terminal-based shopping group chat that experiments with different agent personalities. [Repository](https://github.com/xqzr2000/Vibe_Coded_Shopper)
- **Focus Room.** An educational two-agent chat prototype for ADHD screening conversations and researching attention-training resources. [Repository](https://github.com/xqzr2000/Vibe_Coded_ADHD_Game_Room)

## Study notebooks and reflections

My study repository collects the notebooks and longer notes on what I’ve learned and what I’m working to improve. [Notebook index](https://github.com/xqzr2000/Russell-Study-ML/blob/main/README.md#study-notes) · [Learning gaps](https://github.com/xqzr2000/Russell-Study-ML/blob/main/README.md#1-what-im-missing) · [Plan to fall 2027](https://github.com/xqzr2000/Russell-Study-ML/blob/main/README.md#3-order-to-fall-2027) · [Reflection on AI-assisted development](https://github.com/xqzr2000/Russell-Study-ML/blob/main/README.md#4-no-seriously-did-you-write-the-code)
