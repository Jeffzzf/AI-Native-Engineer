## AI Product Engineer — Mock Interview

> **Role scope.** You ship AI products end to end: turning fuzzy product bets into working features, iterating with evals instead of vibes, building guardrails so the thing is safe to put in front of real users, designing the UX of non-determinism, and proving the feature actually moved a number that matters. You are not a researcher and not a pure backend engineer — you are the person who owns the loop from "users have a problem" to "shipped, measured, improving."

> **Leveling target.** This interview targets **L4 — AI System Designer**, with a hard floor at strong **L3**. We expect fluency in **AI Coding** and **Agent Engineering** (L2–L3) as table stakes, and we're probing for **Evaluation**, **Context Engineering**, and **product judgment** at L4. A candidate who can only describe prompt-and-pray feature work caps at L2 and is a no-hire for this role. A candidate who designs eval-gated rollouts, reasons about cost/latency/quality tradeoffs, and ties everything to user impact is L4 and a hire.

> **Format.** 45 minutes, 5 questions, escalating. Roughly: 5 min intro, 8 min each on Q1–Q4, 12 min on the Q5 design question, buffer for follow-ups. Interviewer should push on every "it depends" until the candidate commits to a concrete decision.

---

## Q1 — Warm-up: What does "done" mean for an AI feature?

**Q.** You've built a "summarize this support thread" button into a SaaS app using Claude Sonnet. A PM says "looks great, ship it." Before you ship, what's on your checklist? Walk me through what separates "the demo works" from "this is production-ready."

**What we're testing**
- Capability: **L2 → L3** (AI-Assisted Developer crossing into product ownership)
- Dimensions: **Evaluation**, **Deployment**, **Prompt Design**, **UX of AI**

**Scoring rubric**

| Score | Signal |
|---|---|
| 1 | "Make sure the prompt works and ship it." No notion of failure modes, eval, or monitoring. |
| 2 | Mentions trying a few examples manually. Knows hallucination is bad but no plan to detect it. |
| 3 | Has an eval set of real threads, checks latency/cost, adds a fallback for API errors, logs outputs. |
| 4 | Above + defines what "wrong" means for a summary (omission, fabrication, leaking PII), sets a quality bar with graded examples, plans a kill switch and a way to collect user feedback (thumbs). |
| 5 | Above + frames it as a measurable loop: offline eval gate before ship, online metrics (edit rate, thumbs, deflection) after, cost/latency budgets, regression guard so a prompt or model change can't silently degrade. Treats the model version as a dependency that will change under them. |

**A strong answer.**
"A demo proves it *can* work once; production needs it to work on the long tail. First I build an eval set — 50–100 real support threads spanning short/long, multilingual, angry customers, threads with PII. I define failure explicitly: fabricating a fact not in the thread, omitting the resolution, leaking a customer's email into the summary. I grade outputs (LLM-as-judge with a rubric, spot-checked by hand) and set a bar, say >90% acceptable, before anything ships. Operationally: a cost-per-summary and p95 latency budget, a timeout + graceful fallback ('summary unavailable') so a model outage doesn't break the page, structured logging of input/output/model-version, and a thumbs up/down plus an 'edit summary' affordance — edit rate is my best online quality signal. I'd ship behind a flag to 5% first. And I treat `claude-sonnet` as a moving dependency: when the model version changes I re-run the eval gate, because a silent quality regression is the failure that burns user trust fastest."

**A weak answer.**
"I'd test it on a few support tickets, make sure the summaries read well, maybe tweak the prompt to be more concise, and then ship it behind a feature flag so we can roll back." *Why it falls short:* "reads well" is a vibe, not a measurement. No definition of failure (hallucination, omission, PII), no eval set, no online signal to know if it's working after launch, no awareness that the model can drift. This is L2 thinking — it'll demo fine and quietly produce garbage on the 12% of threads the candidate never looked at.

---

## Q2 — Eval-driven iteration

**Q.** Your summary feature is live. Users complain it "sometimes makes things up." You have 50k summaries logged. How do you turn that vague complaint into a fix you can prove worked? Be specific about the eval mechanics.

**What we're testing**
- Capability: **L3 → L4**
- Dimensions: **Evaluation**, **Research**, **Prompt Design**, **Deployment**

**Scoring rubric**

| Score | Signal |
|---|---|
| 1 | "Add 'don't make things up' to the prompt and hope." No measurement. |
| 2 | Reads some logs manually, tweaks the prompt, eyeballs whether it's better. |
| 3 | Builds a labeled set of hallucination cases, writes a judge to detect faithfulness, measures a rate, iterates against it. |
| 4 | Above + distinguishes hallucination *types* (fabricated facts vs. unsupported inference vs. wrong attribution), validates the judge against human labels, uses a held-out set so they don't overfit the prompt to the eval. |
| 5 | Above + reasons about the cost of the judge, sets up regression CI on every prompt/model change, considers structural fixes beyond prompting (grounding/citation-to-source, constrained extraction, smaller verified claims), and quantifies the tradeoff (faithfulness up, but did summaries get less useful?). |

**A strong answer.**
"'Makes things up' is unmeasurable, so step one is operationalize it: faithfulness = every claim in the summary is supported by the source thread. I sample logged summaries — stratified, not random, oversampling long threads where hallucination concentrates — and hand-label maybe 200 as faithful/unfaithful, tagging the *type*: fabricated fact, unsupported inference, wrong speaker attribution. That hand-labeled set does double duty: it's my eval *and* the ground truth I validate my LLM-judge against. I won't trust a judge I haven't checked agreement on — if the judge disagrees with humans 30% of the time, my numbers are noise. Once I have a trustworthy faithfulness score on a *held-out* set, I iterate: try prompt changes, but I expect the real fix to be structural — ask the model to cite the message ID each claim comes from, then programmatically verify those claims trace to real messages. I measure faithfulness before/after on held-out data, and I also watch a usefulness metric, because the lazy fix (super short, vague summaries) trivially raises faithfulness while making the feature worthless. Finally I wire the eval into CI so the next prompt tweak or model bump can't regress it silently."

**A weak answer.**
"I'd look through the logs to find examples where it hallucinated, then strengthen the prompt — add instructions like 'only use information present in the conversation, do not infer or invent details' — and check that those examples look better. Probably few-shot some good examples too." *Why it falls short:* no metric, no held-out set (so they'll overfit to the handful they looked at), no judge validation, and "those examples look better" can't tell you if the rate went from 8% to 3% or 8% to 7.5%. No awareness that prompting alone rarely kills hallucination and that grounding/citation is the structural lever. This is L2/L3 craft without the L4 measurement discipline.

---

## Q3 — Guardrails and the UX of non-determinism

**Q.** You're adding an agentic feature: the AI can take *actions* — issue a refund up to $200, escalate to a human, or close a ticket. It's wrong maybe 3% of the time. Two parts: (a) what guardrails do you put around the *actions*, and (b) how do you design the *UX* so a non-deterministic, occasionally-wrong agent still earns user trust?

**What we're testing**
- Capability: **L3 → L4**
- Dimensions: **Agent Engineering**, **UX of AI**, **Evaluation**, **Deployment**

**Scoring rubric**

| Score | Signal |
|---|---|
| 1 | "Make the model more accurate." Treats 3% as a prompt problem, no guardrails, no UX plan. |
| 2 | Adds a confirmation dialog. No tiering of risk, no audit, no reasoning about which errors are costly. |
| 3 | Tiers actions by blast radius (refund = needs guardrail, escalate = safe), hard caps in code not prompt, human-in-the-loop for high-risk, audit log. |
| 4 | Above + designs reversibility/undo, surfaces agent reasoning and confidence, makes the human-in-loop *fast* (not friction theater), distinguishes false-accept vs false-reject costs. |
| 5 | Above + thinks in terms of expected cost of errors (a wrong $200 refund vs. a wrong ticket-close differ by orders of magnitude), enforces limits *outside* the model (the $200 cap is a code constraint the LLM cannot override), builds for graceful degradation and graduated autonomy (start human-approves-all, earn autonomy as measured accuracy clears a bar per action type). |

**A strong answer.**
"(a) Guardrails: I never let the model be the safety boundary — the $200 cap, rate limits, and 'cannot refund the same ticket twice' live in deterministic code that wraps the tool, so even a jailbroken or confused model can't exceed them. I tier actions by blast radius and reversibility: 'escalate to human' is safe and reversible, let it run autonomously; 'close ticket' is low-cost and reversible (reopen), let it run with an undo; 'issue refund' moves money and is hard to claw back, so high-value refunds require human approval, low-value ones auto-execute but are fully logged and reversible for 24h. Every action writes an audit record: inputs, the agent's reasoning, the decision, who/what approved it.

(b) UX: trust comes from *legibility and recoverability*, not from pretending the agent is perfect. Show the agent's reasoning ('refunding $40 because customer was double-charged on order #123') so the human can sanity-check in two seconds, not re-investigate. Make approval one click, because friction theater just trains people to rubber-stamp. Everything reversible has a visible Undo. And I'd run graduated autonomy: launch with human-approves-everything, measure per-action accuracy, and only unlock autonomy for an action type once it clears a bar — refunds need a much higher bar than escalations because the cost of a mistake is asymmetric."

**A weak answer.**
"I'd add a confirmation step before any action so a human approves it, put the refund cap in the prompt so the model knows not to exceed $200, and keep improving the model to get the 3% down." *Why it falls short:* the cap in the prompt is the cardinal sin — prompts are not guardrails, a model that's wrong 3% of the time will eventually exceed a cap it was merely *told* about. One blanket confirmation step treats a safe escalation and a money-moving refund identically, which means either too much friction or too little safety. No reversibility, no audit, no asymmetric-cost reasoning, no graduated autonomy. This is someone who's used an agent framework but hasn't operated one in production.

---

## Q4 — Measuring real impact

**Q.** Six months in, leadership asks: "Is the AI summary feature actually worth the inference bill?" How do you answer that with evidence? What would convince you it should be *killed*?

**What we're testing**
- Capability: **L4**
- Dimensions: **Evaluation**, **Research**, **Deployment**, product/business sense
- Specifically probing: can they separate *engagement* from *impact*, and are they intellectually honest enough to recommend killing their own feature?

**Scoring rubric**

| Score | Signal |
|---|---|
| 1 | "Lots of people click it, so it's valuable." Vanity metric, no cost side, no counterfactual. |
| 2 | Cites usage + satisfaction. No causal claim, no path to kill. |
| 3 | Ties to a business outcome (handle time, deflection, retention), compares against inference cost, has a rough ROI. |
| 4 | Above + insists on a counterfactual (holdout/A-B, or at least cohort comparison), distinguishes correlation from causation, names the kill criteria up front. |
| 5 | Above + designs a clean experiment despite messy reality (novelty effects, selection bias from who opts in), quantifies both sides in the same unit (dollars), and pre-commits to a decision rule — willing to kill it if the lift doesn't clear the cost, and says so plainly. |

**A strong answer.**
"Usage is a vanity metric — people click things. The question is causal: does the summary make support *faster or better* in a way worth the inference spend? I'd run a holdout: a random slice of agents/sessions never get summaries, and I compare handle time, resolution rate, and CSAT against the treated group. If we can't randomize, I use a difference-in-differences cohort comparison and caveat it. I'd watch for novelty effects (measure at week 1 vs. week 8) and selection bias (if only power users turn it on, their numbers aren't the feature's effect). Then I put both sides in dollars: if it shaves 40 seconds off average handle time across N tickets, that's X dollars of agent time saved per month; inference + maintenance costs Y. The feature lives if X comfortably exceeds Y with a causal story behind X.

What kills it: I pre-commit to a rule. If the holdout shows no significant lift in handle time or resolution — i.e. agents are just as fast without it — then it's a cost center dressed as a feature, and I'd recommend killing or radically cheapening it (smaller model, cache common threads). I'd rather kill my own feature on evidence than defend it on clicks."

**A weak answer.**
"Adoption is high — most agents use the summary on long tickets — and survey feedback is positive, so it's clearly providing value. I'd show usage growth and the satisfaction scores, and compare our average handle time now versus before launch, which has come down." *Why it falls short:* "handle time came down vs. before launch" is the classic correlation trap — a hundred other things changed in six months. No counterfactual/holdout, so no causal claim. No cost side of the ledger. And no kill criteria — the candidate is defending the feature, not testing it. L4 demands intellectual honesty and experimental rigor; this is advocacy.

---

## Q5 — Open design: an AI onboarding agent

**Q.** Design an **AI onboarding agent** for a B2B fintech SaaS. New customers connect their bank/accounting data and the agent walks them through setup: it can read their connected data, answer questions, take setup actions (create categories, set up rules, invite teammates), and knows when to hand off to a human. It needs to remember context within and across sessions. Take 10 minutes — walk me through the architecture, then I'll push on the hard parts. Cover: workflow/orchestration, memory, tools, evaluation, guardrails, and how you'd ship and measure it.

**What we're testing**
- Capability: **L4** (the level-defining question)
- Dimensions: **Agent Engineering**, **Context Engineering**, **MCP**, **Workflow Automation**, **Evaluation**, **Memory**, **Deployment**, **UX of AI**
- This is the question that separates a hire from a no-hire. We want a system designer, not a prompt author.

**Scoring rubric**

| Score | Signal |
|---|---|
| 1 | "One big prompt with the user's data and tools, let the LLM figure it out." No memory model, no eval, no guardrails. |
| 2 | Names tool calling and some prompting. Memory = "stuff history in the context window." Eval is an afterthought. |
| 3 | Sensible decomposition: an orchestration layer, tools behind an interface, a real memory split (short-term thread vs. long-term profile), basic guardrails on actions, mentions evals. |
| 4 | Above + deliberate context engineering (what goes in the window and why, retrieval over the customer's data, summarization to manage token budget), distinguishes deterministic workflow steps from agentic steps, an eval harness for multi-turn trajectories, guardrails enforced in code, human handoff criteria. |
| 5 | Above + names tradeoffs explicitly: when to use a state-machine/graph (LangGraph) vs. a free-roaming agent and *why*; memory tiers with eviction/summarization policy and cross-session persistence (store, not just context stuffing); tools as MCP servers for reuse/isolation; trajectory-level evals (did it reach a correctly-configured account, not just say nice things) plus per-step assertions; cost/latency budget; graduated autonomy on actions; and a measurable north star (time-to-activation, % self-served onboardings). Reasons about failure and recovery, not just the happy path. |

**A strong answer (sketch — interviewer should drill into each).**

*Orchestration.* "I would not hand one mega-agent a pile of tools and pray. Onboarding has a known shape — connect data → verify → configure categories → set rules → invite team → handoff — so I model it as a graph (LangGraph or equivalent) where the *backbone is deterministic state* and individual nodes are agentic. The agent has latitude *within* a step (answer questions, decide which categories fit this business) but the workflow controls *progression between* steps. This makes it debuggable, resumable, and evaluable per stage, instead of a black box that wanders."

```
[connect] -> [verify data] -> [configure categories] -> [set rules]
                                     |                       |
                                 (Q&A agent loop, can read connected data)
                                     |                       |
                                     +------> [invite team] -> [handoff check] -> done
```

*Memory.* "Three tiers. (1) Working memory: the current thread, kept under a token budget by summarizing older turns. (2) Session/profile memory: a structured store — customer's industry, connected accounts, what's been configured, open questions — persisted in a DB, not the context window, and selectively *retrieved* into context per step. This is what makes session 2 not start from zero. (3) Long-term/semantic: embeddings over the customer's own data and over our help docs for grounded answers. The key discipline is context engineering — I decide what enters the window each turn (current step instructions + relevant profile facts + retrieved snippets), not 'dump everything.' Stuffing the whole history is how you get cost blowups and lost-in-the-middle degradation."

*Tools.* "Each capability is a tool behind a typed interface — `read_transactions`, `create_category`, `create_rule`, `invite_user`, `escalate_to_human`. I'd expose the data-access and SaaS-action tools as MCP servers so they're reusable across our other agents and isolated/permissioned independently. Write actions are wrapped in deterministic validation (a rule the agent proposes must pass schema + sanity checks before it's applied)."

*Guardrails & handoff.* "Read is liberal; write is gated. Money-touching or irreversible config requires user confirmation with a plain-English preview ('I'll auto-categorize Stripe payouts as Revenue — apply?'). Hard limits live in code. Handoff triggers are explicit: low confidence, repeated failure on a step, anything touching compliance/tax, or explicit user request — and handoff carries the full context summary so the human doesn't restart."

*Evaluation.* "Two layers. Per-step assertions: given a fixed customer fixture, did `configure categories` produce a valid, complete category set? Trajectory evals: simulate whole onboardings across personas (sole proprietor, 50-person firm, messy data, non-English) and grade the *end state* — is the account actually correctly configured? — plus did it hand off when it should, and stay on budget. I'd build a set of synthetic-but-realistic customer fixtures and run the harness in CI so a prompt or model change can't regress onboarding quality. LLM-judge for the conversational quality, hard checks for the configuration correctness."

*Ship & measure.* "Behind a flag, internal/design-partner customers first. North star: **time-to-activation** and **% of onboardings completed self-serve without human handoff**, against a holdout that gets the old manual flow. Watch cost-per-onboarding and handoff rate. Graduated autonomy: start with the agent *proposing* every write and a human approving; unlock auto-apply per action type as measured accuracy clears a bar. Kill/scale decision is evidence-based — does it actually shorten activation versus the holdout, at a cost that pencils out."

*Failure handling (interviewer should ask for this if not volunteered).* "Idempotent actions so a retry doesn't double-invite or double-create. Resumable state so a dropped session continues where it left off. And a clear 'I'm stuck, here's a human' exit rather than a confidently-wrong loop."

**A weak answer.**
"I'd use a framework like LangChain with an agent that has tools for reading the data and doing the setup actions. I'd give it a good system prompt describing the onboarding steps and the company tone, pass the conversation history so it remembers context, and add retrieval over our docs so it can answer questions. For actions I'd have it confirm with the user before doing anything. I'd test it by trying a bunch of conversations and refining the prompt until it behaves well." *Why it falls short:* it's a single free-roaming agent with no workflow structure, so it'll wander, skip steps, and be undebuggable. "Pass the conversation history" is not a memory architecture — no tier split, no cross-session persistence, no token-budget/retrieval discipline (this is L2 context handling). Guardrails are one blanket confirmation, not risk-tiered or code-enforced. The eval plan is "try conversations and refine the prompt" — no fixtures, no trajectory evals, no end-state correctness check, no CI regression gate, no holdout, no impact metric. Every piece exists as a noun but none as an engineered system. This is a competent L2/L3 builder who has not operated an AI system at L4. No-hire for this role.

---

## Interviewer notes

- **The tell for L4 vs. L3** is Q2, Q4, and Q5's eval section. L3 candidates *build* agents; L4 candidates *measure and gate* them. If a candidate is strong on architecture (Q5) but hand-waves evaluation and impact, they're a high L3 — great for building, not yet for owning a product surface.
- **Hard no-hire signals:** putting safety limits in the prompt (Q3), defending a feature on usage metrics without a counterfactual (Q4), and a single-mega-agent design with "history in the context window" as the memory plan (Q5).
- **Push for commitment.** When a candidate says "it depends," make them pick. "It depends — on what, and given a B2B fintech with money-moving actions, what do *you* choose?" The role requires decisions under ambiguity, not a menu of options.
- **Bonus signal:** unprompted mention of model-as-moving-dependency (re-running evals on model upgrades), cost/latency budgets as first-class constraints, and willingness to kill their own work on evidence. These are the marks of someone who has actually shipped and operated AI products, not just demoed them.
