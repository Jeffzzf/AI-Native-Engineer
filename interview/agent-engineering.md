## Agent Engineering

Real-world interview questions for evaluating how engineers design, ship, and operate LLM agents — tool calling, memory, planning loops, error recovery, reliability, and the single-vs-multi-agent decision.

---

### Q: How do you make Claude Code (or any coding agent) understand a million-line repo?

**Tests:** Context Engineering, Agent Developer (L3), AI System Designer (L4)

**What a strong answer covers:**
- The honest framing: you don't "fit" a million lines into context — you make the agent *retrieve and navigate* on demand. The model never sees the whole repo; it sees a working set.
- Layered context: a small, hand-curated `CLAUDE.md` / `AGENTS.md` at the root and per-package, describing architecture, conventions, build/test commands, and "where things live." This is the cheapest, highest-leverage win.
- Agentic search over embeddings: modern coding agents (Claude Code, Cursor) lean heavily on `grep`/`ripgrep`/`glob` + reading files just-in-time rather than pre-built vector indexes. Candidate should know *why* — exact-match code search beats fuzzy semantic recall for symbols, and the agent can reason about what to grep for next.
- When embeddings/indexes DO help: natural-language "where is X handled" queries, cross-language search, onboarding. Tools like Sourcegraph, Cursor's index, or a custom RAG over docs/ADRs.
- Decomposition: point the agent at the relevant subtree/package, not the root. Use a subagent to produce a "map" of the relevant slice, then hand that summary to the implementing agent.
- Managing the context window over a long session: compaction/summarization, pruning stale file reads, sub-agents that return distilled results instead of raw dumps.
- Repo-side investment: good module boundaries, a monorepo map, codeowners, and reproducible `make test`/`task` commands make the agent dramatically more effective. Agent-readiness is a property of the *codebase*, not just the tool.

**Red flags:**
- "Just increase the context window / use a 1M-token model and paste the repo in." Shows no understanding of cost, latency, or attention degradation ("lost in the middle").
- Believes a single vector DB embedding pass solves it.
- No mention of `CLAUDE.md`/conventions files or just-in-time file reading.
- Thinks "fine-tune on the repo" is the first move.

---

### Q: How would you design an agent's memory?

**Tests:** Agent Developer (L3), AI System Designer (L4), Context Engineering

**What a strong answer covers:**
- Separates the *types* of memory rather than treating it as one blob:
  - **Working / short-term:** the current context window + recent tool results. Managed via truncation, summarization, and compaction.
  - **Episodic:** what happened in past sessions/runs (task X was attempted, this approach failed). Often a log + retrieval.
  - **Semantic / factual:** durable facts about the user, codebase, domain — stored as structured records or a knowledge base.
  - **Procedural:** learned how-to / reusable skills, often baked into prompts, tools, or `CLAUDE.md`-style files.
- Storage choices mapped to access pattern: scratchpad files for the current task, a vector store for fuzzy recall, a SQL/document store for exact structured facts (user prefs, entity IDs), a graph for relationships.
- Retrieval is the hard part, not storage: how do you decide *what* to pull back into context, and how do you avoid poisoning context with stale or wrong memories? Recency, relevance, and salience scoring; letting the agent *write* memory explicitly vs. auto-capturing everything.
- Memory hygiene: TTLs, deduplication, conflict resolution (the user changed their mind), and the danger of "memory rot" compounding errors over long horizons.
- Concrete tools: Claude/Cursor memory files, Letta/MemGPT-style tiered memory, mem0, LangGraph checkpointers + store, or just plain Markdown files the agent reads/writes (often underrated and most debuggable).
- Cost/latency tradeoffs: every memory read competes for context budget; more memory is not better.

**Red flags:**
- "Put everything in a vector database and retrieve top-k." No distinction between memory types or access patterns.
- No notion of forgetting, conflict, or staleness.
- Treats the full chat history as "memory" and never compacts.
- Can't explain how the agent decides *what* to remember or recall.

---

### Q: When is MCP the wrong choice?

**Tests:** MCP, Agent Developer (L3), AI System Designer (L4)

**What a strong answer covers:**
- Understands what MCP actually is: a standardized protocol for exposing tools/resources/prompts to agents, so any MCP-compatible client (Claude Desktop, Claude Code, Cursor) can connect. It's about *interoperability and reuse across clients*, not magic.
- MCP is the wrong choice when:
  - **You control both sides and only one client.** A direct function/tool call or plain SDK is simpler — no server process, no protocol overhead. Don't add MCP for a single in-process integration.
  - **Latency-critical or high-frequency calls.** The extra hop and serialization can hurt; a native library call is faster.
  - **The "tool" is really just a prompt or a static doc** — you don't need a server for that.
  - **Security/blast-radius concerns.** Many MCP servers grant broad access; an over-scoped server (e.g., full filesystem or unrestricted shell) is a liability. Prompt-injection through tool results is a real attack surface.
  - **Too many tools.** Loading 50 MCP servers blows up the context with tool definitions and degrades tool-selection accuracy. Tool sprawl is a real failure mode.
- Knows the alternatives: direct tool calls, plain HTTP APIs, code-execution tools (let the model write code that calls libraries), or framework-native tools (LangGraph/LangChain tools).
- The mature take: MCP shines for *reusable, cross-client, third-party* integrations (GitHub, Slack, a database) — not as the default wrapper for everything.

**Red flags:**
- "MCP is always better, it's the standard." Cargo-culting.
- Doesn't know MCP is a protocol vs. an API or a model feature.
- No awareness of security or tool-count/context-bloat downsides.
- Can't name a single case where a direct tool call beats MCP.

---

### Q: How do you measure an agent's success rate?

**Tests:** Evaluation, AI System Designer (L4)

**What a strong answer covers:**
- Defines "success" per task type *before* building evals. For a coding agent: does the patch apply, compile, and pass tests (SWE-bench-style verifiable outcomes)? For a support agent: did it resolve the ticket without escalation? Outcome-based where possible.
- Distinguishes **end-to-end task success** (did the whole job get done) from **step-level / trajectory metrics** (correct tool chosen, no hallucinated args, recovered from errors).
- Builds a labeled eval set of real tasks, with deterministic checks (assertions, golden outputs, code execution) preferred over LLM-as-judge. Uses LLM-as-judge only for subjective dimensions, and validates the judge against human labels.
- Tracks the full picture, not just accuracy: success rate, cost per task, latency, number of steps/tool calls, human-intervention rate, and failure taxonomy (why did it fail — wrong plan, bad tool call, gave up, looped).
- pass@1 vs pass@k and variance: agents are non-deterministic; report multiple runs and confidence, not a single lucky number.
- Regression harness in CI: every prompt/model/tool change is re-run against the eval set. Catches silent regressions from model upgrades.
- Production telemetry: tracing (LangSmith, Langfuse, Braintrust, OpenTelemetry-based), online feedback signals, and shadow/canary evaluation. Offline eval and online eval are both needed.

**Red flags:**
- "We eyeballed a few outputs and it looked good." No dataset, no regression suite.
- Only uses an LLM judge with no validation against ground truth.
- Reports a single accuracy number with no cost, latency, or variance.
- Has no failure taxonomy — can't say *why* it fails.

---

### Q: When should an agent loop terminate? How do you prevent infinite loops and runaway cost?

**Tests:** Agent Developer (L3), Agent reliability

**What a strong answer covers:**
- Multiple termination conditions, not just "the model says done":
  - **Goal satisfied:** a verifiable success check passes (tests green, output validates against a schema).
  - **Hard budgets:** max steps/tool-calls, max tokens, max wall-clock, max dollars. Non-negotiable backstops.
  - **No-progress detection:** same tool + same args repeated, oscillation between two states, or repeated identical errors → break and escalate.
  - **Confidence/uncertainty:** agent explicitly signals it's stuck and hands off to a human.
- Why "let the model decide when it's done" alone is dangerous: models over-claim completion or get stuck retrying. You need *external* guardrails the model can't override.
- Escalation paths: terminate-and-ask-human vs. terminate-and-fail. A good agent fails loudly with a useful trace, not silently or by looping forever.
- Idempotency and partial-progress: on termination, leave the system in a recoverable state; checkpoint so work isn't lost.
- Real-world hooks: timeouts, circuit breakers, kill switches, and per-task spend caps — same reliability engineering as any distributed system.

**Red flags:**
- "The agent stops when it outputs a final answer / a stop token." Single point of control, no backstops.
- No cost or step budget.
- No loop/oscillation detection.
- Never considers human-in-the-loop or graceful failure.

---

### Q: Single agent vs. multi-agent — how do you decide, and what are the failure modes of multi-agent systems?

**Tests:** AI System Designer (L4), AI-Native Architect (L5)

**What a strong answer covers:**
- Default bias toward **a single capable agent with good tools** — it's simpler, cheaper, easier to debug. Reach for multi-agent only when there's a concrete reason.
- Good reasons to split:
  - **Context isolation:** separate concerns get separate context windows so they don't pollute each other (e.g., a research subagent returns a summary, not its raw 50 tool calls).
  - **Parallelism:** independent subtasks run concurrently (fan-out search, parallel file edits).
  - **Specialization:** different system prompts/tools/models per role (a cheap model triages, an expensive one reasons).
- Architectures: orchestrator-worker (a lead agent delegates to subagents), pipeline/sequential, and peer-to-peer (A2A). Knows orchestrator-worker is the most controllable.
- Failure modes specific to multi-agent: error propagation across handoffs, ballooning token cost (each agent re-reads context), coordination/consistency bugs, loss of shared state, harder debugging/tracing, and emergent behavior that's hard to evaluate. Cites the well-known finding that multi-agent burns far more tokens than single-agent for the same task.
- When tasks need a *shared* evolving context (most coding tasks), multi-agent often hurts because state gets fragmented. When tasks are *parallelizable and read-heavy* (research), it shines.
- A2A / agent-to-agent protocols and when cross-org agent interop actually matters vs. premature complexity.

**Red flags:**
- "Multi-agent is more powerful, so use a swarm of agents." Complexity for its own sake.
- No cost awareness (multi-agent can be 4-15x the tokens).
- Can't articulate context isolation as the real driver.
- Treats "manager + workers" as obviously correct without naming coordination/debugging costs.

---

### Q: An agent calls a tool and it fails (timeout, 500, malformed args, rate limit). How do you design error recovery?

**Tests:** Agent reliability, Agent Developer (L3), Coding (L1)

**What a strong answer covers:**
- Distinguishes error classes and handles each differently:
  - **Transient** (timeout, 429, 503): retry with exponential backoff + jitter, capped attempts. Standard distributed-systems hygiene.
  - **Malformed args / schema violation:** feed the validation error back to the model so it can self-correct; constrain with strict tool schemas / structured outputs to prevent it upstream.
  - **Permanent / semantic** (404, "no such record", auth failure): don't retry blindly — surface it to the model to choose a different approach, or escalate.
- The feedback loop: error messages should be *model-readable* and actionable. A good error tells the agent what to do next; a stack trace dump wastes context.
- Guardrails so recovery doesn't become an infinite retry loop (ties to termination conditions — same retry counter and budget).
- Idempotency keys and safe-retry design for side-effecting tools (don't double-charge a card on retry).
- Validation layers outside the model: schema validation, sandboxing for code execution, and "verify the result" steps (did the file actually change? did the API return what we expected?).
- Observability: log every tool call, args, result, and retry so failures are debuggable and feed back into evals.

**Red flags:**
- "Just retry the tool call." Same args, no backoff, no classification, no cap.
- Treats all errors identically.
- No idempotency awareness for side-effecting operations.
- Returns raw stack traces into context with no shaping.

---

### Q: How do you design the planning loop for an agent? ReAct vs. plan-then-execute vs. letting the model freestyle?

**Tests:** Agent Developer (L3), AI System Designer (L4)

**What a strong answer covers:**
- Knows the main patterns and their tradeoffs:
  - **ReAct (reason + act interleaved):** flexible, adapts step-by-step, good for exploratory tasks; can wander or loop.
  - **Plan-then-execute:** generate a plan upfront, then execute steps; better for long/structured tasks, cheaper to parallelize, easier to checkpoint; brittle if the plan is wrong and there's no replanning.
  - **Plan + reflect/replan:** execute, observe, and revise the plan when reality diverges. Most robust, more expensive.
- The modern pragmatic view: for coding, a lightweight "make a todo list, work the list, check off items, re-plan when blocked" loop (as Claude Code does) beats elaborate planning frameworks. Explicit task lists keep long tasks on track and visible.
- When to add structure: longer horizon, higher stakes, and need for human review of the plan before execution → upfront planning + approval gate.
- Reflection/self-critique steps improve quality but cost tokens and latency — apply selectively, not on every step.
- Decoupling planning model from execution model (a stronger model plans, a cheaper one executes).
- Knows frameworks (LangGraph for explicit state-machine control, vs. lighter agent loops) and when graph-based orchestration earns its complexity.

**Red flags:**
- Only knows one pattern and applies it everywhere.
- "Let the model figure it out" with no replanning or progress tracking.
- Over-engineers a complex planner for a task a simple ReAct loop handles.
- No notion of human approval gates for high-stakes plans.

---

### Q: How do you make an agent reliable enough to run unattended (or semi-autonomously) in production?

**Tests:** Agent reliability, AI System Designer (L4), Deployment

**What a strong answer covers:**
- Reliability is engineered, not prompted: budgets, timeouts, circuit breakers, retries, and kill switches around a fundamentally non-deterministic core.
- Scoping the blast radius: least-privilege tool access, sandboxed execution (containers/VMs for code), read-only by default with explicit gates for write/destructive actions, allowlists for commands and domains.
- Human-in-the-loop tiering: full autonomy for low-risk/reversible actions, approval gates for irreversible or high-impact ones (deploys, payments, deletes, external comms). "Autonomy proportional to reversibility and cost of error."
- Verification steps baked into the loop (the agent checks its own work against objective criteria) rather than trusting self-reported success.
- Observability and tracing on every run (Langfuse/LangSmith/Braintrust/OTel), with alerting on cost spikes, failure-rate, and intervention-rate.
- Idempotency and recoverability: checkpointing, safe replays, and the ability to resume or roll back.
- Eval-gated deployment: prompt/model/tool changes go through a regression suite; canary/shadow new versions before full rollout.
- Prompt-injection and data-exfiltration defenses for agents that read untrusted content (web, emails, tickets).

**Red flags:**
- "We tested it a lot and it works." No runtime guardrails.
- Gives the agent unrestricted shell/filesystem/network and full autonomy on destructive actions.
- No tracing, no spend caps, no rollback.
- Treats prompt injection as not their problem.

---

### Q: How do you keep tool-calling accurate when an agent has dozens of tools available?

**Tests:** Agent Developer (L3), Context Engineering, MCP

**What a strong answer covers:**
- Recognizes the core problem: too many tools degrade selection accuracy and bloat the context with definitions. Tool sprawl is a leading cause of agent failure.
- Mitigations:
  - **Curate aggressively** — only load the tools relevant to the task. Dynamic/just-in-time tool loading or namespaced toolsets per phase.
  - **Clear, distinct tool descriptions and schemas** — overlapping or vague tools cause mis-selection. Name and document them for the *model*, with examples.
  - **Hierarchy / retrieval over tools** — a router or "tool search" so the agent fetches the right tool definitions instead of seeing all of them (relevant to large MCP setups; mirrors how this very environment defers tools and searches for them).
  - **Code-execution tools** — instead of N narrow tools, give the model one "run code" tool plus libraries; it composes calls itself, reducing tool count and context bloat.
  - **Constrained/structured outputs** to prevent malformed args; validate and feed errors back.
- Evaluation: measure tool-selection accuracy and arg-correctness as their own metrics, not just end-task success.

**Red flags:**
- "Just give it all the tools, the model is smart." Ignores accuracy degradation and context cost.
- No awareness that tool descriptions are prompt engineering.
- Never validates tool arguments.
- Doesn't know about tool-retrieval / code-execution patterns to reduce count.

---

### Q: How do you debug an agent that "did the wrong thing"? Walk me through your process.

**Tests:** Agent reliability, Evaluation, AI System Designer (L4)

**What a strong answer covers:**
- Starts from a **trace**: the full sequence of prompts, tool calls, args, results, and model reasoning. You can't debug agents without observability (LangSmith/Langfuse/Braintrust/OTel spans). "If you can't replay it, you can't fix it."
- Localizes the failure to a stage: bad context/retrieval, wrong plan, wrong tool selected, bad tool args, tool returned bad data, model misread a result, or termination logic gave up/looped.
- Distinguishes systematic failures (reproducible, fixable via prompt/tool/context changes) from stochastic ones (variance — needs multiple runs to characterize).
- Reproduces with fixed seeds/inputs where possible; runs the same case k times to see if it's deterministic.
- Fix hierarchy: improve context/tool descriptions and add guardrails before reaching for a different model or fine-tuning. Cheapest, most targeted lever first.
- Adds the failing case to the eval/regression set so it can't silently come back.
- Knows common root causes: context pollution, stale memory, ambiguous tool schemas, prompt injection from tool results, missing termination conditions.

**Red flags:**
- "Re-run it and hope it works." No tracing, no root-cause.
- Jumps straight to swapping models or fine-tuning.
- Doesn't add a regression test after fixing.
- Can't name the stages of an agent loop where failure can occur.

---

### Q: When does an agent add real value over a deterministic workflow or a simple script + LLM call?

**Tests:** AI System Designer (L4), Workflow Automation

**What a strong answer covers:**
- The mature framing (echoing the industry "workflows vs. agents" distinction): use the *least* agentic thing that works. Most production "AI features" should be deterministic pipelines with LLM steps, not open-ended agents.
- Agents earn their complexity when: the path is genuinely unknown ahead of time, the task needs dynamic decision-making/branching, the number of steps varies per input, and tool use must adapt to intermediate results.
- Workflows win when: the steps are known and fixed, you need predictability, low latency, low cost, and easy debugging. Prompt-chaining, routing, and parallelization cover a huge fraction of use cases without an autonomous loop.
- Cost/reliability tradeoff: agents are slower, pricier, and less predictable. That non-determinism is acceptable only when the flexibility pays for it.
- Hybrid is common: a deterministic outer pipeline with one bounded agentic step inside it.
- Gives a concrete example each way (e.g., classify-and-route a support ticket = workflow; "investigate this production incident across logs, code, and dashboards" = agent).

**Red flags:**
- "Everything should be an agent." Trend-chasing.
- No cost/latency/predictability tradeoff in the answer.
- Can't give a case where a plain workflow or single LLM call is the right tool.
- Equates "agent" with "anything that calls an LLM."

---

### Q: How do you handle context window limits over a long-running agent session?

**Tests:** Context Engineering, Agent Developer (L3)

**What a strong answer covers:**
- Treats the context window as a scarce, actively-managed budget — not a place to dump everything. More context is not better; it degrades attention and raises cost/latency.
- Techniques: compaction/summarization of older turns, pruning stale tool outputs and file reads, externalizing state to files/memory and re-reading on demand, and sub-agents that return distilled summaries instead of raw histories.
- Structured scratchpads / todo files the agent reads and writes, so progress survives compaction.
- Retrieval over re-stuffing: pull back only the relevant slice when needed (just-in-time context).
- Knows model-side features: prompt caching to cheapen stable prefixes, automatic compaction in tools like Claude Code, and checkpointing in frameworks like LangGraph.
- Awareness of "context rot": as the window fills, quality and instruction-following degrade — so proactively compact before hitting limits, not at them.

**Red flags:**
- "Use a bigger context model." Single lever, ignores cost and degradation.
- Keeps the entire conversation and every tool output forever.
- No summarization, pruning, or externalized state.
- Unaware of prompt caching or context-degradation effects.
