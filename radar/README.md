## The AI-Native Engineer Radar

The job changed. In 2023 "AI-assisted" meant autocomplete. By 2026 it means you orchestrate agents, design context pipelines, wire tools over MCP, and ship systems you supervise rather than type line by line. The bottleneck moved from *writing code* to *specifying intent, shaping context, and verifying output at scale*.

This radar maps that new surface area across **10 dimensions**. They aren't arbitrary — together they trace the full path from a keystroke to an autonomous system: you still need to **code** (L1 fundamentals never expired), but you now also **drive AI coding tools**, **build agents**, **engineer the context** those agents see, speak **MCP** to connect them to the world, **design prompts** as a serious engineering discipline, **evaluate** non-deterministic systems, **automate workflows**, **research** a field that ships breaking changes weekly, and **deploy** all of it to production.

The dimensions are deliberately orthogonal. You can be an L4 Context Engineer and an L2 at Deployment — the radar exists to expose exactly that imbalance, then close it.

### The Radar

```
                         Agent Engineering
                 *                                 *
          MCP                                          Context
                                                       Engineering
      *                        ( o )                          *
   Coding                    AI-NATIVE                     Prompt Design
                              ENGINEER
      *                                                        *
          AI Coding                                        Evaluation
                 *                                 *
        Research          Deployment          Workflow Automation
```

```
   axis              L1 ──── L2 ──── L3 ──── L4 ──── L5
   ----------------  ·       ·       ·       ·       ·
   Coding            programmer ............... architect
   AI Coding         autocomplete ........ autonomous agents
   Agent Eng.        scripts .............. agent organizations
   Context Eng.      paste docs ........... context systems
   MCP               none ................. tool/resource servers
   Prompt Design     vibes ................ versioned + tested
   Evaluation        eyeball it ........... eval harnesses
   Workflow Auto.    manual ............... self-driving pipelines
   Research          reactive ............. systematic intake
   Deployment        ship code ............ ship digital workforce
```

### The 10 Dimensions

| Dimension | One-line definition | What "good" looks like in 2026 | Key tools |
|---|---|---|---|
| **Coding** | The durable engineering fundamentals AI can't replace. | You read AI output critically because you'd have written it yourself; clean Git history, containerized services, typed APIs, real test coverage. | Git, Docker, TypeScript/Python/Go, pytest/Vitest, REST/gRPC, Postgres |
| **AI Coding** | Producing software through AI coding tools, not by hand. | You drive Claude Code in agentic loops, keep a tight `CLAUDE.md`/`AGENTS.md`, review diffs faster than you'd type them, and know when to drop to manual. | Claude Code, Cursor, OpenAI Codex, Gemini CLI, GitHub Copilot, Windsurf, Aider |
| **Agent Engineering** | Building systems that plan, call tools, and act in loops. | You design explicit agent loops with tool calling, memory, and recovery; you know when one agent beats a graph of five. | LangGraph, OpenAI Agents SDK, Claude Agent SDK, CrewAI, Mastra, Pydantic AI |
| **Context Engineering** | Controlling exactly what enters the model's window, and when. | You treat context as a budget: retrieval, compaction, sub-agents, and just-in-time loading beat dumping everything in. | RAG pipelines, embeddings (OpenAI/Voyage/Cohere), pgvector, LlamaIndex, context compaction |
| **MCP** | The open protocol wiring agents to tools, data, and apps. | You ship and consume MCP servers; you reason about transports, resources, prompts, and auth instead of bespoke glue. | Model Context Protocol, MCP SDKs (TS/Python), MCP registries, A2A, tool calling |
| **Prompt Design** | Engineering instructions as version-controlled, tested artifacts. | Prompts live in files, get diffed and evaluated; you use XML structure, few-shot, role/tool separation, and extended thinking deliberately. | Anthropic/OpenAI prompting guides, system prompts, structured output, prompt caching |
| **Evaluation** | Measuring quality in non-deterministic systems. | You have eval sets, LLM-as-judge with calibration, regression gates in CI, and trace-level observability — not vibes. | Braintrust, LangSmith, Promptfoo, OpenAI Evals, Langfuse, DeepEval |
| **Workflow Automation** | Turning manual processes into agent-driven pipelines. | You compose deterministic steps with agentic ones, with human-in-the-loop checkpoints and idempotent retries. | n8n, Temporal, GitHub Actions, Zapier, Inngest, Dagster, cron + agents |
| **Research** | Systematically tracking a field that ships weekly. | You have an intake habit — papers, changelogs, releases — and can distinguish a real capability jump from launch hype. | arXiv, model/provider changelogs, X, Hacker News, deep-research agents |
| **Deployment** | Shipping AI systems — and eventually digital labor — to production. | You run agents with observability, cost controls, rate-limit handling, eval gates, and rollback; reliability is a first-class metric. | Vercel/Cloudflare Workers, AWS Bedrock, modal, Kubernetes, OpenTelemetry, LiteLLM |

### Capability Levels

Each axis is scored against the same five-rung ladder:

- **L1 — Programmer.** Git, Docker, APIs, testing fundamentals. You ship software the classic way.
- **L2 — AI-Assisted Developer.** Claude Code, Cursor, Codex, Gemini CLI. Effective prompting and disciplined review of AI output.
- **L3 — Agent Developer.** MCP, A2A, tool calling, memory, workflow orchestration. You build things that act.
- **L4 — AI System Designer.** Multi-agent systems, evaluation harnesses, knowledge systems, context systems. You build things that build.
- **L5 — AI-Native Architect.** Digital workforce, agent organizations, autonomous companies. You design labor, not just software.

### How to Use This Radar

1. **Score yourself 1–5 on every axis.** Be honest and evidence-based. The bar is *"can I do this in production, unsupervised,"* not *"I read a thread about it."* If you can't point to something you shipped at that level, you're below it.

2. **Plot it.** Ten numbers, one shape. Most engineers in 2026 have a spiky profile — strong Coding and AI Coding, thin Evaluation and MCP. The spikes are fine; the *gaps* are the signal.

3. **Read the shape, not the average.** A flat 3 across all axes beats a profile that's 5/5/5/1/1 — because the 1s gate everything downstream. You can't run an agent organization (L5 Deployment) without evals (Evaluation) and context discipline (Context Engineering).

4. **Pick one axis per quarter.** Don't level everything at once. Choose the lowest axis that's currently blocking you, and push it one full level. Concretely:

   ```text
   Evaluation:  L1 → L2   build one Promptfoo/Braintrust eval set + a CI gate
   MCP:         L2 → L3   write and publish one MCP server you actually use
   Context Eng: L2 → L3   replace a "paste the docs" hack with real retrieval
   ```

5. **Re-score quarterly.** The field moves; so does the bar. What counted as L4 Agent Engineering in early 2025 (a hand-rolled ReAct loop) is table-stakes L3 now. Treat your radar as a living artifact, not a certificate.

> The goal isn't a perfect decagon. It's knowing precisely where your shape is dented — and fixing that dent before it caps the systems you're trying to build.
