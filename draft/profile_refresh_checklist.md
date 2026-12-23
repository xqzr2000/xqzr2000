# GitHub profile refresh — review checklist (draft)

This is a companion to [the proposed profile README](profile_README_proposal.md). It records suggested changes **outside** the profile README. Nothing in this checklist has been applied to other repositories or to the GitHub profile's pinned repositories.

## Proposed short repository descriptions

These should be checked against the latest results immediately before applying them in each repository's **About** settings.

| Repository | Proposed description |
| --- | --- |
| [Russells_BaseAgent](https://github.com/xqzr2000/Russells_BaseAgent) | Python agent framework with tool validation, specialist agents, and reproducible evaluation; DABStep accuracy improved from 51.1% to 79.3%. |
| [russells-scout](https://github.com/xqzr2000/russells-scout) | Scheduled Python/PostgreSQL job-data pipeline with extraction, deduplication, monitoring, reports, and agent-assisted maintenance. |
| [Stanford-CS336-Llama-Adaptation](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) | Three from-scratch Transformer training tracks (22.7M, 124.7M, 1.38B), reproducible evaluation, and released chat models. |
| [Qwen4-35B-A3B-Colab-A100](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100) | Completed Qwen4 architecture and inference study on Colab A100, with measured memory/speed trade-offs and independent review. |
| [Russells_SmolOCR](https://github.com/xqzr2000/Russells_SmolOCR) | Planned budget-constrained OCR vision-language model experiment; Phase 0 setup, with training and baseline comparison still ahead. |

## Proposed repository topics

- **BaseAgent:** `ai-agents`, `llm-evaluation`, `python`, `tool-calling`, `data-analysis`
- **Scout:** `data-engineering`, `postgresql`, `etl`, `automation`, `python`
- **CS336:** `transformers`, `language-modeling`, `pytorch`, `llm-training`, `reproducible-research`
- **Qwen4:** `mixture-of-experts`, `llm-inference`, `llama-cpp`, `google-colab`, `model-evaluation`
- **SmolOCR:** `ocr`, `vision-language-model`, `multimodal-learning`, `pytorch`

Topics are suggestions, not confirmed GitHub changes. Retain existing useful topics rather than replacing them indiscriminately.

## Proposed six pinned repositories

1. [Russells_BaseAgent](https://github.com/xqzr2000/Russells_BaseAgent) — reliable agent systems and evaluation
2. [YouTube-SideKick](https://github.com/xqzr2000/YouTube-SideKick) — applied ML and product experimentation
3. [russells-scout](https://github.com/xqzr2000/russells-scout) — operational data engineering
4. [Stanford-CS336-Llama-Adaptation](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) — model training from scratch
5. [Qwen4-35B-A3B-Colab-A100](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100) — measured inference experiments
6. [Mario_Ops](https://github.com/xqzr2000/Mario_Ops) — reinforcement learning, vision agents, and a personal learning story

The current pinned order was not verified; this is a proposal for manual review in GitHub's **Customize your pins** interface.

## Suggested review sequence

1. Read the [full profile README proposal](profile_README_proposal.md), especially its opening results table and first-person / collaborative phrasing.
2. Confirm every benchmark metric and caveat still matches its linked source before publication.
3. If approved, replace **root** `README.md` with the proposed content, removing its draft-only HTML comment. This is a **separate change**; the current profile is untouched.
4. Apply or adjust the short descriptions and topics repository-by-repository.
5. Review and arrange pinned repositories directly on the GitHub profile.

## Human–AI authorship

This draft follows the profile's **Who We Are** convention: **“I”** describes Russell's own learning, decisions, and personal reflections; **“we”** describes collaborative work with AI agents. ChatGPT prepared the proposed restructuring and companion checklist from the current GitHub README and project evidence. Russell will review and make the publication decision.
