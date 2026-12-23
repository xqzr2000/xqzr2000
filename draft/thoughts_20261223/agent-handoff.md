# Agent handoff: how I work with AI agents in every new repo

*Draft, December 23, 2026. Based on the [`agent-handoff/` folder in my Qwen4 project](https://github.com/xqzr2000/Qwen4-35B-A3B-Colab-A100/tree/main/agent-handoff). Applies to new repositories and to [SmolOCR](https://github.com/xqzr2000/Russells_SmolOCR), which is still in setup. Other existing repositories stay as they are.*

## Principles
- **The learning and the project come first.** Who did what is an honest disclosure, not the deliverable. It doesn't get its own polishing rounds.
- **The starting point is mine.** Each project begins with something I want to learn. Agents help me plan the track.
- **The projects are mine**, made possible with a team of agents, and I say so openly.
- **My learning happens in the discussion and the revisions**, and in connecting one project to the others.

## What each file is for

| File | What it holds | How it changes |
| --- | --- | --- |
| **Learning log** | **The main record:** what I wanted to know, what we found, what I decided and why | One short entry per session |
| `agent-handoff/README.md` | Who is on the team and how we work. One page, no project history | Rarely |
| `agent-handoff/HANDOFF.md` | Where the project stands right now | Replaced in place |
| `AGENTS.md` (repo root) | Standing rules for agents. No status here, because in Qwen4 it went out of date | Rarely |

There is no separate session log. Who did what is **the last line of each learning log entry**.

**Before any plan:** the first commit of a new repo is a short `why-and-what.md` in my words, so the date shows that my question came first.

## Learning log entry
Drafted by the agent before the chat closes, while the conversation is still in front of it. I correct it.

```text
## <date> · <topic>
I wanted to know: <my question, close to my own words>
What we found: <the finding, with numbers and a link>
What I decided, and why: <including what I chose not to do>
It connects to: <another project of mine, and how>
Still open: <one line>
Who did what: <run by / drafted by / checked by; "not checked" is a valid answer>
```

- The first, third and fourth lines use only what I actually said. If there is no evidence for a line, it is left out. Agents never fill it in for me.
- About 10 lines at most. Nothing private.

**Example, from my Qwen4 project**
> **I wanted to know:** how MoE and hybrid attention work.
>
> **What I decided, and why:** we used Ollama first to prove the project works, then llama.cpp to learn the details. The original plan also had vLLM. I stopped at llama.cpp because it wasn't clear what teaching vLLM would bring to this journey.

**Best example so far:** [SmolOCR's December 21 entry](https://github.com/xqzr2000/Russells_SmolOCR/blob/main/docs/learning-log.md). It opens with what I believed and why it was wrong: I assumed a vision model describes the image in text and the LLM reasons over that text. "I thought X, it's actually Y" shows learning better than a finding alone.

## HANDOFF.md: the shared memory
The agents share no context window, so this file replaces it. When two agents disagree, the file gets fixed, not just the chat.

```text
Updated: <date>, by <agent>, at commit <sha>
What Russell wants to learn here: <one sentence>
Where we are: <2-3 lines>
Last decision, and why: <one line>
Next step, and who does it: <one line>
Not settled or not verified: <list>
```

## Two prompts

**Opening a chat with any agent** (replaces asking each one if it's on the same page)

```text
Read AGENTS.md and agent-handoff/HANDOFF.md on main. Before doing anything, tell me:
1. the commit you read  2. what I want to learn here and where we are
3. the last decision and why  4. what you think the next step is
5. anything in the repo that contradicts HANDOFF.md
```

**Closing a chat**

```text
Draft today's learning log entry from this conversation: what I wanted to know,
what we found, what I decided and why, what it connects to, what is still open,
and one line on who did what. For my question, decision and connection, use only
what I actually said, and leave out any line you have no evidence for.
Then update HANDOFF.md in place.
```

## Rules kept from Qwen4
- The plan is merged before any **paid** run, and I give the go-ahead for spending.
- Numbers that will be **published** are checked by a different agent from the one that produced them.
- Failed runs and original outputs are kept.
- "I" is only for what I said or adopted; "we" is for shared work.

Everything else skips the extra ceremony: no separate plan PR, and no PRs that only polish wording about credits.
