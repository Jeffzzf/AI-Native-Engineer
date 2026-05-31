## Workflow Automation

Interview questions for engineers who orchestrate multi-step automated work — pipelines, agents, control flow, human-in-the-loop, and the operational discipline (idempotency, retries, observability) that keeps it all from melting in production.

---

### Q: A teammate wants to "just let the agent figure out the steps" for a nightly data-sync job. When do you push back and hard-code the control flow instead of letting the model drive it?

**Tests:** Workflow Orchestration, AI System Design

**What a strong answer covers:**
- Reframes the choice as deterministic vs. model-driven control flow, and treats it as a spectrum, not a religion. The default should be: deterministic for the *flow*, model for the *judgment* inside each step.
- Use deterministic control flow when the steps are known and stable, when you need idempotency/replayability, when cost and latency matter, and when a wrong branch is expensive (financial txns, prod migrations, deletes).
- Use model-driven control flow when the input space is open-ended, the next step genuinely depends on intermediate content (e.g., triage, research, debugging), and you can tolerate variance + bounded retries.
- Names concrete patterns: a LangGraph/`StateGraph` or a plain DAG (Airflow, Temporal, Dagster) for the skeleton, with LLM calls as *nodes* — not an autonomous loop deciding everything.
- Points out that a nightly sync with known sources is the textbook case for deterministic: the model adds nondeterminism, token cost, and a new failure mode for zero benefit.
- Mentions that even "agentic" systems should pin the high-stakes transitions (approve/commit/send) to code, not to a token sample.

**Red flags:**
- "More agentic is always better / let the LLM plan everything."
- Can't articulate a single reason to prefer deterministic flow.
- Treats LangGraph as magic instead of a state machine they're responsible for designing.

---

### Q: How do you make Claude Code (or Cursor) actually understand a million-line repo?

**Tests:** Context Engineering, AI Coding, Workflow Orchestration

**What a strong answer covers:**
- Immediately rejects "stuff it all in the context window." Even at 200K–1M tokens, dumping the repo wrecks signal-to-noise, cost, and latency. The job is *retrieval and curation*, not cramming.
- Layered context strategy: a curated `CLAUDE.md` / `AGENTS.md` at root and in key subdirectories describing architecture, conventions, where things live, and how to run/test. This is the cheapest highest-leverage move.
- Lean on the agent's own tools: `grep`/`rg`, file globs, and agentic search to pull *just* the relevant files on demand rather than pre-indexing everything. Claude Code's strength is navigation, not RAG.
- For genuinely huge repos: code-aware indexing/embeddings (Cursor's index, Sourcegraph, or an MCP server exposing code search), plus symbol/dependency graphs so the agent can follow call sites.
- Decomposition: scope work to a module/package, give it a tight task, and let subagents/parallel tasks handle isolated slices. Don't ask one prompt to refactor the monolith.
- Maintain a "map" artifact (architecture doc, ADRs, module ownership) that the agent reads first — humans and agents both benefit.
- Mentions context hygiene: stale `CLAUDE.md` actively misleads the model; treat it as code that's reviewed and tested.

**Red flags:**
- "Just use a bigger context window / paste the whole thing."
- Believes more tokens = more understanding.
- No mention of curated docs, retrieval, or decomposition — only model selection.

---

### Q: How would you design agent memory for a long-running workflow assistant that operates over weeks?

**Tests:** Agent Engineering, Context Engineering, AI System Design

**What a strong answer covers:**
- Separates memory *types*: short-term/working (current task context), episodic (what happened in past runs/sessions), semantic (durable facts, preferences, learned conventions), and procedural (how to do recurring tasks).
- Distinguishes the *context window* (ephemeral, expensive, lossy) from a *memory store* (durable, queryable). Memory is a retrieval problem feeding the window, not the window itself.
- Concrete substrate choices: a vector store for semantic recall, a structured store (Postgres/KV) for facts and state, and an append-only event log for episodic/auditability. Often a scratchpad file the agent reads/writes.
- Write path is the hard part: what gets promoted from a transcript into durable memory, who/what decides, and how to avoid memory poisoning (a hallucination written once becomes "truth" forever). Favors explicit, validated writes over auto-summarizing everything.
- Forgetting/compaction: TTLs, relevance decay, dedup, and summarization so memory doesn't grow unbounded or contradict itself.
- Retrieval: query memory at task start, inject only what's relevant, and cite/scope it so the model can distinguish remembered facts from fresh reasoning.
- Mentions namespacing per user/project/tenant and the privacy/compliance implications of persisting user data.
- Bonus: references real approaches (Claude's memory tool / files, Letta/MemGPT-style tiered memory, MCP memory servers) and their tradeoffs rather than hand-waving.

**Red flags:**
- "Just keep appending to the system prompt" or "use a vector DB" as the entire answer.
- No write/forget strategy — only reads.
- Ignores memory poisoning and staleness entirely.

---

### Q: When is MCP the wrong choice?

**Tests:** MCP, Agent Engineering, Workflow Orchestration

**What a strong answer covers:**
- Understands MCP solves *dynamic tool/context discovery for agents* — a standard way to expose tools, resources, and prompts to a model. It is not a general RPC/integration framework.
- Wrong choice when the workflow is deterministic and known: a plain function call, SDK, or REST client is simpler, faster, and testable. Wrapping a fixed API in an MCP server adds a protocol, a process, and a failure mode for nothing.
- Wrong when latency/throughput matter: MCP adds a hop and serialization; high-QPS internal services shouldn't route through it.
- Tool-count bloat: loading dozens of MCP servers floods the context with tool schemas, degrades tool selection, and burns tokens every turn. Past a point, more tools = worse agent.
- Security/trust: third-party MCP servers are remote code with access to your context — prompt-injection and exfiltration surface. Not appropriate for untrusted sources without sandboxing/allowlisting.
- When you control both sides and the flow is fixed, hard-coded orchestration beats giving the model a tool and hoping it calls it correctly.
- Strong candidates note MCP shines for *user-facing agents that need to discover and combine tools at runtime* (Claude Code, IDE agents, desktop assistants) — not for backend ETL.

**Red flags:**
- Thinks MCP is "the standard, so always use it."
- Can't name a single downside (context bloat, latency, security, overkill).
- Confuses MCP with an agent framework or a message queue.

---

### Q: How do you measure an agent's success rate?

**Tests:** Evaluation, AI System Design

**What a strong answer covers:**
- Starts by defining "success" per task type — agents do open-ended work, so you need task-specific, outcome-based criteria, not a single accuracy number.
- Builds an offline eval set of representative tasks with checkable outcomes: programmatic assertions (tests pass, file exists, API returns expected state) wherever possible; LLM-as-judge with a rubric only where you can't assert; and a held-out human-graded set to calibrate the judge.
- Distinguishes *trajectory* metrics (did it take sane steps, tool-call accuracy, number of steps, cost, latency) from *outcome* metrics (did it achieve the goal). Both matter; outcome is what you ship on.
- Reports pass@1 and pass@k, plus failure taxonomy (wrong tool, hallucinated args, gave up, infinite loop, did damage). Aggregate rate hides which failures matter.
- Production measurement: instrument real runs, track success via downstream signals (human accept/reject, rework rate, rollback rate, ticket reopen), and watch for drift as models/prompts change.
- Guards against eval gaming and contamination; versions the eval set; treats evals as regression tests run in CI before prompt/model changes ship.
- Mentions cost-per-success and human-intervention rate as first-class business metrics, not just task accuracy.

**Red flags:**
- "We just eyeball the outputs" with no dataset.
- A single accuracy % with no failure breakdown.
- LLM-as-judge with no human calibration and no awareness of its biases.

---

### Q: Walk me through making a multi-step agent workflow idempotent. What breaks if you don't?

**Tests:** Workflow Orchestration, Deployment

**What a strong answer covers:**
- Defines the problem: agents retry, time out, get re-triggered, and resume from checkpoints — so any side-effecting step may execute more than once. Without idempotency, retries duplicate emails, double-charge, re-create resources, or corrupt state.
- Idempotency keys for external side effects (payment, ticket creation, message send) so the downstream system dedups. Use natural keys (request ID, content hash) so a re-run maps to the same key.
- Make steps check-then-act / upsert rather than blind insert; design "create if not exists" and store completion markers per step so resume skips finished work.
- Separate read-only reasoning steps (cheap to repeat) from mutating steps (must be guarded). Push side effects to the edges and keep the core deterministic and replayable.
- Durable execution: Temporal/Restate-style workflows that persist state and replay deterministically, or a step ledger in a DB. Distinguishes idempotency from exactly-once delivery (you can't truly get the latter; you approximate it with idempotency + dedup).
- Outbox pattern for "do work + emit event" so the two can't diverge under crash.

**Red flags:**
- Thinks "just retry" is the whole story.
- No notion of idempotency keys or completion markers.
- Lets the LLM decide whether a step "already ran."

---

### Q: Design retry and failure handling for a pipeline where one node is an LLM call, one is a flaky third-party API, and one is a database write.

**Tests:** Workflow Orchestration, Deployment

**What a strong answer covers:**
- Treats each node's failure mode differently rather than wrapping the whole thing in one retry loop.
- LLM node: retry on transient (rate-limit/5xx) with exponential backoff + jitter; but distinguish *transient* from *bad output* — a malformed/invalid result needs validation + a re-ask with corrective feedback, possibly a fallback model, not a blind retry. Cap retries to avoid burning tokens.
- Flaky API: backoff + jitter, circuit breaker to stop hammering a dead dependency, timeouts, and a dead-letter queue for exhausted retries. Respect `Retry-After`.
- DB write: must be idempotent (upsert / idempotency key) because retries are inevitable; wrap related writes in a transaction; use an outbox if it triggers downstream effects.
- Cross-cutting: classify errors (retryable vs. terminal), bound total attempts and total time, make retries idempotent end-to-end, and surface poison messages to a DLQ + alert instead of looping forever.
- Mentions saga/compensation for partial failures across non-transactional steps, and that a durable orchestrator (Temporal) gives most of this for free.

**Red flags:**
- One global `try/except: retry 3 times` for everything.
- Retries non-idempotent writes.
- Blindly retries bad LLM output as if it were a network blip; no cap, no DLQ, no circuit breaker.

---

### Q: Where do you put humans in the loop, and how do you keep the human from becoming the bottleneck?

**Tests:** Workflow Orchestration, AI System Design

**What a strong answer covers:**
- Risk-tiers the actions: auto-execute low-risk reversible steps, require approval for high-risk/irreversible ones (prod deploy, deletes, money movement, external comms). Don't gate everything — that trains humans to rubber-stamp.
- Approval *quality*: give the human a clear diff/plan/preview and a one-click approve/reject/edit, not a wall of logs. The decision must be cheaper than doing it manually or the loop is pointless.
- Patterns: pre-action approval (plan-then-execute), post-action review with easy rollback (act-then-verify), and sampling/spot-checks once trust is established. Graduated autonomy — tighten the leash for new agents, loosen as success rate proves out.
- Async approvals via Slack/PR/queue so the workflow pauses durably (checkpoint state) rather than blocking a process for hours.
- Captures human decisions as labeled data to improve evals and future automation — the human-in-the-loop is also a data flywheel.
- Measures intervention rate and approval latency as health metrics; rising interventions signal regression, all-approvals signal theater.

**Red flags:**
- "Human approves every step" with no risk tiering (creates rubber-stamping).
- Or the opposite: full autonomy on irreversible actions.
- Blocking synchronous waits with no durable checkpoint/resume.

---

### Q: An agent workflow worked great in the demo and silently fails 20% of the time in production. How do you find out why?

**Tests:** Observability, Evaluation, Agent Engineering

**What a strong answer covers:**
- Demands tracing first: every run should emit a structured trace — each step, prompt, tool call, tool result, token usage, latency, and the decision the model made. Tools: LangSmith, Langfuse, OpenTelemetry GenAI spans, Braintrust.
- "Silently fails" is itself the bug — you need success/failure signals defined and logged. Add outcome checks (assertions on final state) so failure is detectable, not anecdotal.
- Reproduce: replay failing traces with the same inputs; pin model/prompt versions so you can tell whether a model update, prompt change, or data shift caused the drift.
- Triage by failure taxonomy: tool-call errors, hallucinated args, context overflow/truncation, infinite loops, gave-up, wrong branch. Cluster the failing 20% — usually it's a few recurring patterns, not random.
- Watch the non-determinism axes: long-tail inputs, context window pressure as conversations grow, rate limits, and flaky tools masquerading as "agent" failures.
- Closes the loop: turn the failing cases into eval fixtures so the fix is regression-tested, and add alerting on the success-rate metric so the next 20% isn't silent.

**Red flags:**
- "Add more logging" with no trace structure or success metric.
- Can't name any LLM observability tooling.
- No plan to reproduce or to convert failures into evals.

---

### Q: When should a workflow be a hard-coded pipeline (DAG) versus an autonomous agent loop? Give a concrete heuristic.

**Tests:** Workflow Orchestration, AI System Design

**What a strong answer covers:**
- Heuristic: if you can draw the flowchart in advance, build the flowchart (DAG/state machine). If the path depends on content the model discovers at runtime, give it a bounded agent loop.
- DAG/pipeline wins on predictability, debuggability, cost, latency, and testability — most "AI workflows" are actually fixed pipelines with LLM steps (Anthropic's "workflows vs. agents" framing: prompt chaining, routing, parallelization, orchestrator-worker).
- Agent loop wins when the task is open-ended and the number/order of steps is unknown (debugging, research, deep refactors). Pay for it with guardrails: step budgets, timeouts, cost caps, and forced termination.
- Hybrid is usually the answer: a deterministic outer pipeline with one or two agentic nodes, not a single all-knowing loop. Routing step chooses the branch; agent handles the open-ended subtask.
- Notes that agent loops are harder to test and observe, so you only "pay" for autonomy where it buys real flexibility.

**Red flags:**
- Defaults to "build an autonomous agent" for tasks with a known, fixed flow.
- No cost/latency/testability awareness.
- Can't name the workflow patterns (chaining, routing, orchestrator-worker).

---

### Q: You're orchestrating sub-agents that run in parallel and write to shared state. What goes wrong and how do you design around it?

**Tests:** Multi-Agent Systems, Workflow Orchestration

**What a strong answer covers:**
- Identifies the failure modes: race conditions on shared memory/files, conflicting edits (two agents refactoring the same module), context duplication/explosion, and one agent's hallucination poisoning shared state others read.
- Isolation: give each sub-agent its own scratchpad/branch/worktree and merge results at a join step, rather than all writing to one mutable blob. Git worktrees or separate file namespaces for parallel coding agents.
- Coordination: an orchestrator owns the shared state and is the only writer; workers return results, the orchestrator reconciles. Avoids "everyone writes everywhere."
- Partition the work so sub-tasks are genuinely independent (map-reduce / fan-out-fan-in); if they aren't independent, parallelism is the wrong tool.
- Bounds: cap fan-out, aggregate cost/token budgets across workers, and define how conflicts are resolved (last-write-wins is usually wrong — prefer explicit merge or human review on conflict).
- Mentions that more agents ≠ better; coordination overhead and compounding error rates (each step <100% reliable) can make a multi-agent system worse than one focused agent.

**Red flags:**
- Lets all sub-agents read/write one shared state with no isolation or single-writer discipline.
- No conflict resolution strategy.
- Assumes parallel agents always beat a single agent.

---

### Q: How do you version and safely roll out a change to a production agent — new model, new prompt, new tool?

**Tests:** Deployment, Evaluation, Workflow Orchestration

**What a strong answer covers:**
- Treats prompts, tool definitions, and model IDs as versioned artifacts in source control, not strings edited in a console. Pin model versions explicitly so a provider update can't silently change behavior.
- Gate every change on the eval suite in CI: no prompt/model change ships if the success rate on the regression set drops. Catch regressions before users do.
- Progressive rollout: shadow/canary the new version against a slice of traffic, compare success rate, cost, latency, and intervention rate to the incumbent, then ramp. Keep instant rollback.
- A/B or offline-online comparison because LLM behavior shifts in non-obvious ways — a "better" prompt can regress on edge cases.
- Observability hooks so you can attribute a metric change to the specific version; feature-flag the change for fast disable.
- Notes model migrations specifically (e.g., upgrading Claude/GPT versions) require re-running evals and often prompt tuning, since the same prompt behaves differently across models.

**Red flags:**
- Edits the live prompt directly and ships to 100% of traffic.
- No eval gate, no canary, no rollback.
- Assumes a newer/bigger model is strictly better and skips re-evaluation.

---

### Q: How do you control cost and latency in a multi-step LLM pipeline without gutting quality?

**Tests:** Workflow Orchestration, Deployment

**What a strong answer covers:**
- Right-sizes models per step: cheap/fast model (Haiku-class) for routing, extraction, and classification; frontier model only where reasoning depth is needed. Most steps don't need the biggest model.
- Prompt caching for stable prefixes (system prompt, tool defs, large shared context) to cut cost and latency on repeated calls — a major lever in agent loops that resend context every turn.
- Reduces turns and tokens: trim/compact context, avoid resending full history, use structured outputs to skip re-parsing, and cap the agent's step budget so it can't loop expensively.
- Parallelize independent steps (fan-out) to cut wall-clock latency; batch where throughput-bound; stream where UX-bound.
- Sets explicit budgets/limits per run and alerts on cost-per-success; treats a rising cost-per-success as a regression, not just a bill.
- Validates each optimization against the eval set so cost cuts don't silently tank quality.

**Red flags:**
- Uses the largest model for every step "to be safe."
- Never heard of prompt caching or per-step model routing.
- Optimizes cost with no eval guardrail on quality.

---

### Q: Your agent has access to tools that can send email, delete files, and call internal APIs. How do you keep an autonomous workflow from doing real damage?

**Tests:** Agent Engineering, Deployment, Workflow Orchestration

**What a strong answer covers:**
- Least privilege: each agent/tool gets the narrowest scope and credentials it needs; no god-mode tokens. Separate read-only tools from mutating ones.
- Guardrails on irreversible/destructive actions: require human approval, dry-run/preview mode, allowlists for targets, and rate/spend limits. Make "delete" and "send" gated by policy, not by the model's discretion.
- Sandboxing: run tools in a constrained environment (containers, scoped filesystem, network egress controls) so a compromised or confused agent can't reach prod or exfiltrate data.
- Prompt-injection defense: untrusted content (web pages, emails, MCP tool results) can hijack the agent. Don't let tool output directly trigger high-privilege actions; validate, isolate untrusted context, and keep a human gate on consequential effects.
- Auditability: log every tool call with args and outcome; make actions reversible (soft-delete, outbox, undo) where possible; alert on anomalies.
- Defense in depth: deterministic policy checks in code wrap the model's intent — the code, not the token sample, enforces "you may not delete prod."

**Red flags:**
- Relies on the system prompt alone ("I told it not to delete prod") for safety.
- No sandboxing, scoping, approval gates, or audit log.
- Unaware of prompt injection via tool/MCP output.
