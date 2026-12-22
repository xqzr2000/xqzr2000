# 2026, looking back

*Written December 20, 2026, the evening Track 3 was released. Mainly for me, to read again next December.*

## Where it really started

This didn't start in January 2026. It started in January 2025, when I bought a Mac. The plan was modest: sharpen my SQL and Python, then apply to the Master of Data Science program at Pitt. I started the program in fall 2025, and one step led to the next, all the way here.

## The year in dates

My study notes put a date on every entry, so I don't have to trust my memory about how far I came.

| When | What |
| --- | --- |
| Fall 2025 | My first Jupyter notebooks, in Yurko's Introduction to Data-Centric Computing at Pitt |
| Jan 5 | First entry in my [Math for Data Science notes](https://github.com/xqzr2000/Russell-Study-ML/blob/main/Math4DS_Notes_Done.ipynb) |
| Feb 25 | Started [Math for Machine Learning](https://github.com/xqzr2000/Russell-Study-ML/blob/main/Math4ML_Notes_Done.ipynb) |
| Mar 6 | My first backpropagation demo, a network from layer 0 to layer 3 |
| May 3 | "Attention Is All You Need" in my [Token Monster notes](https://github.com/xqzr2000/Russell-Study-ML/blob/main/Token_Monster_Notes_first_half.ipynb); my first Transformer block the next day |
| Jul 14 | The first flag run in Super Mario Bros. from a model I trained myself |
| Aug 5 | Mario on AWS: an EC2 builder, a Docker image, a smoke test, the image in ECR |
| Summer | TypeScript, HTML, CSS and SVG in Oney's Practical JavaScript: From Scratch to React Specialization (Michigan, on Coursera) |
| Sep – Oct | Pitt Blitz prototypes, then [BaseAgent](https://github.com/xqzr2000/Russells_BaseAgent) (Oct 5), the CMU 11-768 assignments and [Scout](https://github.com/xqzr2000/russells-scout) |
| Nov | [YouTube-SideKick](https://github.com/xqzr2000/YouTube-SideKick); a week of RL post-training on Modal H100s (CMU 11-768 A3, Nov 9–15); CS336 starts Nov 13: the 22.7M TinyStories model by Nov 18, then the 124.7M model to 10B tokens on a Colab L4 by Nov 28 |
| Dec 6 | [CS336](https://github.com/xqzr2000/Stanford-CS336-Llama-Adaptation) Tracks 1 and 2 complete: the 124.7M model beats GPT-2 124M on HellaSwag, and its SST-5 fine-tune matches it |
| Dec 13 | DABStep closed: my agent went from 51.1% to 79.3% over five versions |
| Dec 15 | My first animated SVG with the help of Claude: SideKick's long Mermaid pipeline chart [redrawn](https://github.com/xqzr2000/YouTube-SideKick/blob/main/docs/img/pipeline-light.svg) from its real stage counts |
| Dec 18 | [Mario_Ops](https://github.com/xqzr2000/Mario_Ops) called complete, with its [reflection](https://github.com/xqzr2000/Russell-Study-ML/blob/main/Project_Reflections/Mario_Ops.md) |
| Dec 19–20 | Track 3, in one 24-hour push: a 1.38B model from random weights to GPT-2 XL's CORE score on 8×H100s, then SFT and DPO, and both chat models [on Hugging Face](https://huggingface.co/xqzr200/Llama-CS336-Track3-1.4B-SFT). USD 156.10. |
| Dec 20 | That evening, [Qwen4-35B-A3B](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100) self-hosted on a Colab A100, answering in my own Gradio chat |

From my first backpropagation demo to a 1.4B model of my own on Hugging Face: about nine and a half months. From the first CS336 commit to that release: five weeks.

## What was hard

**Memory.** I'm a working professional, and I can't memorize new knowledge the way I could when I was much younger. That is the honest part. But this is also the year AI entered our lives. I started to write "we" in my repos, because we really did the work together, and that is what made the journey so fruitful. The notes with a date on every entry are part of the answer too: what I can't hold in my head, I can find again.

**Focus.** I don't have an industry mentor to show me what to do, and the goal is to get hired. So I have to keep revisiting my own thoughts to stay on a practical plan, and to catch myself before I chase my tail. The plans, the devlogs, and the "what I'm missing" lists are how I keep my own direction.

## How I learned to write and explain

It started with Jupyter notebooks in Yurko's Introduction to Data-Centric Computing at Pitt, in fall 2025, and it forever changed how I write. I write and run Python in one cell, and the Markdown cell next to it explains what's running. Every walkthrough notebook in my repos still follows that pattern.

From there I picked up Markdown, with LaTeX for the math and Mermaid for diagrams. A `.md` file became the default way I communicate with all the agents: plans, handoffs, devlogs and learning logs.

During the product prototypes, I learned TypeScript, HTML, CSS and SVG in Oney's Practical JavaScript: From Scratch to React Specialization (Michigan, on Coursera, summer 2026). It also showed me why I don't write all the code myself. In TypeScript, one obstacle I can't get past puts the entire project on hold. So the coding agents write most of the code, and I spend my time understanding it and owning the whole project.

Later, in YouTube-SideKick's data pipeline, I noticed that Mermaid turned the pipeline into a long flowchart that was confusing to follow. On December 15 I decided to replace it with my first animated SVG (with help from Claude). Since then, animated SVGs are how I explain a basic workflow or a piece of key knowledge. In the [Qwen4 walkthrough](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/blob/main/notebooks/README.md), SVGs show how a router picks experts, prefill versus decode, and why file size, RAM and VRAM differ.

## Who helped

My mentor at school helped me get comfortable with studying, helped me appeal for a better score, and listened as I shared my progress. My study group gave me school challenges to work through and new ideas to try. The Mario repo, my favourite, started from there.

## No single turning point

I can't point to one turning point. It feels more like I'm in a smooth sea current, just sailing toward the right destination.

## Going into 2027

This year's work, the 24-hour rush included, makes me more confident about next year. In 2027 we start presenting me to future employers. I'm excited to show them this journey, and what I can do for them.

There's still more to learn: text-to-SQL with Spider, deploying and monitoring the agent, an A/B test, MoE with Qwen4, and SmolOCR. The plan is written down, and I know how I got here.
