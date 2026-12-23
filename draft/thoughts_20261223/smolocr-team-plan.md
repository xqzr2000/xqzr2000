# SmolOCR: working with the agent team

*Draft, December 23, 2026. For [Russells_SmolOCR](https://github.com/xqzr2000/Russells_SmolOCR), which is in setup with no paid runs yet. Follows [agent-handoff.md](agent-handoff.md).*

## What I want
**To learn**
- What vision tokens are, and how the models reason with them
- Whether vision and language models share a latent space
- How to know that a chart, or the exact data in a table, was converted truthfully into markdown. Automated work still needs an independent check

**To improve in the workflow**
- How to plan the work
- How to delegate to each agent for the best output
- How to keep them all on the same page without moving files by hand

**First steps**
- Use what I learned from the Qwen4 project: run PaddleOCR and SmolDocling on Colab first, with the Colab agent
- Save the budget for SmolOCR's training. Ask ChatGPT, Codex and Claude how much of the work Colab can do, to cut the Modal bill

## Who does what (Claude's proposal, not yet agreed)

| Role | Who | Hands over |
| --- | --- | --- |
| Questions, decisions, spending, merging | Russell | A decision in the learning log |
| Planning partner | ChatGPT | A plan pull request |
| Baseline runs | Colab agent | Executed notebook and predictions, saved to the repo |
| Code and tests | Claude | A code pull request |
| Independent checker | Codex, as in Qwen4 | A review, on work it didn't write |

## No files moved by hand
**Rule: if it isn't in the GitHub repo, it doesn't exist.** Agents read from the repo and write back to it. I review and merge; I don't carry files.

- One GitHub issue per task: goal, inputs, expected output, who does it, who checks it, spending limit.
- Colab notebooks go back through *File > Save a copy in GitHub*.
- **To try:** Google's official [Colab CLI](https://github.com/googlecolab/google-colab-cli) (June 2026). It lets agents with a terminal, such as Claude Code and Codex, start a Colab GPU, run a script and download the results. Test it on a T4 with a tiny job before relying on it. I keep the spending approval.

**First test of the workflow:** put the Colab-or-Modal question in one issue. ChatGPT, Codex and Claude each answer it separately, before seeing the others' answers. I decide and log why.

## Colab or Modal? (Claude's first pass)

From SmolOCR's [training-cost.md](https://github.com/xqzr2000/Russells_SmolOCR/blob/main/docs/training-cost.md), total USD 350:

| Lines | Planned (USD) | Colab? |
| --- | --- | --- |
| Baselines on 50 crops | 0 | Yes, start here |
| Smoke test, data prep, evaluation | 45 | Probably |
| Stage 1, Stage 2, ablation | 260 | Only if a timing test supports it |
| Reserve | 45 | – |

- Moving everything except training saves at most about USD 45. The real money is in training.
- Rates, all approximate, at about USD 0.10 per compute unit:
  - A100 40 GB: about USD 0.53 an hour from [users' reports](https://news.sulat.com/2026/11/22/google-ai-ultra-colab-credits/), but my own Qwen4 run logged 9.59 units an hour, or about USD 0.96
  - H100: about USD 1.80 an hour from [users' reports](https://fastero.com/blog/google-colab-gpu), Pro+ plan only since August 2026, against USD 4.75 planned on Modal
  - Google doesn't publish these rates, and users report increases since late October
- Risks on Colab: no guaranteed GPU, and sessions can end. Training there needs tested checkpoint and resume first.
- **Decide with a measurement:** in Phase 2, run the same short training job on Colab and on Modal, and compare cost per 1M samples.
- Speed comparisons (crops per second) must all use the same GPU.

## Do the two models share a latent space? (how SmolOCR can test it)
SigLIP2 and SmolLM2 are trained separately, so their spaces don't start out matched. The connector learns to translate from one to the other. Possible checks, all small enough for Colab:

1. Take the image vectors after the connector and find the nearest word embeddings, before and after Stage 1.
2. Compare how similar the image and text representations are, layer by layer.
3. Shuffle the image vectors and see how much the output breaks (already planned in SmolOCR's study notes).

Write a prediction before each one.

## Still open
- [ ] Agree the roles, especially Codex as the checker
- [ ] Who checks the checker? Test the verifier on tables with known answers and planted errors, then on real conversions checked by hand. Report the errors it misses as well as its false alarms
- [ ] Which Colab plan to use, and whether it includes an H100
