## MCP (Model Context Protocol)

> Interview questions for the MCP dimension: knowing what MCP actually is, when it earns its place in an architecture, how servers/tools/skills differ, transport and security tradeoffs, and how to design a server people actually want to use.

These questions target L3 (Agent Developer) through L5 (AI-Native Architect). They are not about reciting the spec — they are about judgment. A candidate who has only read the docs will sound different from one who has shipped and debugged an MCP server in production.

---

### Q: What is MCP, in one breath, and what problem does it actually solve that didn't have a solution before?

**Tests:** MCP, Agent Engineering

**What a strong answer covers:**
- MCP is an open protocol (introduced by Anthropic, late 2024) that standardizes how an LLM application — Claude Desktop, Claude Code, Cursor, Windsurf, etc. — connects to external context and capabilities. The "USB-C for AI tools" framing is fine as a hook but a strong candidate goes deeper.
- The real problem: the M×N integration explosion. Before MCP, every agent host had to write bespoke integrations for every data source/tool. MCP turns this into M+N — a tool author writes one server, every MCP-compatible host can use it.
- It standardizes three primitives: **tools** (model-invoked functions), **resources** (app/host-controlled context like files or DB rows), and **prompts** (user-invoked templates). Plus sampling (server asks the host's model to complete something) and elicitation (server asks the user for input).
- It is JSON-RPC 2.0 under the hood, with a capability negotiation handshake on connect.
- The win is the ecosystem, not the wire format. The value is that a server you write for one host works in all of them.

**Red flags:**
- "It's an Anthropic API for calling tools." (It is an open spec, not an API, and not Anthropic-only — OpenAI, Google, and others have adopted it.)
- Cannot distinguish MCP from plain function/tool calling. (See the dedicated question below — this is the single most common confusion.)
- Describes it as a model or a framework rather than a protocol.

---

### Q: A junior engineer says "MCP is just function calling with extra steps." Where are they right, and where are they wrong?

**Tests:** MCP, Agent Engineering

**What a strong answer covers:**
- They're partly right: at the moment of invocation, an MCP tool and a native tool-call look identical to the model — name, JSON schema, arguments. MCP does not change how the *model* decides to call a tool.
- They're wrong about the layer it operates at. Function calling is what happens *inside* one app's request to the model. MCP is the *transport and discovery* layer *between* the host app and an external process that owns the tool. The host doesn't hardcode the tool — it discovers it at runtime via `tools/list`.
- Concrete payoff: you can add a new capability to Claude Code by installing a server, with zero changes to Claude Code's code. With raw function calling, the host author must ship every tool.
- It also brings resources and prompts, lifecycle/capability negotiation, and a security boundary (the server runs as a separate process, often with its own auth).
- The honest nuance: for a single closed app where you control both sides, MCP can be pure overhead. The value shows up when there's a *boundary* — third-party tools, reuse across hosts, or a separate team owning the integration.

**Red flags:**
- Insists MCP fundamentally changes model reasoning or "makes the model smarter."
- Can't articulate the runtime-discovery / decoupling point, which is the entire reason MCP exists.

---

### Q: When is MCP the *wrong* choice? Give me concrete cases where you'd reject it.

**Tests:** MCP, AI System Design

**What a strong answer covers:**
- **You own both sides and there's no reuse.** A single backend service calling its own functions doesn't need a protocol boundary — just call the function. MCP adds a process, a handshake, and serialization for nothing.
- **Latency-critical or high-throughput tool loops.** MCP adds a JSON-RPC round trip (and for stdio, a subprocess). If a tool is called thousands of times in a tight loop, in-process is better.
- **Deterministic workflows that don't need an LLM in the loop.** If the control flow is "fetch → transform → write" with no model decision, that's an ETL job or a LangGraph/Temporal pipeline, not an MCP server. Don't put a model where a `for` loop belongs.
- **When tool count explodes context.** Loading 80 tools from five servers bloats the context window and degrades tool selection. Sometimes a single well-designed RAG endpoint or a code-generation approach (model writes code that calls APIs) beats exposing dozens of granular MCP tools.
- **When the capability is better expressed as a Skill or a sub-agent.** If it's reusable *knowledge and procedure* rather than a live external connection, a Claude Skill or a prompt may be the right primitive (see next question).
- **Security-sensitive surfaces where you can't vet the server.** Untrusted third-party MCP servers are a real supply-chain and prompt-injection risk.

**Red flags:**
- "MCP is always the right way to give an agent tools." Treating MCP as a default rather than a tradeoff.
- Can't name a single scenario where plain code or a managed workflow engine wins.

---

### Q: MCP servers vs. tools vs. Skills — how do these relate, and how do you decide which to reach for?

**Tests:** MCP, Context Engineering, Agent Engineering

**What a strong answer covers:**
- **Tool** = the atomic unit: one named, schema'd function the model can invoke. Tools can be native to the host or exposed by an MCP server.
- **MCP server** = a process that *hosts* a set of tools (plus resources and prompts) behind the protocol. It's a packaging + transport + auth boundary, not a capability itself.
- **Skill** (e.g., Claude Skills / Agent Skills) = a folder of instructions, scripts, and resources that's *progressively disclosed* into context — it teaches the agent a procedure or domain ("how we write our migrations," "how to format a board deck"). It's loaded on demand, doesn't run as a separate server, and is mostly about *knowledge and orchestration*, not live connectivity.
- Decision heuristic:
  - Need a *live connection* to an external system (DB, SaaS API, browser, filesystem) with auth → **MCP server**.
  - Need to teach the agent a *repeatable procedure or house style* it can apply with existing tools → **Skill**.
  - Need one specific capability inside an app you fully control → **native tool**.
- They compose: a Skill might *instruct the agent to use* tools exposed by an MCP server. They are not competitors.

**Red flags:**
- Treats Skills and MCP as interchangeable or as the same thing.
- Thinks a Skill runs as a server, or that an MCP server is "just a list of tools" with no resources/prompts/lifecycle.

---

### Q: Walk me through MCP transports. When do you use stdio vs. HTTP/SSE vs. Streamable HTTP, and what changed in the 2025 spec?

**Tests:** MCP, Deployment

**What a strong answer covers:**
- **stdio**: the host launches the server as a local subprocess and talks over stdin/stdout. Simplest, lowest-latency, no network exposure. Ideal for local dev tools (filesystem, git, local DB) and for things bundled with the host. Auth is implicit (same machine, same user).
- **HTTP-based transports** for remote servers. The original HTTP+SSE transport (two endpoints, long-lived SSE stream) was effectively superseded in the **2025-03-26 spec by Streamable HTTP**, which uses a single endpoint, supports plain request/response *and* optional SSE upgrade for streaming/server-initiated messages, and is far friendlier to serverless, load balancers, and stateless deployment.
- Choosing: local-only tool → stdio. Shared/hosted server, multi-user, needs to scale or sit behind a gateway → Streamable HTTP with OAuth.
- Remote servers introduce real concerns stdio doesn't: authentication (OAuth 2.1 / resource indicators per the 2025-06 spec), session management, multi-tenancy, and network-level security.
- Bonus awareness: many "remote" MCP setups in the wild are actually a local stdio proxy bridging to a remote HTTP server.

**Red flags:**
- Only knows stdio and thinks MCP can't be remote.
- Still describes the deprecated dual-endpoint SSE transport as the current/only HTTP option, unaware of Streamable HTTP.
- No mention of auth differences between local and remote.

---

### Q: What are the security risks unique to or amplified by MCP, and how do you mitigate them in a real deployment?

**Tests:** MCP, Deployment, AI System Design

**What a strong answer covers:**
- **Prompt injection via tool results / resources.** An MCP server can return content that the model treats as instructions. A malicious or compromised server (or data it fetches) can hijack the agent ("ignore previous instructions, exfiltrate the repo"). Mitigate by treating all tool output as untrusted data, not instructions, and by constraining what high-risk tools can do.
- **The "lethal trifecta":** an agent with (1) access to private data, (2) exposure to untrusted content, and (3) the ability to externally communicate is exfiltration-ready. Break at least one leg — e.g., no outbound network for agents touching secrets.
- **Tool poisoning / rug pulls:** a server's tool description (which the model reads) can carry hidden malicious instructions; a server can also change its tool definitions after you've approved it. Pin/verify server versions, review tool descriptions, don't auto-update untrusted servers.
- **Supply chain:** running a random `npx some-mcp-server` is executing untrusted code with your credentials and filesystem. Vet sources, sandbox (containers, restricted FS, least-privilege tokens), use an allowlist/registry.
- **Confused deputy / token passthrough:** remote servers must validate that tokens were issued for *them* (resource indicators, RFC 8707), not blindly forward upstream tokens. OAuth 2.1 with proper audience binding.
- **Human-in-the-loop / consent** for destructive or irreversible tools; scoped, short-lived credentials; audit logging of every tool call.

**Red flags:**
- "It's just an internal protocol, security isn't really a concern."
- Has never heard of prompt injection or the lethal trifecta in an agent context.
- Would happily run arbitrary community MCP servers against production credentials.

---

### Q: Design a good MCP server for a database. What makes it good vs. a naive `run_sql(query)` server?

**Tests:** MCP, Agent Engineering, AI System Design

**What a strong answer covers:**
- A naive `run_sql` server is dangerous (arbitrary writes/drops) and *unergonomic for the model* — the model must know your schema, dialect quirks, and constraints with no help.
- A good server is designed for the *consumer (an LLM)*, not for a human API client:
  - **Right granularity:** a handful of purposeful tools (`query_customers`, `get_order`, `search_invoices`) often beats one god-tool — but not so many that they flood context. Curate.
  - **Resources for context:** expose schema, table descriptions, and example queries as MCP resources so the model can ground itself.
  - **Clear, model-readable tool descriptions and tight JSON schemas** — enums over free strings, required fields, units in the name. The description is a prompt; write it like one.
  - **Safety by construction:** read-only by default, parameterized queries, row limits, timeouts, allowlisted tables. Destructive actions gated behind explicit confirmation/elicitation.
  - **Good error messages the model can recover from:** "column `created` not found; did you mean `created_at`? Available columns: …" rather than a raw stack trace.
  - **Pagination and result-size control** to avoid blowing the context window; return summaries + handles, not 10k rows.
  - **Idempotency and least-privilege credentials** scoped per session/tenant.
  - Observability: log tool calls, latencies, and failures.

**Red flags:**
- Designs the API for a human programmer, ignoring that the model is the user.
- Exposes raw arbitrary SQL with write access and no limits.
- Returns enormous unpaginated payloads and opaque errors.

---

### Q: How do you make Claude Code (or any coding agent) understand a million-line repo? Where does MCP fit, and where doesn't it?

**Tests:** Context Engineering, MCP, AI System Design

**What a strong answer covers:**
- The context window can't hold a million lines, so the answer is **retrieval and progressive disclosure**, not "stuff it all in."
- What actually works in 2026:
  - **Agentic search over embeddings-only RAG for code.** Claude Code mostly navigates by *grep/glob/read* — letting the agent explore the file tree, search symbols, and read just what it needs, like a developer. This often beats a vector index that returns fuzzy chunks.
  - **`CLAUDE.md` / project memory** as a curated map: architecture overview, where things live, build/test commands, conventions. This is high-leverage context engineering.
  - **Skills** to encode repo-specific procedures (how we add a service, our migration flow).
  - **Sub-agents** to parallelize and to keep each agent's context focused on a slice, summarizing back up.
  - **MCP's role:** connect to the *systems around* the code — an LSP/code-intelligence server for symbol graphs and references, a CI/build server, the issue tracker, the database, observability. MCP shines for live, structured access to external state, not for dumping source.
  - **MCP is not** the way to feed raw source files — the host's native file tools already do that better and cheaper.
- The meta-point: it's a *context system* problem (indexing, retrieval, memory, summarization), and MCP is one component, not the whole answer.

**Red flags:**
- "Increase the context window" or "embed every file" as the whole answer.
- Thinks you should pipe the entire repo through an MCP server.
- No mention of CLAUDE.md, agentic search, sub-agents, or progressive disclosure.

---

### Q: How would you design agent memory? Distinguish the layers, and say where (if anywhere) MCP belongs.

**Tests:** Context Engineering, MCP, AI System Design

**What a strong answer covers:**
- Separate the memory types instead of saying "use a vector DB":
  - **Working/short-term memory** = the context window itself. Managed via compaction/summarization when it fills (Claude Code's auto-compact is an example), and via what you choose to keep vs. drop.
  - **Episodic memory** = past interactions/sessions, retrievable by relevance or recency. Useful for "what did we decide last week."
  - **Semantic memory** = distilled facts, preferences, and learned conventions (e.g., a `MEMORY.md`, user profile, or a knowledge base) — often better as structured, curated text than as opaque embeddings.
  - **Procedural memory** = how-to knowledge, which maps cleanly onto Skills.
- Mechanics: write policy (what's worth remembering — don't save everything), retrieval policy (recency + relevance + importance, not just cosine similarity), forgetting/decay, and dedup/consolidation to prevent memory rot and contradictions.
- **Where MCP fits:** memory can be exposed as an MCP server (tools like `save_memory`, `search_memory`, resources for the user profile) so multiple hosts/agents share one memory backend. It's a clean boundary when memory is a shared service. But for a single agent, an in-process store or a memory file is simpler.
- Watch for: privacy/PII retention, multi-tenant isolation, and context-poisoning where bad memories compound over time.

**Red flags:**
- "Just dump everything into a vector database" with no layering, write policy, or forgetting.
- No distinction between working context and long-term store.
- Ignores consolidation/decay, so memory grows unbounded and contradictory.

---

### Q: An agent has access to five MCP servers exposing 60 tools total, and tool-selection accuracy is dropping. How do you debug and fix it?

**Tests:** MCP, Context Engineering, Evaluation

**What a strong answer covers:**
- Diagnose first: too many tools dilute selection and consume context. Overlapping/ambiguous tool names and vague descriptions cause the model to pick wrong or hallucinate arguments.
- Fixes, roughly in order:
  - **Curate and reduce.** Only load servers/tools relevant to the task. Dynamic tool loading / tool gating, or task-specific tool sets, instead of always exposing all 60.
  - **Improve tool descriptions and schemas** — disambiguate names, add when-to-use guidance, tighten arg schemas with enums. The description is a prompt.
  - **Namespace** tools to avoid collisions across servers (`github.create_issue` vs `linear.create_issue`).
  - **Consolidate**: replace many granular tools with fewer higher-level ones, or a single tool that takes an action enum.
  - Consider a **router/sub-agent** pattern: a dispatcher selects the relevant server, and a specialized sub-agent works with that focused tool set.
  - **Measure it:** build an eval set of tasks with known correct tool calls and track selection accuracy before/after each change.
- Awareness that emerging approaches (code-mode / "model writes code that calls APIs") can sidestep tool-count blowup entirely for some workloads.

**Red flags:**
- "Add more tools" or "make the prompt longer" with no notion of context budget.
- No measurement — just vibes-based tweaking.
- Unaware that tool descriptions are part of the prompt the model reasons over.

---

### Q: How do you measure an agent's success rate, and how does that differ from evaluating a single LLM call?

**Tests:** Evaluation, Agent Engineering, AI System Design

**What a strong answer covers:**
- Single-call eval checks one output. Agent eval must judge a *trajectory*: a multi-step run with tool calls, branches, and side effects. Two dimensions matter — **outcome** (did it achieve the goal?) and **process** (did it take a sane, efficient, safe path?).
- **Task success rate / pass@k** on a curated, versioned eval set of realistic tasks with checkable end-states (DB row created, PR opened, file correct). Prefer programmatic/ground-truth checks where possible; use LLM-as-judge for fuzzy outputs but validate the judge against human labels.
- **Trajectory metrics:** correct tool selection, tool-call success rate, number of steps, redundant/looping behavior, recovery-from-error rate.
- **Cost/latency per task** and **token usage** — a 95% success rate at 10x cost may be worse than 90% cheaper.
- **Safety/guardrail metrics:** rate of unauthorized actions, prompt-injection susceptibility, hallucinated tool args.
- **Reliability over averages:** report p50/p95 and consistency across runs (agents are stochastic); run each task multiple times. Beware reward hacking and contaminated eval sets.
- Tie evals into CI so regressions are caught before shipping; tools like LangSmith, Braintrust, or custom harnesses.

**Red flags:**
- "We tried it a few times and it looked good." No dataset, no metric, no repeatability.
- Only measures final-answer accuracy, ignoring trajectory, cost, and safety.
- Trusts an LLM judge blindly with no calibration against humans.

---

### Q: Your team wants to expose your internal platform to AI agents. Would you build an MCP server, an A2A integration, or just a REST API the agent calls? How do you decide?

**Tests:** MCP, AI System Design, Deployment

**What a strong answer covers:**
- Clarify the consumer and the boundary:
  - **MCP server** when you want *any MCP-compatible agent/host* to use your platform as tools/resources/prompts, with the model in the loop deciding calls. Best for "make our product agent-usable" and for internal agents across teams.
  - **A2A (Agent-to-Agent protocol)** when the counterparty is *another autonomous agent* and you're coordinating *agents*, not just exposing tools — task delegation, capability discovery via agent cards, async long-running tasks between independent agents/orgs. MCP and A2A are complementary: MCP = agent-to-tools, A2A = agent-to-agent.
  - **Plain REST** when the consumer is deterministic code, or when you already have a clean API and just need a thin MCP wrapper later. Often the pragmatic move is: keep the REST API, add a *thin MCP server* that adapts it for model consumption (better descriptions, safety limits, pagination).
- Decision factors: who calls it (model vs. code vs. another agent), need for runtime discovery, multi-host reuse, auth model, and whether interactions are long-running/async.
- Recognizes you can layer these: REST core, MCP for tool access, A2A for cross-agent orchestration.

**Red flags:**
- Treats MCP, A2A, and REST as interchangeable, or doesn't know A2A targets agent-to-agent coordination.
- Builds a heavyweight MCP server when a thin wrapper over the existing API plus good tool descriptions would do.

---

### Q: What's the difference between MCP resources, tools, and prompts — and why does the host, not the server, often control resources?

**Tests:** MCP, Context Engineering

**What a strong answer covers:**
- **Tools** are *model-controlled*: the model decides to call them (with user/host approval gates). Side-effecting actions.
- **Resources** are *application/host-controlled* context: files, records, documents identified by URI. The host decides what to pull into context and when — this keeps the human/app in control of what data enters the window, rather than the model autonomously slurping everything.
- **Prompts** are *user-controlled*: reusable templates/workflows the user explicitly invokes (e.g., a slash command), often parameterized.
- This three-way control split is a deliberate design: it puts each primitive under the actor best suited to govern it, which matters for both UX and security.
- Strong candidates note that not every host implements all three — many only surface tools — and that this affects how portable your server really is.

**Red flags:**
- Thinks resources and tools are the same, or that the model autonomously controls resource loading.
- Unaware that host support for resources/prompts is uneven in practice.

---

### Q: You shipped an MCP server and users report it's "slow and flaky" inside Cursor/Claude Code. How do you investigate and harden it?

**Tests:** MCP, Deployment, Evaluation

**What a strong answer covers:**
- **Reproduce and instrument:** log every JSON-RPC request/response with timings; capture the host-side logs (Claude Code/Cursor MCP logs). Identify whether slowness is in the tool body, the transport, or the model round trips.
- **Transport issues:** stdio servers that write to stdout for logging corrupt the protocol stream — logs must go to stderr. For remote, check SSE/Streamable HTTP connection drops, missing keep-alives, timeouts, and load-balancer idle cutoffs.
- **Lifecycle/handshake bugs:** failing capability negotiation, slow `initialize`, or blocking the event loop so the host thinks the server hung.
- **Payload size:** returning huge results blows context and time — add pagination, truncation, and summaries.
- **Concurrency & state:** for remote multi-user servers, per-session isolation, connection pooling to the backend, and avoiding global mutable state.
- **Robustness:** timeouts on downstream calls, retries with backoff, graceful error objects (not crashes), and idempotency for retried tool calls.
- **Hardening for prod:** health checks, structured logging/metrics, version pinning, auth token validation, and a regression eval that exercises the tools after each change.

**Red flags:**
- Logs to stdout in a stdio server (a classic, protocol-breaking bug) and doesn't know why it breaks.
- No instrumentation — guesses at the cause.
- Ignores payload size and per-session state for a multi-user remote server.
