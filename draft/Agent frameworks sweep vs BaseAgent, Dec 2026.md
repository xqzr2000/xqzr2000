# Agent frameworks sweep vs BaseAgent, Dec 2026

Dec 21, 2026 · One-time sweep, covering roughly Oct to Dec 2026

## The short answer

No major new agent framework appeared in the last three months. The big ones (LangGraph, OpenAI Agents SDK, Pydantic AI, Mastra, CrewAI, Google ADK, Microsoft Agent Framework, smolagents) only shipped routine December releases. The useful news is in four ideas around the loop: memory of lessons that links back to the runs it came from, run budgets with safe retries, a hosted browser for agents, and standard tracing for agents.

BaseAgent already covers the core that everyone converged on: a small ReAct loop, typed tools, SKILL.md skills with progressive disclosure, delegation and handoff, an MCP client (the SQLite server), a locked-down Docker sandbox, context compaction, and its own eval graders.

## Top 3 gaps for BaseAgent

1. **Lessons memory linked to source runs.** BaseAgent’s memory is per chat. Lessons from DABStep and Spider rounds live in your docs and build log, read by hand. WikiTrace (KAIST and DeepAuto.ai, reported Dec 11) stores lessons with links to the runs that produced them, and checks a doubtful lesson against those runs before using it. It cut regressions caused by bad memories compared with plain insight memory.
2. **Run budgets and safe retries.** BaseAgent has step limits and usage tracking; cost limits are planned for deployment. Microsoft Agent Framework added token, cost and time budgets on the agent loop (Dec 18), and keeps completed tool results when a run fails so a retry doesn’t repeat them (Dec 15). Both fit your unattended Spider batch runs.
3. **A hosted browser.** Your roadmap parks web browsing and says the Kaggle Playground task needs a browser answer first. OpenAI’s Agents API added computer use in an OpenAI-hosted browser (DevDay, Sep 29), with one approval per website. You already use GPT-6 models only, so this could be that answer, but price per session wasn’t published in what I read.

## All findings

### Lessons memory linked to evidence (WikiTrace)

- **What it is:** a memory backend that keeps lessons together with the decisions and traces behind them, and re-checks a lesson against them when it looks doubtful. On PlanCraft it reached 81.3% versus 73% for insights only, with regressions at 5% versus 7%. Code is open under Apache 2.0.
- **Why it matters:** your rounds already produce trajectories and written lessons. Linking each lesson to the trajectories that justify it is close to how you work by hand.
- **BaseAgent covers it?** No. Memory is per chat with compaction.
- **Source:** https://www.deeplearning.ai/the-batch/an-agents-memories-are-its-choices/

### Run budgets and keeping finished tool results (Microsoft Agent Framework)

- **What it is:** python-1.29.0 (Dec 18) adds token, cost and time budgets with loop signals; python-1.28.0 (Dec 15) keeps completed tool results when a run fails. 1.24.0 (Oct 30) added experimental in-run compaction and skill unloading.
- **Why it matters:** cheaper, safer unattended benchmark runs, and the cost limits your deployment plan already lists.
- **BaseAgent covers it?** Partly. Step limits, usage tracking and compaction yes; budgets and retry-without-repeat no. Skill unloading no.
- **Source:** https://releasebot.io/updates/microsoft/agent-framework (a release tracker summarising the project’s GitHub releases)

### Hosted browser for agents (OpenAI Agents API)

- **What it is:** computer use in an OpenAI-hosted browser, announced Sep 29. Each new website needs one approval, then the agent acts within it freely, so purchase or delete confirmations are left to the app. Sessions can be replayed and recovered.
- **Why it matters:** answers the parked Kaggle Playground blocker without running your own browser.
- **BaseAgent covers it?** No, browsing is parked.
- **Source:** https://mixed-news.com/en/openai-agents-api-computer-use-origin-approval/ (news report; I didn’t read OpenAI’s own changelog for this)

### Standard tracing for agents (OpenTelemetry GenAI conventions)

- **What it is:** shared span and attribute names for agent runs, model calls and tool calls (for example an invoke\_agent span). An OpenTelemetry post (Nov 12) shows agents writing and validating this instrumentation. A late-2026 paper, Syllo-Eval, scores agents after the fact from stored traces and surveys 93 eval frameworks.
- **Why it matters:** your May to June plan includes monitoring and an A/B test of two harness versions. Standard traces would let off-the-shelf tools do that, and your trajectory reports could read them too.
- **BaseAgent covers it?** Partly. It has its own event log and trajectory reports, but no OpenTelemetry.
- **Sources:** https://opentelemetry.io/blog/2026/agent-harness-genai-instrumentation/ and https://arxiv.org/pdf/2612.05459

### MCP spec 2026-07-28 (stateless MCP)

- **What it is:** the current spec removes sessions and the initialize handshake, adds server/discover, moves tasks to an extension, and deprecates Sampling, Roots and Logging. It also documents passing trace context in \_meta. Released in July, so older than this window, but still the version to check against.
- **Why it matters:** BaseAgent’s SQLite MCP server and client use mcp 2.x. Worth checking which spec version that SDK speaks.
- **BaseAgent covers it?** MCP yes; whether it targets 2026-07-28, I didn’t check.
- **Source:** https://modelcontextprotocol.io/specification/latest/changelog

### Prompt-injection defence: labels on tool results

- **What it is:** Microsoft Agent Framework python-1.27.0 (Dec 8) adds information-flow labels on MCP tool results, so the loop knows which content came from outside.
- **Why it matters:** your deployment plan lists prompt-injection tests before Jack goes public.
- **BaseAgent covers it?** No, planned only.
- **Source:** https://releasebot.io/updates/microsoft/agent-framework

### OpenAI Agents SDK: sandbox agents and snapshots

- **What it is:** since April, built-in sandboxes (Modal, E2B and others), skills, AGENTS.md, and snapshot and rehydrate so a run resumes in a fresh container. December releases (0.28.0) are maintenance.
- **Why it matters:** a reference for your planned Claude Code sandbox; snapshot and resume is the part you don’t have.
- **BaseAgent covers it?** Mostly. Skills and a Docker sandbox yes; snapshot and resume no.
- **Sources:** https://openai.com/index/the-next-evolution-of-the-agents-sdk/ and https://openai.github.io/openai-agents-python/release/

### A2A moved to the Agentic AI Foundation

- **What it is:** Google’s agent-to-agent protocol moved in August to the foundation that also holds MCP. Most big frameworks now support it.
- **Why it matters:** only if Jack needs to talk to agents outside BaseAgent. Your delegation is in-process, which is fine for now.
- **BaseAgent covers it?** No, and low priority.
- **Source:** https://axios.com/2026/08/17/a2a-agentic-ai-foundation-open-ai-standards

### Framework landscape, December 2026

- **What it is:** a Dec 20 roundup found no new framework in the window. Google ADK Java 2.0 went GA Dec 14; AutoGen is in maintenance with Microsoft Agent Framework as its successor. smolagents, one of BaseAgent’s inspirations, is at 1.26.1.
- **Source:** https://www.marktechpost.com/2026/12/20/best-ai-agent-frameworks/

## How I checked

I read BaseAgent’s README, architecture, roadmap, build log and core module list on GitHub (xqzr2000/Russells\_BaseAgent, as of today), then read each source page above. Dates are as each page states them.
