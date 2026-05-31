## Context Engineering

Real-world interview questions for the Context Engineering dimension — how candidates think about what goes into a model's context window, how it gets there, and what happens when it rots.

---

### Q: How do you make Claude Code (or Cursor) actually understand a million-line repo?

**Tests:** Context Engineering, AI Coding, L4

**What a strong answer covers:**
- Reframes the question: you do *not* stuff a million lines into context. The model never sees the whole repo; you engineer *what it sees per task*.
- Retrieval over ingestion: rely on agentic search (grep/ripgrep, `glob`, file-tree exploration, `find`) rather than pre-embedding everything. Claude Code's strength is it *navigates* like a developer instead of doing one-shot RAG.
- Anchor files: a well-maintained `CLAUDE.md` / `.cursorrules` / `AGENTS.md` with architecture overview, module boundaries, build/test commands, and conventions. This is the highest-leverage context per token.
- Hierarchical / per-directory context files so the relevant `CLAUDE.md` loads only when work touches that subtree.
- Scoping the task: point the agent at the 3-5 files that matter, give it a symbol/entrypoint, let it expand from there. Sub-agents for isolated subtasks so the parent context stays clean.
- For semantic retrieval at this scale: a code index (Cursor's embedding index, Sourcegraph, ctags/LSP for symbol graph) to jump to definitions/references instead of grepping blindly.
- Honest about token economics: even with a 1M window, dumping the repo wastes money, slows responses, and degrades quality (context rot).

**Red flags:**
- "Just use a 1M or 2M token context window and paste the codebase in."
- "Embed every file into a vector DB and retrieve top-k" as the whole answer, with no mention of agentic search or symbol-level navigation.
- Treats it as a pure infra/RAG problem and never mentions `CLAUDE.md`, conventions, or scoping.

---

### Q: Walk me through the difference between putting information *in context* versus exposing it as a *tool*.

**Tests:** Context Engineering, Agent Engineering, L3

**What a strong answer covers:**
- Context = always-loaded tokens the model reads every turn; tools = on-demand capabilities the model *chooses* to call. The decision is fundamentally about access pattern and cost.
- Put in context: stable, high-frequency, small information (coding conventions, current task spec, the function you're editing, key types). Things needed *every* turn.
- Expose as tool: large, dynamic, or occasionally-needed data (the database, the current weather, a 500-page doc, search). Pay the token cost only when actually used.
- "Just-in-time" retrieval: load a file's contents via a tool call when the model decides it's relevant, rather than pre-loading 50 files it might not need.
- Tool *descriptions* are themselves context — bloated MCP servers with 40 tools poison the context window before you've done anything. Curate tool surface area.
- Tradeoff: tools add latency (extra round trips) and the model can choose wrong; context is reliable but expensive and crowds out reasoning room.

**Red flags:**
- Thinks "more tools = more capable" with no awareness of tool-description token cost or selection errors.
- Can't articulate why you wouldn't just dump everything into the system prompt.

---

### Q: How would you design memory for an agent that runs over days or weeks?

**Tests:** Context Engineering, Agent Engineering, L4

**What a strong answer covers:**
- Distinguishes memory *types*: working memory (current context window), short-term/episodic (recent session history), long-term/semantic (facts, preferences, learned procedures).
- Working memory is the context window itself — finite, must be actively managed (compaction, eviction).
- Long-term memory lives *outside* context: a store (vector DB, key-value, files, a `MEMORY.md`, knowledge graph) that the agent reads from and writes to via tools — not auto-injected.
- Write path is the hard part: *what* gets promoted to long-term memory and when? Heuristics, reflection steps, or an explicit "remember this" tool. Avoid writing noise.
- Read path: retrieve relevant memories per task, not the whole store. Same retrieval discipline as RAG.
- Memory hygiene: dedup, decay/TTL, contradiction resolution (newer overrides older), and avoiding "memory poisoning" where a bad fact compounds.
- Concrete patterns: Claude's memory tool + context editing, Letta/MemGPT-style tiered memory, LangGraph checkpointing/store, file-based scratchpads the agent maintains itself.
- Long-horizon tasks: structured external state (a TODO file, a plan doc) so the agent can recover after compaction or a crash, instead of relying on the window holding everything.

**Red flags:**
- "Just keep appending everything to the conversation history."
- Conflates memory with a bigger context window.
- No write policy — assumes everything should be remembered, or never addresses retrieval relevance.

---

### Q: When is MCP the wrong choice?

**Tests:** MCP, Context Engineering, L3

**What a strong answer covers:**
- MCP shines for *reusable, standardized* integrations across multiple agents/clients (a shared GitHub server, a database server consumed by Claude Desktop, Cursor, and a custom agent).
- Wrong when a single inline function/tool would do — MCP adds a server process, transport, auth, and protocol overhead for zero benefit on a one-off.
- Wrong when it bloats context: every connected MCP server injects all its tool definitions into the window. Ten servers with dozens of tools each = thousands of tokens of descriptions and worse tool selection before any work happens.
- Wrong for tight, latency-sensitive, in-process logic — a direct SDK/library call beats a protocol round-trip.
- Wrong when you need fine control over *what data crosses the boundary*; some MCP servers return huge raw payloads that flood context (e.g., a tool dumping a full API response). You'd rather have a purpose-built tool that returns exactly the distilled result.
- Security/trust surface: an MCP server is code with access to your tools and data; prompt-injection via tool results and over-broad scopes are real risks.
- Mentions 2025-era practice: tool filtering/allowlisting, lazy-loading tool defs, or "code execution with MCP" patterns that load tools on demand to keep context lean.

**Red flags:**
- "MCP is always the right way to connect tools."
- No awareness that MCP tool definitions consume context budget.
- Can't name a single scenario where a plain function call is better.

---

### Q: What is "context rot" and how do you fight it?

**Tests:** Context Engineering, L3, L4

**What a strong answer covers:**
- Definition: model performance degrades as the context window fills, even below the stated limit. Retrieval accuracy and reasoning drop; the model gets "distracted" by stale or irrelevant tokens. Not the same as hitting the hard token cap.
- Empirically: long contexts suffer "lost in the middle," and effective performance falls well before the advertised 200K/1M limit — benchmarks like NoLiMa / long-context retrieval evals show this.
- Failure modes in agents: accumulated tool outputs, old failed attempts, verbose logs, and resolved sub-tasks all linger and dilute signal.
- Mitigations: aggressive context compaction/summarization, evicting completed tool results, pruning failed-attempt noise, isolating sub-tasks in sub-agent contexts that return only a summary.
- Structure helps: keep the active task, plan, and recent state high-salience (near the end / clearly delimited); push reference material to tools.
- Measure it: don't trust the window size; test your agent's accuracy at realistic context fills.

**Red flags:**
- Never heard of it; equates context limits purely with the token cap.
- "Bigger context windows solve this" — exactly backwards.

---

### Q: Explain prompt caching. How does it change how you structure prompts and agent loops?

**Tests:** Context Engineering, Deployment, L3

**What a strong answer covers:**
- Mechanics: providers cache the KV state of a stable prefix; subsequent calls reusing that exact prefix get a large latency reduction and cost discount (cache reads are ~10% of input cost on Anthropic; ~90% savings on hits).
- Ordering is everything: put *stable* content first (system prompt, tool defs, few-shot examples, large static docs), *volatile* content last (the user's latest turn). Any change before a cache breakpoint invalidates everything after it.
- Cache breakpoints: place them deliberately at the end of stable segments. Anthropic uses explicit `cache_control` markers.
- Agent loops benefit massively: the system prompt + tool defs + growing transcript form a stable, growing prefix — each turn re-reads the cached prefix cheaply. Don't reorder or mutate earlier turns or you blow the cache.
- TTL awareness: caches expire (e.g., 5-minute default, optional longer TTL), so bursty/idle patterns matter for hit rate.
- Anti-patterns that destroy hit rate: injecting a timestamp or per-request ID early in the prompt, non-deterministic tool ordering, editing history.
- Interaction with compaction: summarizing mid-conversation rewrites the prefix and invalidates the cache — a real tradeoff between context hygiene and cache economics.

**Red flags:**
- Thinks caching is automatic/free with no structural implications.
- Puts dynamic content (timestamps, user input) at the *top* of the prompt.
- Unaware that any earlier-token change invalidates the downstream cache.

---

### Q: How do you decide a chunking strategy for a code/RAG retrieval system?

**Tests:** Context Engineering, L3

**What a strong answer covers:**
- "It depends on the retrieval unit you want the model to reason over." Naive fixed-size token chunks split functions and break semantics.
- For code: chunk by structure — functions, classes, methods (AST/tree-sitter based), keeping signatures and docstrings together. A chunk should be a coherent reasoning unit.
- For prose/docs: respect document structure (headings, sections), use semantic/recursive splitting, and add overlap to avoid losing cross-boundary meaning.
- Metadata matters: attach file path, symbol name, line range, and parent context so retrieved chunks are self-locating and the agent can expand them.
- Chunk size vs. retrieval precision tradeoff: small chunks = precise but lose context; big chunks = context-rich but dilute embeddings and waste tokens.
- Advanced patterns: contextual retrieval (prepend a generated summary of where the chunk sits, per Anthropic's "Contextual Retrieval"), parent-document / small-to-big retrieval (embed small, return large), hybrid BM25 + embeddings, and reranking.
- Honest take for code agents in 2026: agentic grep + LSP/symbol navigation often beats embedding chunking entirely; embeddings are a complement, not the default.

**Red flags:**
- "Split every 512 tokens with 50 overlap" as a universal answer with no reasoning.
- No mention of metadata, structure-awareness, or reranking.
- Believes chunking + top-k cosine similarity is the state of the art for code.

---

### Q: An agent task runs for 200 turns and the context overflows. What's your compaction strategy?

**Tests:** Context Engineering, Agent Engineering, L4

**What a strong answer covers:**
- Don't wait for overflow — trigger compaction proactively at a threshold (e.g., 70-80% of usable window, which is below the rot point).
- What to keep verbatim: the original goal/spec, the current plan, recent turns, and any irreversible decisions or IDs.
- What to summarize: old tool outputs, resolved sub-tasks, exploratory dead ends — collapse to a few lines of "what we learned."
- What to drop entirely: redundant logs, full file dumps already acted on, failed attempts (keep the *lesson*, not the transcript).
- Externalize state: persist a structured plan/progress file (a TODO, a scratchpad) so summarization doesn't lose the thread; the agent re-reads it after compaction. This is how you survive crashes too.
- Sub-agent isolation: spin off research/build subtasks into separate contexts that return only a distilled result, keeping the orchestrator's window lean (LangGraph subgraphs, Claude Code sub-agents).
- Watch the cache tradeoff: rewriting history for a summary invalidates prompt cache, so batch compactions rather than doing them every turn.
- Reference real tooling: Claude Code's auto-compaction / context editing, Claude's memory tool, LangGraph state reducers/trimming.

**Red flags:**
- "Just summarize the whole conversation into one paragraph" with no notion of what must be preserved.
- Relies entirely on a bigger window instead of managing context.
- No external state — assumes the window is the only memory.

---

### Q: How do you measure an agent's success rate?

**Tests:** Evaluation, Agent Engineering, L4

**What a strong answer covers:**
- Define "success" task-by-task with a verifiable end state — not vibes. Outcome-based eval: did the test suite pass, was the PR mergeable, did the row appear in the DB, did the ticket get resolved.
- Build an eval set of representative tasks with ground-truth checks; run the agent N times (agents are stochastic) and report pass@k, pass^k (consistency), and variance — not a single lucky run.
- Trajectory vs. outcome: outcome metrics (did it succeed) plus process metrics (tool-call efficiency, number of turns, cost/tokens per task, latency, human interventions needed).
- LLM-as-judge for fuzzy criteria, but calibrate it against human labels and watch for judge bias; reserve it for things you can't check programmatically.
- Real harnesses/benchmarks as reference points: SWE-bench (verified) for coding agents, τ-bench / tool-use evals for tool calling, plus your own domain eval set.
- Failure analysis loop: categorize failures (wrong retrieval, context rot, bad tool selection, hallucinated output) and trace them back to context/prompt/tool design.
- Online metrics in production: success rate, intervention rate, cost per resolved task, regression tracking across model upgrades.

**Red flags:**
- "I read a few outputs and they looked good."
- Single-run accuracy with no notion of stochasticity, cost, or variance.
- No automated/verifiable check; relies entirely on an unvalidated LLM judge.

---

### Q: A teammate says "we have a 1M token window now, we can stop doing RAG." How do you respond?

**Tests:** Context Engineering, L3, L4

**What a strong answer covers:**
- Big windows reduce *some* retrieval need but don't eliminate it. Three reasons RAG/retrieval stays: cost (you pay per token every call), latency (huge prompts are slow), and quality (context rot — effective performance degrades well before 1M).
- Caching helps cost on stable prefixes, but volatile, per-query data still can't all live in context.
- Corpora are bigger than any window: a knowledge base, the whole web, a 50GB codebase — retrieval is the only option.
- The right framing: long context and retrieval are complements. Use the window for the *working set*; use retrieval/tools to pull the right working set in.
- Mentions that even "long context" providers recommend retrieval for accuracy on large corpora, and that benchmarks show degraded long-context recall.

**Red flags:**
- Agrees uncritically — "yeah, big windows kill RAG."
- Only argues cost, missing the quality/context-rot dimension.

---

### Q: How do you keep a coding agent on track during a long-horizon, multi-step task?

**Tests:** Context Engineering, Agent Engineering, L4

**What a strong answer covers:**
- Externalize the plan: have the agent write an explicit, checkable plan/TODO to a file first, then work it item by item, updating status. This is the anchor that survives compaction and refocuses each turn.
- Re-grounding: periodically re-read the goal and plan so drift is corrected; the latest, most salient tokens should restate the objective.
- Decompose into bounded sub-tasks with clear acceptance criteria; use sub-agents for isolated work so the main context stays focused and clean.
- Verification gates between steps: run tests/lints after each change so errors surface immediately instead of compounding 30 turns later.
- Manage context actively: evict completed-step noise, summarize, keep only what the next step needs.
- Recovery: design for the agent crashing or being compacted — persistent state (plan file, progress markers) lets it resume. LangGraph checkpoints, Claude Code's plan mode + `CLAUDE.md`, structured scratchpads.
- Knows the failure mode: without external structure, long-horizon agents drift, forget the goal, repeat work, or get lost in the middle of their own history.

**Red flags:**
- "Give it a good prompt and let it run" with no plan, no checkpoints, no verification.
- Relies solely on the model holding the whole task in its head.

---

### Q: A user complains your support agent gives wrong answers on long conversations but is fine on short ones. Diagnose it.

**Tests:** Context Engineering, Evaluation, L4

**What a strong answer covers:**
- Prime suspect: context rot / lost-in-the-middle. Early-conversation facts get buried as history grows; retrieval accuracy over the transcript drops.
- Accumulated noise: stale tool outputs, earlier (now-wrong) assumptions, contradictory turns the model weighs equally with current truth.
- Diagnose methodically: reproduce with long vs. short transcripts, check where the right info sits in context, log token counts at failure, test whether trimming/summarizing history fixes it.
- Fixes: compaction/summarization of old turns, re-injecting key facts (the resolved customer details) at the end, retrieval over conversation history instead of raw replay, keeping a structured running summary of the case.
- Check whether prompt-cache-driven history reuse is pinning stale content, and whether the system prompt's important instructions are getting drowned.
- Validate with an eval set of long-conversation scenarios, not anecdotes.

**Red flags:**
- Jumps straight to "the model is dumb, upgrade it" or "raise temperature."
- No hypothesis about position/length effects; no plan to measure where in context the failure originates.

---

### Q: Your MCP server returns a 30KB JSON blob per call and it's wrecking your agent. What do you do?

**Tests:** MCP, Context Engineering, L3, L4

**What a strong answer covers:**
- Root cause: tool *results* are context too. A fat raw payload floods the window, triggers rot, raises cost, and crowds out reasoning — common with database/API MCP servers that return everything.
- Fix at the tool boundary: make the tool return only what the model needs — filter fields, paginate, summarize, or accept query parameters that narrow the result server-side.
- Build a purpose-fit tool instead of exposing a raw API passthrough; the tool should do the distillation, not the model.
- Reference response, not inline: have the tool write the blob to a file/store and return a handle + summary; the agent fetches specifics on demand (code-execution / file-handle patterns).
- Context editing/eviction: drop old large tool results once consumed so they don't persist across turns.
- Tool curation: if the server exposes many such tools, allowlist/lazy-load the ones this agent actually needs to keep both definitions and outputs lean.

**Red flags:**
- "Just increase the context window."
- Treats tool output as free and never considers trimming, pagination, or returning a reference instead of the payload.
