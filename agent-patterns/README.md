## Agent Design Patterns

A field guide to the agent patterns that actually ship in 2025-2026. Every pattern below has been run in anger inside production systems — Claude Code, Cursor, Devin, LangGraph apps, internal copilots — not just demoed in a notebook.

This catalog assumes you know the basics (an LLM call, a tool schema, a system prompt). It tells you **what each pattern is**, **when to reach for it**, **when it will burn you**, and gives you a sketch you can lift into your own orchestrator.

> Capability map: most of these land at **L3 (Agent Developer)** and **L4 (AI System Designer)**. ReAct and Reflection are table stakes for L2 graduates; multi-agent orchestration and eval-in-the-loop are what separate L4 from L3.

---

### How to read the table

| Pattern | Core idea | Primary level | Cost profile |
|---|---|---|---|
| ReAct / Tool Loop | Reason → act → observe, repeat | L2→L3 | Cheap, serial |
| Plan-and-Execute | Plan once, execute steps | L3 | Medium |
| Reflection / Self-Critique | Model grades its own draft | L3 | 2x tokens |
| Adversarial Verification | Skeptics try to break a claim | L4 | High |
| Judge Panel | N judges vote on output | L4 | High, parallel |
| Loop-Until-Dry Discovery | Search until no new findings | L4 | Variable |
| Multi-Modal Sweep | Same task across text/image/code | L4 | High |
| Orchestrator-Workers | Lead delegates to sub-agents | L4 | High, parallel |
| Pipeline vs Barrier | Stream vs fan-out/join | L3→L4 | Depends |
| Memory Tiers | Working / episodic / semantic | L3→L4 | Storage |
| Context Compaction | Summarize to fit the window | L3 | Saves tokens |
| Human-in-the-Loop | Pause for approval | L3 | Latency |
| Guardrails / Validation | Constrain + check I/O | L3 | Cheap |
| Eval-in-the-Loop | Score every change in CI | L4 | Infra |

---

## 1. ReAct / Tool Loop

**What it is.** The base case of all agents: the model interleaves *reasoning* with *acting*. Each turn it either calls a tool or finishes. The tool result is appended to the context, and the loop runs again until the model emits a final answer or a step budget is hit. This is the literal control loop inside Claude Code, Cursor's agent mode, and every MCP client.

**When to use.** Default for any task that needs the model to gather information or change state — read files, run a test, query an API, search the web. If you're unsure which pattern to use, start here.

**When NOT to use.** Long multi-stage jobs where the model loses the thread halfway through (use Plan-and-Execute). Tasks with no tools (just call the model once). High-stakes single-shot decisions where you can't afford an unbounded loop without a budget cap.

```text
loop:
  thought, action = model(context)
  if action == DONE: return answer
  observation = run_tool(action)
  context += [thought, action, observation]
  if steps > MAX: break   # always cap the loop
```

---

## 2. Plan-and-Execute

**What it is.** Split cognition in two. A **planner** produces an explicit task list up front; an **executor** (often a cheaper model or a fresh ReAct loop per step) carries out each item. The plan is a first-class artifact you can inspect, edit, or replan against. This is why Claude Code writes a TODO list before touching code, and why LangGraph ships a `plan-and-execute` template.

**When to use.** Multi-file refactors, migrations, research with 5+ sub-questions, anything where a flat ReAct loop drifts or repeats work. Also when you want a human to approve the plan before any action runs.

**When NOT to use.** Short tasks (planning overhead dominates). Highly dynamic environments where the plan is stale by step two — there, prefer ReAct with periodic replanning.

```text
plan = planner(goal)            # ["step 1", "step 2", ...]
for step in plan:
    result = execute(step)      # fresh ReAct loop
    if blocked(result):
        plan = replanner(goal, done, result)
```

---

## 3. Reflection / Self-Critique

**What it is.** The model produces a draft, then a second pass critiques it against the goal and rules, and a third pass revises. "Reflexion"-style loops keep the critique as memory so the model doesn't repeat mistakes. Cheap to bolt on, surprisingly effective on reasoning and code.

**When to use.** Code generation (critique = "does this compile / handle edge cases?"), writing, math, anything with a checkable quality bar. Pairs beautifully with a real tool: let the critic *run the tests* instead of guessing.

**When NOT to use.** When you have ground truth — just verify, don't reflect. Latency-critical paths (reflection at least doubles tokens and time). Tasks where the model's self-assessment is uncorrelated with quality; an LLM is a poor judge of its own confidence on facts.

```text
draft   = model(task)
critique = model("Find every flaw in this draft", draft)
final   = model("Revise to fix:", draft, critique)
```

---

## 4. Adversarial Verification (Multiple Skeptics)

**What it is.** Instead of one critic, spawn several **independent skeptics**, each told to *break* a specific claim with a different mandate: one hunts for hallucinated citations, one checks logic, one looks for unstated assumptions. A claim survives only if no skeptic falsifies it. This is the engine behind serious deep-research harnesses.

**When to use.** Research reports, factual synthesis, security reviews, anything where a confident-but-wrong answer is expensive. The diversity of mandates catches failure modes a single critic misses.

**When NOT to use.** Creative or open-ended work with no truth to defend. Tight token budgets (each skeptic is a full pass). Tasks where claims aren't atomically checkable.

```text
claims = extract_claims(draft)
for claim in claims:
    verdicts = parallel(skeptic_i(claim) for i in mandates)
    if any(v == "REFUTED" for v in verdicts):
        flag(claim)            # drop, hedge, or re-source
```

---

## 5. Judge Panel (LLM-as-Jury)

**What it is.** Multiple judge models (or one model with multiple rubric prompts) independently score an output, then you aggregate by majority vote or mean. A panel is more robust and less biased than a single LLM judge — it smooths out the quirks of any one model and exposes disagreement as a signal.

**When to use.** Evaluation pipelines, ranking N candidate outputs, RLAIF-style preference data, gating a release ("ship only if 3/4 judges pass"). Use *different* model families when you can to decorrelate errors.

**When NOT to use.** When a deterministic check exists (unit test, schema validator, regex) — judges are slower, costlier, and noisier than code. Also avoid when the rubric is vague; garbage rubric in, garbage votes out.

```text
scores = [judge(output, rubric) for judge in panel]
verdict = aggregate(scores)     # majority / mean / min
disagreement = stdev(scores)    # high → send to human
```

---

## 6. Loop-Until-Dry Discovery

**What it is.** Keep searching until a round produces no new information. Each iteration fans out queries, dedupes against what's already known, and stops when the marginal yield hits zero ("dry"). Prevents both premature stopping and infinite crawling.

**When to use.** Web/codebase research, dependency tracing, "find all call sites," vulnerability sweeps, mapping an unfamiliar API surface. Anywhere completeness matters more than speed.

**When NOT to use.** Bounded lookups with a known answer count. Real-time UX (the loop length is unpredictable). Domains where "new" is hard to define and you'd loop forever — always add a hard round cap and a budget.

```text
known = set()
while True:
    found = fan_out_search(frontier(known))
    new   = found - known
    if not new or rounds > MAX: break
    known |= new
```

---

## 7. Multi-Modal Sweep

**What it is.** Run the *same* objective across multiple modalities or representations and reconcile the results: read the screenshot **and** the DOM, the architecture diagram **and** the code, the log graph **and** the raw metrics. Modern models (Claude, Gemini) ingest images, so a UI bug check sees both the rendered pixels and the source.

**When to use.** Front-end / UI work (Chrome DevTools MCP + screenshots), data-viz QA, debugging where the symptom is visual but the cause is textual, OCR-plus-validate pipelines, mobile testing.

**When NOT to use.** Pure text/code tasks — the extra modality is dead weight and cost. When modalities can't disagree usefully (no cross-check value).

```text
text_view  = analyze(source_or_dom)
visual_view = analyze(screenshot_or_diagram)
result = reconcile(text_view, visual_view)   # flag mismatches
```

---

## 8. Orchestrator-Workers

**What it is.** A lead agent decomposes a goal and dispatches subtasks to **specialized worker sub-agents**, each with its own context window, tools, and system prompt. Workers run in isolation and return only their results, keeping the orchestrator's context clean. This is Claude Code's Task/sub-agent tool and the spine of most "deep research" products.

**When to use.** Broad parallelizable work — research across many sources, large refactors split by module, "review this PR from security / performance / style angles." The context isolation is the real win: each worker stays focused and the lead doesn't drown.

**When NOT to use.** Tightly coupled steps where workers need to negotiate continuously (coordination cost explodes — see the multi-agent literature's warnings). Simple tasks (one agent is cheaper and more predictable). Anything where worker outputs are hard to merge.

```text
subtasks = orchestrator.decompose(goal)
results  = parallel(worker(t, fresh_context) for t in subtasks)
answer   = orchestrator.synthesize(results)
```

---

## 9. Pipeline vs Barrier (Parallel Orchestration)

**What it is.** Two ways to wire multiple steps. **Pipeline:** stage outputs stream into the next stage (A→B→C), great for throughput and early results. **Barrier (fan-out/join):** kick off N independent branches, then *block until all finish* and aggregate. Most LangGraph and orchestration bugs come from confusing these two.

**When to use.** *Pipeline* when stages have a strict data dependency and you want to start downstream work early (e.g., transcribe → summarize → translate). *Barrier* when branches are independent and the next step needs *all* of them (e.g., gather 5 sources, then synthesize once all return).

**When NOT to use.** Don't barrier when one slow branch shouldn't block useful partial output — use pipeline or speculative emission. Don't pipeline truly independent work that could run concurrently — you're leaving latency on the table.

```text
# Pipeline
for item in stream(A):  C(B(item))

# Barrier
futures = [run(branch_i) for i in N]
results = await_all(futures)     # blocks here
synthesize(results)
```

---

## 10. Memory Tiers (Working / Episodic / Semantic)

**What it is.** Stop stuffing everything into the prompt. Split memory by lifetime and access pattern:
- **Working** — the live context window; volatile, this turn only.
- **Episodic** — what happened (past sessions, decisions, traces); retrieved by recency/relevance.
- **Semantic** — durable facts and knowledge (user prefs, project conventions, a vector store or knowledge graph).

Claude Code's `CLAUDE.md` is hand-rolled semantic memory; MCP memory servers and vector DBs automate it.

**When to use.** Long-running assistants, multi-session agents, anything personalized, or systems that must "remember" prior runs. Essential once a task outgrows a single context window.

**When NOT to use.** Stateless one-shot tools — memory adds retrieval latency, staleness, and a whole new failure surface (poisoned/contradictory memories). Don't build a vector DB for a chatbot that forgets on purpose.

```text
ctx = working_memory()
ctx += retrieve(episodic, query=task, k=5)
ctx += retrieve(semantic, query=task, k=5)
answer = model(ctx)
write_back(episodic, summarize(this_session))
```

---

## 11. Context Compaction

**What it is.** When the conversation approaches the context limit, replace older turns with a structured **summary** that preserves goals, decisions, open threads, and key facts — then continue. Claude Code does this automatically ("compacting"); you can also do it manually at logical boundaries. Distinct from memory: compaction is about *fitting the window*, memory is about *durable recall*.

**When to use.** Any long-horizon agent run, big-repo coding sessions, multi-hour research. The moment your token count creeps past ~50-70% of the window, compact.

**When NOT to use.** Short tasks (no need). When losing *any* detail is unacceptable and you can instead offload to external memory or files — compaction is lossy by design. Beware compacting away the one constraint that mattered; pin critical instructions outside the compactible region.

```text
if tokens(ctx) > 0.7 * WINDOW:
    summary = model("Compress, keep goals/decisions/TODOs/facts", ctx)
    ctx = [system, pinned_constraints, summary, last_k_turns]
```

---

## 12. Human-in-the-Loop Checkpoint

**What it is.** Insert explicit approval gates where the agent pauses and asks a human before doing something irreversible or expensive — running a migration, sending an email, merging a PR, spending money. Cursor and Claude Code gate shell/edit commands; LangGraph has first-class `interrupt()` for this.

**When to use.** Write/destroy operations, production changes, anything with legal/financial/safety blast radius, and low-trust early deployments. Tier it: auto-approve reads, gate writes, hard-stop on deletes.

**When NOT to use.** High-volume autonomous workloads where a human can't keep up — there, prefer guardrails + post-hoc audit. Read-only or sandboxed actions (gating them just trains users to rubber-stamp). Over-gating kills the productivity that justified the agent.

```text
action = agent.next()
if risk(action) >= THRESHOLD:
    if not human_approves(action): 
        return agent.revise()
execute(action)
```

---

## 13. Guardrails / Validation

**What it is.** Deterministic constraints around the probabilistic core. **Input** guardrails (prompt-injection filters, allow-lists, PII redaction) protect the agent; **output** guardrails (JSON-schema validation, type checks, policy classifiers, "does this tool call touch a forbidden path?") protect the world. Tools like Pydantic/structured outputs, Guardrails-AI, and MCP server-side permission checks live here.

**When to use.** Always, in production. Especially for structured outputs, tool-calling agents, anything user-facing, and any agent with filesystem/network/shell access.

**When NOT to use.** There's no real "don't" — but don't mistake guardrails for evaluation. They catch *known* bad shapes; they won't tell you the answer is wrong, just that it's malformed. Keep them cheap and deterministic; if a guardrail needs an LLM, you've probably reached for the wrong pattern.

```text
if not input_policy.ok(user_msg): reject()
out = agent(user_msg)
if not schema.validate(out): out = repair_or_retry(out)
if policy.violates(out): block()
```

---

## 14. Eval-in-the-Loop

**What it is.** Treat your agent like software: a versioned **eval suite** runs on every prompt, model, or tool change, scoring against a fixed dataset with a mix of deterministic checks and judge panels. No eval set, no engineering — just vibes. This is the dividing line between an L3 hacker and an L4 system designer.

**When to use.** The moment an agent has real users or you're iterating on prompts/models. Wire it into CI so a "harmless" prompt tweak can't silently regress 10% of cases. Track per-case scores over time, not just an aggregate.

**When NOT to use.** Genuine throwaway prototypes. But beware: "we'll add evals later" is how teams end up unable to safely change anything. Also don't over-index on a stale eval set — refresh it from production failures or you'll optimize for yesterday's bugs.

```text
# in CI, on every change
for case in eval_set:
    out   = agent(case.input)
    score = checks(out, case.expected) + judge_panel(out, case.rubric)
    record(case.id, score)
assert pass_rate(results) >= BASELINE   # gate the merge
```

---

## Composing patterns

Real systems stack these. A production research agent is typically: **Orchestrator-Workers** (fan-out) running **Loop-Until-Dry Discovery** per worker, results passed through **Adversarial Verification**, scored by a **Judge Panel**, with **Context Compaction** keeping each window lean and **Eval-in-the-Loop** guarding every change. A coding agent is **ReAct** + **Plan-and-Execute** + **Reflection** (run the tests) + **Human-in-the-Loop** on writes + **Guardrails** on shell access.

Pick the smallest set that meets your reliability bar. Every pattern you add buys robustness and costs latency, tokens, and complexity — and the multi-agent failure modes are real. Start with ReAct, add patterns only when a concrete failure demands one, and put an eval in front of all of it.
