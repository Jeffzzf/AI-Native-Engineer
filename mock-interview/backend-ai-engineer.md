## Backend AI Engineer — Mock Interview

### Role Summary

The **Backend AI Engineer** owns the server-side machinery behind LLM-powered products: model-serving backends, RAG and retrieval services, tool/function-calling APIs, evaluation pipelines, and the cost/latency engineering that keeps all of it viable at scale. This is not a "calls the OpenAI SDK in a Flask route" role. It is the person who decides how a 10,000-req/min agent backend stays under a p95 latency SLO and a per-request cost budget while remaining correct and observable.

**Target level: L3 Agent Developer, ramping into L4 AI System Designer.**

| L-Level | Expectation for this role |
|--------|---------------------------|
| L1 Programmer | **Required floor.** Git, Docker, REST/streaming APIs, async, testing, queues. |
| L2 AI-Assisted Developer | **Required.** Ships with Claude Code / Cursor / Codex; reviews and hardens generated code; writes good prompts as a system input, not a chat toy. |
| L3 Agent Developer | **Primary bar.** MCP servers/clients, tool calling, agent memory, orchestration (LangGraph), retries/idempotency, streaming. |
| L4 AI System Designer | **Stretch / senior signal.** Multi-agent decomposition, eval harnesses as CI gates, context/knowledge systems, cost-as-architecture. |
| L5 AI-Native Architect | Not expected; bonus if they think in agent-orgs. |

**Radar dimensions this interview probes:** Coding, Agent Engineering, Context Engineering, MCP, Evaluation, Deployment, Workflow Automation.

**Format:** 45 minutes, 5 questions, escalating. Q1 warm-up (5 min), Q2–Q3 core competence (10 min each), Q4 open design (15 min), Q5 cost/scale rapid-fire (5 min). Interviewer should push back at least once per question — the strongest signal is how the candidate handles "what breaks at 100x?"

---

### Q1 — Warm-up: RAG that's actually correct (5 min)

**Q:** You have a RAG endpoint that retrieves the top-k chunks by cosine similarity and stuffs them into the prompt. Users complain it "hallucinates" and "ignores the docs." Walk me through how you'd diagnose and fix it. Where is retrieval the problem versus generation?

**What we're testing:** L2–L3 · Context Engineering · Coding · Evaluation (diagnostic instinct, not vibes)

**Scoring rubric**

| Signal | Score |
|--------|-------|
| "Just raise k" / "use a bigger model" / blames the model | 1 |
| Mentions chunking and embeddings but no way to isolate retrieval vs. generation | 2 |
| Separates retrieval quality (recall@k, is the answer chunk even retrieved?) from generation faithfulness | 3 |
| Adds reranking, hybrid (BM25 + dense), chunk-size/overlap tuning, and citation-grounded prompting; logs the retrieved set per query | 4 |
| Proposes a labeled eval set, measures retrieval recall and answer faithfulness separately as numbers, and ties each fix to a metric movement | 5 |

**A strong answer:**
"First I split the failure into two independent questions: *did we retrieve the right chunk*, and *given the chunk, did the model use it*. I'd log the retrieved set for the complaining queries. Build a small gold set — query plus the chunk(s) that contain the answer — and measure **recall@k**. If recall is low, it's retrieval: I'd check chunking (semantic/heading-aware splitting instead of fixed 512 tokens, with overlap), add **hybrid search** (BM25 + dense, since cosine alone misses exact IDs, error codes, names), and add a **cross-encoder reranker** so I can retrieve k=50 and keep top 5. If recall is fine but answers are still wrong, it's generation: I tighten the prompt to require citations to chunk IDs, instruct 'if the answer isn't in the context, say you don't know,' and run a **faithfulness eval** (LLM-as-judge or NLI) on a sample. Hallucination is usually a retrieval miss wearing a generation costume."

**A weak answer:**
"I'd increase top-k to get more context, switch to a bigger embedding model, and maybe use GPT-4 / a bigger model since it hallucinates less." — Treats retrieval and generation as one undifferentiated knob, has no way to know whether the answer was even retrievable, and ignores that stuffing more chunks raises cost and latency and often *worsens* faithfulness via context dilution and lost-in-the-middle.

---

### Q2 — Core: Build an MCP tool server (10 min)

**Q:** We want internal agents (running in Claude Code and a LangGraph backend) to query our orders database and issue refunds. You're building this as an **MCP server**. Walk me through the tool surface, the schemas, and how you keep a refund tool safe for an autonomous agent to call. What does the tool *return*?

**What we're testing:** L3 · MCP · Agent Engineering · Coding (API/idempotency) · Deployment

**Scoring rubric**

| Signal | Score |
|--------|-------|
| Vague; treats MCP as "just an API," no schema or safety thought | 1 |
| Defines tools but mutating action has no guardrail; returns raw blobs | 2 |
| Clear tool schemas, separates read vs. write tools, basic auth | 3 |
| Adds idempotency keys, dry-run/confirmation for refunds, scoped permissions, structured + token-efficient returns | 4 |
| Treats the tool description/output as **context engineering** for the model: error messages the agent can recover from, pagination, resource vs. tool distinction, audit logging, per-caller authz | 5 |

**A strong answer:**
"I'd expose a few narrow tools rather than one god-tool. Reads: `get_order(order_id)`, `search_orders(customer_id, status, limit)` — paginated, capped limit, returns trimmed JSON not the full row (the model pays for every token). Writes: `issue_refund(order_id, amount_cents, reason, idempotency_key)`. The refund tool is the dangerous one, so: it requires an **idempotency_key** so a retried/hallucinated double-call is a no-op; amount is validated server-side against the order total; it's a **two-step flow** — `prepare_refund` returns a quote and a confirmation token, `issue_refund` consumes that token — so the agent can't fat-finger a refund in one shot. Authorization is per-caller via the MCP transport, not 'the agent is trusted.' Returns are **structured**: on success a refund ID and new status; on failure a machine-and-model-readable error like `{error: 'amount_exceeds_total', max_refundable_cents: 4200}` so the agent can self-correct instead of looping. Everything mutating is audit-logged with the calling agent's identity. I'd also expose order docs as MCP **resources** rather than tools, since they're read-only context."

**A weak answer:**
"I'd make one MCP tool `refund(order_id, amount)` that calls our refund service, and return the API response JSON. Auth via an API key in the server config." — One overpowered mutating tool with no idempotency (agents retry and double-refund), no server-side validation (trusts an LLM-supplied amount), dumps raw response payloads (token waste, leaks fields), and conflates "the server has a key" with "this caller is allowed to refund this order."

---

### Q3 — Core: Streaming, retries, and partial failure (10 min)

**Q:** Your tool-calling agent backend streams tokens to the client. Mid-response, the model emits a tool call, the tool times out, and meanwhile the user's HTTP connection drops. What does your backend do? Now the same request gets retried by an upstream load balancer — what guarantees do you need so we don't double-charge a customer or duplicate work?

**What we're testing:** L1–L3 · Coding (distributed systems) · Agent Engineering · Deployment

**Scoring rubric**

| Signal | Score |
|--------|-------|
| "The framework handles it" / no notion of partial failure | 1 |
| Handles tool timeout but ignores connection drop and retry duplication | 2 |
| Timeout → retry/fallback for the tool; cancels work on disconnect | 3 |
| Idempotency keys on the request, separates read-retry from write-side-effects, checkpoints agent state | 4 |
| Full picture: request-level idempotency, durable run state, exactly-once *effects* (not exactly-once delivery), backpressure/cancellation, observability per step | 5 |

**A strong answer:**
"Three independent failure modes. **Tool timeout:** the tool call has its own timeout and bounded retries with backoff; if it's a non-idempotent tool I don't blind-retry, I check status first. I feed the timeout back to the model as a tool error so it can choose to retry, fall back, or report — the agent loop should be resilient to tool failure by design. **Connection drop:** streaming to a dead socket should trigger cancellation so I stop burning model tokens; but if the run has side effects in flight I let those reach a consistent checkpoint rather than killing mid-write. I persist agent run state (a durable run record / checkpointer like LangGraph's) so a reconnect can resume or fetch the result instead of restarting the LLM calls. **Upstream retry:** the request carries an **idempotency key**; the backend dedupes on it. Crucially I want exactly-once *effects*, not exactly-once delivery — the charge/refund goes through an idempotent downstream call keyed on that ID, so a duplicated HTTP retry is a no-op. LLM steps are expensive and non-deterministic, so I checkpoint after each tool result; resuming replays from the last checkpoint, not from token zero."

**A weak answer:**
"I'd wrap the tool call in a try/except with a retry, and set a timeout on the request. If the connection drops the request just fails and the user can try again." — No idempotency, so the user 'trying again' (or the LB retrying) double-charges. Restarts the whole expensive LLM run on resume. No durable state, no distinction between retrying a read and re-executing a side effect. This is the answer that causes the production incident.

---

### Q4 — Open design: Insurance claims agent (15 min)

**Q:** Design the backend for an **insurance claims-processing agent**. A customer submits a claim (photos, description, policy number); the agent should validate the claim against the policy, request missing info, estimate payout, and either auto-approve small claims or route larger/suspicious ones to a human adjuster. Design the system: orchestration, memory, tools, and — most importantly — how you'd **evaluate** that it's safe to ship and to keep running. Assume real money and real regulators.

**What we're testing:** L4 · Agent Engineering · Workflow Automation · Context Engineering (memory) · Evaluation · Deployment

**Scoring rubric**

| Signal | Score |
|--------|-------|
| One big prompt "do the whole claim"; no eval beyond "we'll test it" | 1 |
| Names some tools and a happy path; memory = "store the conversation"; eval = manual spot-check | 2 |
| Decomposes into steps/nodes, has explicit human-in-the-loop routing, basic eval set | 3 |
| Stateful orchestration with checkpoints, typed memory (case state vs. policy knowledge), tool guardrails, an offline eval harness with labeled cases + online metrics | 4 |
| All of the above **plus** treats eval as the product: regression suite in CI, LLM-as-judge calibrated against human labels, fraud/false-approval cost-weighting, confidence-gated autonomy, full audit trail for regulators, drift monitoring | 5 |

**A strong answer (abridged):**

*Orchestration.* "I model this as a **stateful graph** (LangGraph or equivalent), not one mega-prompt, because the steps have different reliability and audit requirements: `intake → validate_policy → check_completeness → estimate_payout → risk_score → decision_router`. Each node is a bounded LLM call or deterministic function. The router is the autonomy gate: low payout + high confidence + low fraud score → auto-approve; otherwise → human adjuster queue with the agent's reasoning attached. Deterministic business rules (coverage limits, deductibles) live in code, not in the prompt — the LLM extracts and reasons, code enforces the math and the law."

*Memory / context.* "Two distinct stores. **Case state** (structured: claim fields, missing-info checklist, decisions, timestamps) — durable and the source of truth; the conversation is derived from it, not the other way around. **Knowledge**: the policy document and rules retrieved per-case (RAG over the customer's actual policy, not a generic one). I keep the prompt context tight — the relevant policy clauses plus current case state — rather than dumping full history, both for cost and for faithfulness."

*Tools.* "`get_policy`, `extract_claim_fields(photos, text)` (vision), `estimate_damage`, `fraud_signals`, `request_more_info` (sends a templated message), `create_payout` (idempotent, two-step confirm, capped, human-approved above a threshold). Money tools are never single-shot autonomous."

*Evaluation — the part that decides if we ship:*
- **Offline harness:** a labeled dataset of historical claims with ground-truth outcomes. Measure decision accuracy, but **cost-weighted** — a false auto-approval (paying a fraudulent/invalid claim) is far more expensive than a false escalation. I'd report a confusion matrix and tune the autonomy threshold against the business cost of each error type, not raw accuracy.
- **Component evals:** field-extraction accuracy, retrieval recall on policy clauses, payout-estimate error vs. adjuster ground truth — evaluated separately so I know *which* stage regresses.
- **LLM-as-judge** for the agent's written rationale, **calibrated** against human adjuster labels on a sample so I trust the judge.
- **CI gate:** the eval suite runs on every prompt/model/code change; a regression in false-approval rate blocks deploy. Prompt and model versions are pinned and tracked.
- **Online:** shadow-mode first (agent decides, human still decides, compare); then auto-approve only the safest band; monitor approval rate, escalation rate, downstream reversal rate, and **drift**. Full per-claim audit trail (inputs, retrieved clauses, tool calls, decision, model version) for regulators.

"The principle: autonomy is **earned per confidence band and proven by eval**, not granted to the whole pipeline at once."

**A weak answer:**
"I'd use an LLM agent with a big system prompt describing the claims process and give it tools for the policy DB and payouts. It keeps the conversation in memory so it remembers the claim. For evaluation we'd test it on some example claims and have QA review the outputs before launch, then monitor for complaints." — Why it falls short: one undifferentiated prompt doing legally-consequential math the model will get wrong; no human-in-the-loop gating tied to risk; 'conversation as memory' instead of durable structured case state; no cost-weighting of error types (treats a fraudulent payout like a typo); eval is manual spot-checking with no labeled set, no CI regression gate, no per-component metrics, no audit trail, and no drift monitoring. It cannot answer "is it safe to ship?" with a number, and it will silently degrade after launch.

---

### Q5 — Rapid-fire: Cost and latency at scale (5 min)

**Q:** Your agent backend works but costs $40k/month and p95 latency is 11 seconds. Leadership wants both cut in half without quality dropping. Give me your top levers, ordered by impact-to-effort.

**What we're testing:** L3–L4 · Deployment · Coding · Context Engineering (cost as architecture)

**Scoring rubric**

| Signal | Score |
|--------|-------|
| "Use a cheaper model" and nothing else | 1 |
| One or two real levers, no measurement plan | 2 |
| Several concrete levers (caching, model routing, prompt trimming) | 3 |
| Levers tied to where the money/latency actually goes; quality guarded by eval | 4 |
| Profiles first, attacks the dominant cost, uses caching/routing/parallelism/context-trimming, and gates every change on the eval suite so quality is provably held | 5 |

**A strong answer:**
"Measure first — break cost and latency down by step. Usually it's a few fat input prompts and serial tool calls. Levers, ordered:
1. **Prompt caching** (Anthropic/OpenAI prompt caching) for the stable system prompt + tool schemas + retrieved policy — biggest, near-free win on both cost and latency for repeated prefixes.
2. **Model routing / cascade** — cheap fast model (Haiku/mini) for extraction, classification, and easy cases; escalate to the frontier model only when confidence or complexity warrants. Often half the traffic never needs the expensive model.
3. **Context trimming** — stop stuffing full history and oversized RAG; tighter retrieval and a reranker means fewer input tokens, which is where the bill lives.
4. **Parallelize independent tool calls** instead of serial — direct latency cut.
5. **Cap max output tokens and reasoning** where it doesn't help; stream so perceived latency drops even when wall-clock doesn't.
6. **Semantic/result caching** for repeated retrievals and idempotent reads.

And the rule: every one of these runs against the eval suite before it ships, so 'don't drop quality' is enforced, not hoped."

**A weak answer:**
"Switch to a cheaper or open-source model and add a cache." — No profiling, so it's guessing at the dominant cost; a blanket model downgrade trades quality for cost with no eval to prove the trade is acceptable; 'a cache' with no notion of *what* is cacheable (stable prefix vs. volatile per-user context) leaves the biggest lever — prompt caching of the shared prefix — on the table.

---

### Interviewer notes

- **Green flags:** separates retrieval from generation; says "idempotency" unprompted; treats eval as a CI gate with numbers, not vibes; uses tool descriptions and return shapes as context engineering; gates autonomy by confidence band; profiles before optimizing.
- **Red flags:** "the framework handles it"; one god-prompt for consequential logic; "use a bigger model" as the answer to every quality problem; conversation-as-memory; manual QA as the entire eval strategy; trusts LLM-supplied amounts/IDs without server-side validation.
- **Leveling call:** Q1–Q3 solid = **L3**, hire as Agent Developer. Q4 with a real eval-and-autonomy story + Q5 with profiling discipline = **L4** signal, senior. Stumbles on idempotency/partial failure in Q3 but strong elsewhere = strong L2 still ramping the distributed-systems side; coachable.
