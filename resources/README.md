## Awesome AI-Native Engineering

A curated, opinionated map of the tools, papers, and communities that actually matter for becoming an **AI-Native Engineer** in 2025–2026. Not a link dump — every entry earns its place.

The journey runs across five capability levels:

| Level | Role | What you operate |
|-------|------|------------------|
| **L1** | Programmer | Git, Docker, APIs, testing fundamentals |
| **L2** | AI-Assisted Developer | Claude Code, Cursor, Codex, Gemini CLI — prompt and review AI output |
| **L3** | Agent Developer | MCP, A2A, tool calling, memory, orchestration |
| **L4** | AI System Designer | Multi-agent systems, eval harnesses, context & knowledge systems |
| **L5** | AI-Native Architect | Digital workforce, agent organizations, autonomous companies |

Categories below map to the engineering radar: AI Coding, Agent Frameworks, MCP, Context/RAG, Evaluation, Prompt Engineering, Workflow/Orchestration, Deployment/Observability, plus Learning and Communities.

---

## AI Coding Tools `L2`

The daily drivers. If you're not pairing with at least one of these on every task, you're behind.

### Agentic CLIs & IDEs

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) — Anthropic's terminal-native agent. The reference implementation for agentic coding: reads your repo, runs commands, edits files, opens PRs. Skills, hooks, subagents, MCP built in.
- [Cursor](https://cursor.com) — The dominant AI-first IDE. Tab completion, Composer/Agent mode, codebase-wide context. The default for most teams shipping AI-assisted code.
- [OpenAI Codex](https://openai.com/codex/) — OpenAI's coding agent (CLI + cloud). Parallel cloud tasks plus a local CLI; pairs with GPT-class models.
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) — Google's open-source terminal agent with a massive context window and free-tier access. Strong for large-repo reasoning.
- [Windsurf](https://windsurf.com) — Agentic IDE (formerly Codeium) with the "Cascade" flow and deep codebase awareness.
- [Aider](https://github.com/Aider-AI/aider) — Open-source, model-agnostic pair programmer in your terminal. Git-native commits, repo maps, works with any frontier model.
- [Cline](https://github.com/cline/cline) — Open-source autonomous coding agent for VS Code. Plan/Act modes, MCP support, full transparency over diffs and commands.
- [Continue](https://github.com/continuedev/continue) — Open-source IDE assistant with bring-your-own-model and customizable rules/context providers.

### Code Review & PR Automation

- [GitHub Copilot](https://github.com/features/copilot) — Still the most-installed assistant; now includes agent mode, code review, and Copilot Workspace.
- [CodeRabbit](https://www.coderabbit.ai/) — AI PR reviewer that posts line-level feedback and learns your conventions.
- [Greptile](https://www.greptile.com/) — Full-codebase-aware AI code review and Q&A.

---

## Agent Frameworks `L3` `L4`

For building agents that plan, call tools, and run loops — not just chat.

### Orchestration

- [LangGraph](https://langchain-ai.github.io/langgraph/) — Graph-based, stateful agent orchestration from LangChain. The de facto standard for controllable, cyclic agent workflows with durable state and human-in-the-loop.
- [OpenAI Agents SDK](https://openai.github.io/openai-agents-python/) — Lightweight, production-oriented framework (successor to Swarm). Agents, handoffs, guardrails, tracing — minimal abstraction.
- [Google ADK](https://google.github.io/adk-docs/) — Agent Development Kit. Code-first, multi-agent, model-agnostic; powers agents on Vertex AI.
- [PydanticAI](https://ai.pydantic.dev/) — Type-safe agent framework from the Pydantic team. Structured outputs, dependency injection, FastAPI-like ergonomics.
- [CrewAI](https://github.com/crewAIInc/crewAI) — Role-based multi-agent teams ("crews") with tasks and processes. Fast to prototype agent organizations.
- [AutoGen](https://github.com/microsoft/autogen) — Microsoft's framework for multi-agent conversation and orchestration; the `AgentChat` and `Core` APIs.
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) — Microsoft's converged successor unifying AutoGen and Semantic Kernel for production agents.
- [Mastra](https://mastra.ai/) — TypeScript-first agent framework: workflows, RAG, evals, and memory for JS/TS teams.

### Agent Standards & Interop

- [A2A (Agent2Agent)](https://a2a-protocol.org/) — Open protocol for agent-to-agent communication across frameworks and vendors. Now under the Linux Foundation.
- [AG-UI](https://github.com/ag-ui-protocol/ag-ui) — Protocol for streaming agent events to front-end UIs.
- [AGENTS.md](https://agents.md/) — Emerging convention for a repo-level instructions file that coding agents read. Adopted across Codex, Cursor, and others.

---

## MCP — Model Context Protocol `L3`

The "USB-C for AI." MCP is how agents connect to tools, data, and systems in a standard way. Learn it deeply — it's the connective tissue of L3+.

- [MCP Specification](https://modelcontextprotocol.io/) — Official spec and docs. Start here: tools, resources, prompts, sampling, transports (stdio + Streamable HTTP).
- [MCP Introduction & Concepts](https://modelcontextprotocol.io/docs/concepts/architecture) — The mental model: hosts, clients, servers.
- [MCP SDKs](https://github.com/modelcontextprotocol) — Official [Python](https://github.com/modelcontextprotocol/python-sdk) and [TypeScript](https://github.com/modelcontextprotocol/typescript-sdk) SDKs.
- [FastMCP](https://github.com/jlowin/fastmcp) — The fastest way to build MCP servers in Python; decorator-based, batteries included.
- [Reference Servers](https://github.com/modelcontextprotocol/servers) — Official server implementations (filesystem, git, fetch, memory, and more) — the best way to learn by reading.
- [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) — Community catalog of hundreds of production MCP servers.
- [MCP Registry](https://registry.modelcontextprotocol.io/) — Official discovery registry for published servers.

```bash
# Add an MCP server to Claude Code in one line
claude mcp add github --transport http https://api.githubcopilot.com/mcp/
```

---

## Context Engineering & RAG `L4`

The highest-leverage L4 skill: managing what the model sees. Retrieval, memory, and context-window discipline beat bigger prompts.

### Foundational Reading

- [Anthropic — Effective Context Engineering for AI Agents](https://www.anthropic.com/engineering/effective-context-engineering-for-agents) — The definitive framing: context as a finite, curated resource. Required reading.
- [Anthropic — Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents) — Workflows vs. agents, and the patterns (routing, orchestrator-workers, evaluator-optimizer) you'll reuse forever.
- [A Survey of Context Engineering for LLMs](https://arxiv.org/abs/2507.13334) — Comprehensive 2025 survey of the emerging discipline.

### Frameworks & Vector Stores

- [LlamaIndex](https://www.llamaindex.ai/) — The leading data framework for RAG and context augmentation; ingestion, indexing, retrieval, agents.
- [Haystack](https://haystack.deepset.ai/) — Production RAG and search pipelines from deepset.
- [pgvector](https://github.com/pgvector/pgvector) — Vector search inside Postgres. Often the right answer before you reach for a dedicated DB.
- [Qdrant](https://qdrant.tech/) — High-performance open-source vector database with strong filtering.
- [Chroma](https://www.trychroma.com/) — Developer-friendly embedding database; great for local prototyping.
- [Weaviate](https://weaviate.io/) — Open-source vector DB with hybrid search and modules.

### Memory

- [Mem0](https://github.com/mem0ai/mem0) — Memory layer for agents: extract, store, and recall user/agent memories across sessions.
- [Letta (formerly MemGPT)](https://github.com/letta-ai/letta) — Stateful agents with self-editing long-term memory and a memory hierarchy.

---

## Evaluation `L4`

You cannot improve what you cannot measure. Evals separate hobbyists from engineers shipping reliable AI systems.

- [OpenAI Evals](https://github.com/openai/evals) — The original framework + registry for benchmarking model behavior on tasks you define.
- [LangSmith](https://www.langchain.com/langsmith) — Tracing + evaluation + datasets for LLM apps. The most-used eval/observability stack for LangChain users (and beyond).
- [Braintrust](https://www.braintrust.dev/) — Eval-driven development platform: scorers, datasets, experiments, and prompt iteration.
- [Inspect](https://inspect.aisi.org.uk/) — UK AI Safety Institute's rigorous eval framework. Excellent for serious, reproducible evaluations.
- [Promptfoo](https://www.promptfoo.dev/) — Local-first, config-driven prompt/eval/red-teaming. Easy to wire into CI.
- [Ragas](https://github.com/explodinggradients/ragas) — Metrics specifically for evaluating RAG pipelines (faithfulness, context precision/recall).
- [DeepEval](https://github.com/confident-ai/deepeval) — "Pytest for LLMs" — unit-test-style assertions over LLM outputs.
- [SWE-bench](https://www.swebench.com/) — The benchmark of record for coding agents: resolve real GitHub issues. Watch SWE-bench Verified.

---

## Prompt Engineering & Design `L2` `L4`

Prompting is now a real engineering discipline — and increasingly, an *optimization* problem you hand to a compiler.

### Guides

- [Anthropic Prompt Engineering Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview) — The best official guide. Read the whole section, then use the [Prompt Generator](https://console.anthropic.com/dashboard) in Console.
- [OpenAI — GPT Prompting Guide](https://platform.openai.com/docs/guides/prompt-engineering) — Reasoning-model-aware prompting practices.
- [Google — Prompt Engineering Whitepaper (Lee Boonstra)](https://www.kaggle.com/whitepaper-prompt-engineering) — Thorough, vendor-credible deep dive.
- [Learn Prompting](https://learnprompting.org/) — Free, comprehensive open course covering techniques and pitfalls.

### Programmatic Prompting

- [DSPy](https://dspy.ai/) — Stanford's framework for *programming, not prompting* LLMs. Declare signatures and modules; optimizers compile your prompts/weights. The L4 move when hand-tuning strings stops scaling.
- [TextGrad](https://github.com/zou-group/textgrad) — "Backpropagation through text" — optimize prompts and system components via textual gradients.

---

## Workflow & Automation / Orchestration `L3` `L4` `L5`

From single tasks to running an agent workforce. This is where L5 — autonomous companies — gets real.

- [Temporal](https://temporal.io/) — Durable execution for long-running, fault-tolerant agent workflows. When your agent must survive crashes and retries, this is the backbone.
- [n8n](https://n8n.io/) — Open-source, fair-code workflow automation with strong AI/agent nodes. The pragmatic glue for digital-workforce wiring.
- [Inngest](https://www.inngest.com/) — Durable functions and event-driven workflows with first-class AI/agent support.
- [Trigger.dev](https://trigger.dev/) — Open-source background jobs and durable AI workflows for TypeScript.
- [Prefect](https://www.prefect.io/) / [Dagster](https://dagster.io/) — Data + ML orchestration; useful for the pipelines feeding your agents.
- [Activepieces](https://github.com/activepieces/activepieces) — Open-source no-code automation, an AI-native alternative to Zapier.

---

## Deployment & Observability `L3` `L4`

Shipping and watching agents in production. Non-deterministic systems demand tracing.

### Serving & Inference

- [vLLM](https://github.com/vllm-project/vllm) — The standard high-throughput inference engine for self-hosted open models.
- [Ollama](https://ollama.com/) — Run open models locally with one command. Indispensable for offline dev and privacy-sensitive work.
- [LiteLLM](https://github.com/BerriAI/litellm) — Unified, OpenAI-compatible gateway to 100+ model providers. Drop-in proxy with cost tracking and fallbacks.
- [Modal](https://modal.com/) — Serverless GPU compute; deploy agents and models without managing infra.
- [BAML](https://github.com/BoundaryML/baml) — A typed language for LLM functions with reliable structured outputs and testing.

### Observability & Tracing

- [OpenTelemetry GenAI](https://opentelemetry.io/docs/specs/semconv/gen-ai/) — Emerging open standard for LLM/agent telemetry. Build on this, not a proprietary lock-in.
- [Langfuse](https://langfuse.com/) — Open-source LLM observability: traces, prompts, evals, cost. The most popular self-hostable option.
- [Arize Phoenix](https://github.com/Arize-ai/phoenix) — Open-source, OTel-native tracing and evaluation for LLM/agent apps.
- [Helicone](https://www.helicone.ai/) — Drop-in proxy for logging, caching, and cost analytics.

---

## Learning

### Courses

- [Anthropic Courses & Cookbook](https://github.com/anthropics/courses) — Official courses (prompt engineering, tool use, real-world prompting) plus the [Cookbook](https://github.com/anthropics/anthropic-cookbook) of runnable recipes.
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course) — Free, hands-on path from agent basics to deployment.
- [DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/) — Andrew Ng's free short courses: agents, MCP, evals, RAG, multi-agent — co-taught with the labs building these tools.
- [LangChain Academy](https://academy.langchain.com/) — Free LangGraph and agent courses straight from the source.

### Papers (read these)

- [Building Effective Agents — Anthropic](https://www.anthropic.com/engineering/building-effective-agents) — The single best practical agent-patterns writeup.
- [ReAct: Synergizing Reasoning and Acting](https://arxiv.org/abs/2210.03629) — The reasoning-plus-tool-use loop underpinning most agents.
- [Toolformer](https://arxiv.org/abs/2302.04761) — Models teaching themselves to call APIs.
- [Reflexion](https://arxiv.org/abs/2303.11366) — Self-reflection as a path to better agent performance.
- [Chain-of-Thought Prompting](https://arxiv.org/abs/2201.11903) — The reasoning-elicitation paper everything else builds on.
- [Self-Consistency](https://arxiv.org/abs/2203.11171) — Sampling multiple reasoning paths and voting.
- [RAG: Retrieval-Augmented Generation](https://arxiv.org/abs/2005.11401) — The original RAG paper.
- [DSPy](https://arxiv.org/abs/2310.03714) — Compiling declarative LM pipelines.
- [Generative Agents](https://arxiv.org/abs/2304.03442) — "Smallville" — simulating believable agent societies; foundational for L5 thinking.

### Blogs & Newsletters

- [AI Weekly](https://aiweekly.co/) — Three-times-weekly intelligence on what AI experts and organizations are reading and sharing across models, agents, research, funding, and policy.
- [Anthropic Engineering](https://www.anthropic.com/engineering) — Consistently the highest-signal source on agent and context engineering.
- [Simon Willison's Weblog](https://simonwillison.net/) — Indispensable, near-daily LLM-engineering commentary and experiments.
- [Lilian Weng's Blog](https://lilianweng.github.io/) — Deep, durable surveys ("LLM-Powered Autonomous Agents" is canonical).
- [Chip Huyen](https://huyenchip.com/blog/) — Systems-level ML/AI engineering; author of *AI Engineering*.
- [Latent Space](https://www.latent.space/) — The AI engineer's podcast + newsletter of record.
- [The Pragmatic Engineer](https://newsletter.pragmaticengineer.com/) — Gergely Orosz on how real teams adopt AI tooling.

---

## Communities

- [r/LocalLLaMA](https://www.reddit.com/r/LocalLLaMA/) — The pulse of open-model and local-inference engineering. Surprisingly high signal.
- [AI Engineer](https://www.ai.engineer/) — Conference + community defining the "AI Engineer" role; talks on YouTube are gold.
- [Hugging Face](https://huggingface.co/) — Models, datasets, Spaces, and the largest open-AI community.
- [LangChain Discord / Forum](https://www.langchain.com/community) — Active support for LangGraph/LangSmith builders.
- [MCP Community](https://github.com/modelcontextprotocol/modelcontextprotocol/discussions) — Spec discussions and the place to track protocol evolution.
- [Hacker News](https://news.ycombinator.com/) — For separating durable trends from hype; the comments are the value.

---

> **How to use this list:** Don't collect tools — pick one per category and build something end-to-end. Ship an agent that uses MCP, has memory, is measured by an eval harness, and runs in a durable workflow. That single loop, done well, is the difference between knowing about AI-native engineering and being an AI-native engineer.
