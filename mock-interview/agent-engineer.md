## Agent Engineer — Mock Interview

**Role scope:** End-to-end agent systems — tools, memory, workflows, MCP integrations, multi-agent orchestration, plus the reliability and evaluation harnesses that keep them from collapsing in production.

**Target level:** **L3 Agent Developer → L4 AI System Designer.** A pass at this loop means the candidate can independently ship a single reliable agent (L3) and is reaching into multi-agent design, eval harnesses, and context/memory systems (L4). L5 (digital workforce / autonomous orgs) is a bonus signal, not a bar.

**Radar dimensions in play:** Agent Engineering, Context Engineering, MCP, Workflow Automation, Evaluation, Prompt Design, Deployment. Coding and AI Coding are assumed table stakes (L1/L2) and only spot-checked.

**Format:** 45 minutes, 5 questions escalating from warm-up to open design. Roughly 5 / 7 / 8 / 15 / 10 minutes. The Q4 design question is the centerpiece — budget for it.

**How to read the rubrics:** 1 = no signal / red flag, 3 = solid L3, 5 = clear L4+. Interviewers should probe, not lecture; the best signal comes from follow-ups when the candidate hits a wall.

---

### Q1 — Warm-up: What actually makes something an "agent"? (5 min)

**Q:** "Half the things on X labeled 'AI agent' are just a prompt in a for-loop. In your own words, what's the line between an LLM workflow and an agent? Give a concrete example of each from a tool you've actually used."

#### What we're testing

- **Capability:** L2→L3 (AI-Assisted Developer → Agent Developer)
- **Dimensions:** Agent Engineering, Workflow Automation
- **Signal:** Do they have a real mental model, or are they pattern-matching on hype?

#### Scoring rubric

| Signal | Score |
|---|---|
| "Agent = anything with an LLM"; no distinction; pure buzzwords | 1 |
| Vague gesture at "it does things autonomously" with no mechanism | 2 |
| Names the key axis — the **model controls the loop / decides next action**, vs. a fixed workflow with hardcoded steps. Cites a real tool | 3 |
| Above + distinguishes *workflows* (predetermined paths, e.g. a LangGraph DAG) from *agents* (model picks tools dynamically until a stop condition), and notes the tradeoff (control/cost vs. flexibility) | 4 |
| Above + frames it in terms of who owns control flow, token/latency/cost implications, and *when you should deliberately NOT use an agent* (determinism, auditability, cost) | 5 |

#### A strong answer

"The line is **who controls the loop**. In a workflow, I write the control flow — step A, then B, branch on C. The LLM fills in slots but the path is mine. In an agent, the model decides the next action: which tool to call, with what args, and when it's done. The loop runs until the model emits a stop or hits a budget.

Concrete: a workflow is a LangGraph graph I built that does extract → classify → route, fixed edges. An agent is Claude Code — I give it a task and a toolset (bash, edit, read), and *it* decides to grep, then read three files, then edit, then run tests, looping on its own. Anthropic's framing is good here: don't reach for an agent when a workflow will do. Agents buy you flexibility on open-ended tasks but cost you determinism, predictable latency, and audit trails. If the path is known, hardcode it."

#### A weak answer

"An agent is an AI that can use tools and do tasks for you autonomously, like AutoGPT or ChatGPT with plugins. It's more advanced than a regular chatbot because it can take actions in the real world."

*Why it falls short:* No mechanism — "autonomous" and "uses tools" are restated marketing copy. Doesn't identify control flow as the distinguishing axis, can't articulate when a workflow is the better choice, and reaches for AutoGPT (a 2023 demo) rather than something they've operated. This is L2 vocabulary, not L3 understanding.

---

### Q2 — Tools & MCP: Wiring an agent to the outside world (7 min)

**Q:** "You're giving an agent access to a company's internal Postgres database and a Jira instance. Walk me through how you'd expose those. Where does MCP fit, how do you design the tool surface, and what goes wrong if you just dump 40 tools at the model?"

#### What we're testing

- **Capability:** L3 (Agent Developer)
- **Dimensions:** MCP, Agent Engineering, Context Engineering
- **Signal:** Practical tool design, MCP literacy, awareness of context/tool-overload failure modes.

#### Scoring rubric

| Signal | Score |
|---|---|
| Thinks "tool = give it raw SQL access," no schema design, no MCP awareness | 1 |
| Knows MCP exists as a buzzword but can't say what it standardizes | 2 |
| Correctly frames MCP as a standard protocol for exposing tools/resources/prompts to any client; wraps Postgres/Jira behind scoped tools rather than raw access | 3 |
| Above + designs the tool surface deliberately: narrow, well-described tools; read vs. write separation; mentions tool-overload degrading selection accuracy and how to mitigate (namespacing, dynamic tool loading, sub-agents) | 4 |
| Above + addresses auth/permission scoping per tool, injection risk on Jira free-text, idempotency/confirmation on writes, and eval of tool-selection accuracy | 5 |

#### A strong answer

"I'd put both behind **MCP servers** rather than bespoke tool code, so any client — Claude Code, Cursor, my own agent — speaks the same protocol. MCP standardizes tools (actions), resources (read-only context), and prompts. There's already a community Postgres MCP server; for Jira I'd use Atlassian's or wrap their REST API.

I would *not* expose raw SQL as a single tool. That's an injection and blast-radius nightmare. I'd design narrow tools: `get_customer_orders(customer_id)`, `search_tickets(query, status)` — each with a tight description and typed args, because the description *is* the prompt the model routes on. Reads and writes get separated; writes like `create_ticket` require explicit confirmation and are idempotent where possible.

On dumping 40 tools: tool-selection accuracy degrades as the surface grows — the model picks wrong tools, hallucinates args, and you burn context on schemas. Mitigations: namespace tools, load tools dynamically based on the task, or split into sub-agents each owning a small toolset. And I'd build an eval set of representative requests to measure tool-selection accuracy before and after, rather than eyeballing it."

#### A weak answer

"I'd use MCP to connect the database and Jira. MCP is the protocol Anthropic made for connecting AI to data sources. I'd give the agent a tool to run queries and a tool to access Jira, then write good prompts so it uses them correctly."

*Why it falls short:* Names MCP but treats "run queries" as an acceptable tool — that's raw SQL with no scoping, the exact failure the question probes. No tool-surface design, no read/write separation, no awareness of tool overload or injection, and "write good prompts" hand-waves the real engineering. Surface-level MCP awareness without the design judgment.

---

### Q3 — Memory & context: Keeping an agent coherent over a long task (8 min)

**Q:** "A coding agent is 40 turns into a refactor and starts forgetting decisions it made earlier, repeating work, or blowing the context window. What's actually happening, and how do you engineer memory and context so this doesn't happen? Distinguish the kinds of memory you'd use."

#### What we're testing

- **Capability:** L3→L4 (Agent Developer → AI System Designer)
- **Dimensions:** Context Engineering, Agent Engineering, Memory
- **Signal:** Does the candidate understand context windows as a managed resource, not infinite scrollback?

#### Scoring rubric

| Signal | Score |
|---|---|
| "Just use a bigger context model" / "increase the window" | 1 |
| Mentions summarization vaguely but no structure | 2 |
| Identifies context window limits + distinguishes working context from external/long-term memory; uses summarization/compaction | 3 |
| Above + names concrete techniques: retrieval over a vector or file store, scratchpad/structured notes (e.g. a persisted plan file), context compaction, and *what to keep vs. drop* | 4 |
| Above + reasons about context rot / position effects, separates episodic vs. semantic vs. procedural memory, and ties choices to eval (does compaction lose decisions? measure it) | 5 |

#### A strong answer

"Two things are happening: the window is filling with low-value tokens (full file dumps, tool spam), and even within the window, models suffer **context rot** — relevant facts buried mid-transcript get ignored. Bigger window isn't the fix; managing what's in it is.

I separate memory types:
- **Working context** — what's in the prompt right now. I keep it lean: tool results get truncated/summarized, not pasted whole.
- **Long-term / external memory** — persisted outside the window. For a refactor, a **structured plan file** (like Claude Code's to-do list or a `PLAN.md` scratchpad) holds decisions and progress, re-injected as needed. This is *procedural/episodic* memory.
- **Semantic retrieval** — for a big codebase, embeddings or just grep/file-read on demand so the agent pulls relevant code instead of holding it all.

The key move is **compaction**: when context gets heavy, summarize the transcript into a durable note (decisions made, files touched, next steps) and reset, carrying the summary plus the plan file forward. Anthropic's memory tooling and compaction in the SDK do exactly this. Critically, I'd eval it — a compaction that drops a key decision is a silent regression, so I'd test that decisions survive a compaction cycle."

#### A weak answer

"This is a context window problem. I'd switch to a model with a bigger context window, like one of the long-context models, so it can hold the whole conversation. I could also summarize older messages periodically to save space."

*Why it falls short:* Leads with "bigger window," which doesn't address context rot and just defers the wall. Summarization is mentioned but unstructured — no distinction between working and long-term memory, no external store, no plan/scratchpad, no retrieval, and no notion that summarization can silently lose decisions. Treats context as a storage problem rather than an engineered resource.

---

### Q4 — Open design: Build an insurance claims agent (15 min)

**Q:** "Design an agent that processes auto insurance claims end to end. A customer submits a claim with photos and a description; the agent should triage it, gather missing info, check policy coverage, flag potential fraud, and either auto-approve small claims or route to a human adjuster. Walk me through the architecture — workflow, tools, memory, multi-agent structure if any, and critically, how you'd evaluate and trust it before it touches real money. Assume I'll push on every decision."

#### What we're testing

- **Capability:** L4 (AI System Designer), reaching L5
- **Dimensions:** Workflow Automation, Agent Engineering, Memory, Evaluation, MCP, Deployment
- **Signal:** Can they compose a real multi-component agent system with human-in-the-loop, guardrails, and an eval strategy — and defend tradeoffs under pressure?

#### Scoring rubric

| Signal | Score |
|---|---|
| One mega-prompt does everything; no eval; ignores money/risk; "the LLM decides if it's fraud" | 1 |
| Linear happy-path flow; some tools named; eval = "we'd test it"; no human-in-loop or guardrails | 2 |
| Coherent workflow with distinct stages, tool calls for policy/data lookup, human handoff for large/uncertain claims, basic logging | 3 |
| Above + deliberate workflow-vs-agent choices per stage, structured state/memory across the claim, confidence thresholds gating auto-approval, fraud as a *signal* not a verdict, and a concrete eval harness (golden set, LLM-judge + deterministic checks, regression suite) | 4 |
| Above + multi-agent decomposition with clear ownership, deterministic guards on money paths (auto-approve cap, policy checks in code not vibes), observability/tracing, offline eval + online shadow mode + canary rollout, failure-mode and adversarial-input thinking, and clear human-accountability boundaries | 5 |

#### A strong answer

"First principle: **this touches money and regulated decisions, so the LLM advises, deterministic code decides** on anything irreversible. I'd build it as a stateful workflow with agentic sub-steps, not one autonomous agent free-running over a payout button.

**Architecture — orchestrated stages (LangGraph or the Agents SDK), with a persisted claim-state object as the memory backbone:**

| Stage | Type | Mechanism |
|---|---|---|
| Intake & triage | Agent | Multimodal model reads photos + description, extracts structured fields (damage type, severity, vehicle, date), classifies claim category |
| Completeness check | Workflow | Deterministic: required fields present? If not, agent drafts a follow-up message to the customer; loop until complete |
| Coverage check | Tool call | MCP/API tools into the policy system: `get_policy(id)`, `check_coverage(policy, claim_type)` — coverage logic lives in **code**, not the model's head |
| Fraud signals | Agent + tools | Model flags anomalies (inconsistent photos, duplicate claims via a lookup tool) and outputs a **risk score with reasons** — a signal, never an autonomous denial |
| Decision | Workflow | Deterministic gate: if amount < cap AND coverage confirmed AND fraud score low AND completeness OK → auto-approve; else route to human adjuster with a summary packet |
| Adjuster handoff | Human-in-loop | Agent assembles the case file; human owns the call; their decision feeds back as labeled data |

**Memory:** a structured claim record (episodic — this claim's history) plus retrieval over policy docs and prior-claims (semantic). Each agent step writes its reasoning and outputs to the record for auditability — every decision is traceable.

**Multi-agent:** I'd keep it modular — separate intake, fraud, and communication agents with narrow toolsets — but orchestrated by deterministic code, not a free-for-all. Sub-agents reduce tool overload and make each independently evaluable.

**Evaluation — the part I won't ship without:**
1. **Golden dataset** of historical claims with known outcomes. Measure extraction accuracy, coverage-decision accuracy, fraud recall/precision, and auto-approve correctness.
2. **Hybrid graders:** deterministic checks for structured outputs and money decisions (exact match against ground truth), LLM-as-judge for free-text quality (customer messages, case summaries) — with the judge itself validated against human labels.
3. **Regression suite** in CI so a prompt or model change can't silently degrade fraud recall.
4. **Adversarial set:** doctored photos, edge policies, injection attempts in the free-text description.
5. **Rollout:** offline eval → **shadow mode** (agent runs alongside humans, decisions logged not executed, compare) → **canary** on low-value claims with a hard auto-approve cap → gradual expansion. Online metrics: human-override rate, appeal/reversal rate, cost per claim.

**Guardrails:** hard cap on auto-approve dollar amount, mandatory human review above threshold or on any fraud flag, full audit log, and a kill switch. The agent never directly moves money — it produces an approved decision that a payment system executes against the deterministic gate."

#### A weak answer

"I'd build an agent with GPT or Claude that takes the claim. It reads the photos and description, then I'd give it tools to look up the policy and check for fraud. If the claim looks legit and small, it approves it automatically; otherwise it sends it to a human. I'd write a strong system prompt telling it to be careful about fraud and only approve valid claims. For testing, I'd try a bunch of sample claims and see if the outputs look right, then deploy and monitor."

*Why it falls short:* The model is making the money decision ("if it looks legit... it approves") — no deterministic gate, no auto-approve cap, no separation of advice from action on an irreversible, regulated path. Fraud detection is left to the model as a verdict rather than a scored signal feeding a human. "Strong system prompt" substitutes for guardrails. The eval is "see if outputs look right" — no golden set, no metrics, no regression suite, no shadow/canary rollout, no adversarial inputs. It's a plausible happy-path demo, not a system you'd trust with real claims. This is L3 ambition without L4 rigor.

---

### Q5 — Reliability & eval in production: When the agent flakes (10 min)

**Q:** "Your agent is live. It works ~85% of the time, but the other 15% it does something dumb — wrong tool, hallucinated argument, gives up early, or loops. You can't reproduce it locally. How do you find, fix, and prevent these regressions? What does your eval and observability stack look like?"

#### What we're testing

- **Capability:** L4 (AI System Designer)
- **Dimensions:** Evaluation, Deployment, Agent Engineering, Workflow Automation
- **Signal:** Production maturity — does the candidate treat agents as systems to be measured and hardened, or as prompts to be re-tweaked?

#### Scoring rubric

| Signal | Score |
|---|---|
| "I'd improve the prompt until it works" — no measurement, no tracing | 1 |
| Adds logging and manual spot-checks; reactive only | 2 |
| Has tracing of agent runs (tool calls, inputs/outputs), builds an eval set from real failures, distinguishes flaky from systematic | 3 |
| Above + structured eval harness (deterministic + LLM-judge), regression gating in CI, retries/timeouts/loop-guards as engineering controls, and feeds production failures back into the eval set | 4 |
| Above + reasons about non-determinism (temperature, version drift), online vs. offline eval, statistical significance of a 15% rate, guardrails/fallback paths, and a closed loop: trace → triage → eval case → fix → regression test → monitor | 5 |

#### A strong answer

"Eighty-five percent isn't a prompt problem, it's a **missing eval-and-observability loop**. First, I need to *see* failures, so I'd have full tracing on every run — the whole trajectory: prompts, tool calls with args, tool results, model version, latency. Tools like LangSmith, Braintrust, or even structured logging give me this. Without trajectory visibility I'm guessing.

Then I triage the 15%: are they the *same* failure (systematic — fixable) or scattered (non-determinism)? Some is inherent: temperature, model version drift, ordering effects. I'd check whether dropping temperature or pinning the model version on critical paths tightens it.

For the systematic ones, the loop is: **every production failure becomes an eval case.** I build a regression dataset from real traces and run it through a harness with hybrid graders — deterministic checks for tool-selection and arguments (did it call the right tool with valid args?), LLM-judge for fuzzy quality. That suite gates deploys in CI, so a fix for one failure can't regress another — which is exactly how you avoid the whack-a-mole that prompt-tweaking causes.

Engineering controls, separate from prompting: **loop guards** (max iterations / budget so it can't spin forever), **timeouts and retries** on flaky tool calls, **argument validation** so a hallucinated arg gets rejected and retried rather than executed, and **fallback paths** (escalate to human or a safe default) when confidence is low. And I'd watch the 15% as a tracked metric over time with alerting — is it 15% steady or trending? Is the sample big enough to be real? The goal is a closed loop: trace → triage → eval case → fix → regression test → monitor."

#### A weak answer

"I'd look at the cases where it failed and tweak the system prompt to handle them — add instructions like 'always use the correct tool' and 'don't give up early.' I'd also add some examples of the right behavior to the prompt. If it's still flaky, maybe try a smarter model. I'd keep iterating on the prompt until the success rate goes up."

*Why it falls short:* Pure prompt-tweaking with no measurement — "until the success rate goes up" with no way to actually measure it, and no regression protection, so each fix risks breaking something else (classic whack-a-mole). No tracing, so they can't even see what failed. No engineering controls (loop guards, retries, arg validation, fallbacks) — instructing the model to "not give up" is not a reliability mechanism. No awareness of non-determinism or version drift. This is an L2 reaction to an L4 problem.

---

### Interviewer notes

- **Time discipline:** If Q1–Q3 run long, cut Q5 before Q4. The design question is the highest-signal portion of the loop.
- **Level calls:** Strong on Q1–Q3 but thin on Q4/Q5 eval rigor = solid **L3**, hire for an agent-developer seat. Strong Q4 *and* Q5 (eval harness, guardrails, rollout strategy unprompted) = **L4** signal. Spontaneous reasoning about agent organizations, cost-per-task economics, or fleets of agents = **L5** bonus.
- **Red flags to weight heavily:** letting the model make irreversible/money decisions without a deterministic gate (Q4), and "improve the prompt until it works" with no eval (Q5). Both indicate someone who builds demos, not systems.
- **Green flags:** reaches for evaluation unprompted, distinguishes workflows from agents by control flow, treats context as a managed resource, and names tools they've *operated* rather than read about.
