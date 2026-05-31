## Evaluation

Interview questions for engineers who build and ship LLM and agent systems — focused on measuring success, judging quality, catching regressions, and not fooling yourself with vanity metrics.

---

### Q: How do you measure an agent's success rate?

**Tests:** Evaluation, Agent Engineering

**What a strong answer covers:**
- Starts by refusing the question as stated: "success rate" is meaningless until you define a *task distribution* and a *success criterion per task*. A coding agent's "did the PR pass CI" is different from a support agent's "did the user's problem get resolved."
- Distinguishes **end-to-end task success** (binary: did the agent achieve the goal) from **step-level metrics** (tool-call accuracy, retrieval hit rate, plan validity). You need both — a high step accuracy with low task success means errors compound.
- Defines success with a *verifier*, not vibes. Best case is a programmatic check (tests pass, SQL returns correct rows, file diff matches). Where that's impossible, an LLM-as-judge with a rubric, calibrated against human labels.
- Reports success as a rate over a fixed, versioned eval set (e.g. SWE-bench Verified, or an internal set of 200 frozen tasks) with a confidence interval — N=20 tells you nothing. Mentions pass@k vs pass@1 and which one matters for the product (a coding agent users retry is pass@k; an autonomous overnight agent is pass@1).
- Accounts for **non-determinism**: run each task multiple times (e.g. 3–5 seeds), report mean and variance. A 70% that swings ±15% between runs is not shippable.
- Tracks cost and latency alongside success — a 2% accuracy gain that triples token spend is often a regression.
- Separates **trajectory** evaluation from **outcome** evaluation: an agent can get the right answer via a broken path that won't generalize.

**Red flags:**
- "We look at the logs and it seems to work well."
- Quotes a single accuracy number with no task set, no N, no variance.
- Conflates "the model returned something" with "the task succeeded."
- No verifier — relies entirely on eyeballing a few examples.

---

### Q: Walk me through building an LLM-as-judge. Where does it break, and how do you trust its scores?

**Tests:** Evaluation, Prompt Design

**What a strong answer covers:**
- The judge is itself a model that needs evaluation. You **calibrate it against human labels** on a held-out set and report agreement (Cohen's kappa, or % agreement) before trusting it. A judge with 60% human agreement is noise.
- Prefers **pairwise comparison** (A vs B, which is better) over absolute 1–10 scoring — models are far more reliable at relative judgments than at calibrated absolute scores.
- Uses a **concrete rubric** with explicit criteria and few-shot anchors, not "rate the quality." Forces the judge to output reasoning before the verdict, then parses the structured score.
- Names the known failure modes: **position bias** (favors first/second answer — mitigate by swapping order and averaging), **verbosity bias** (favors longer answers), **self-preference** (a model rates its own family higher — so don't judge GPT output with GPT alone), **sycophancy**, and sensitivity to formatting.
- Avoids using the **same model** as both generator and judge for high-stakes evals; uses a different/stronger model or an ensemble.
- Knows when *not* to use a judge: if you can write a deterministic check (exact match, schema validation, test execution), do that — it's cheaper, faster, and unbiased.
- Monitors judge drift when the underlying model version changes (Sonnet 4.5 → next version can shift scores) and re-pins/re-calibrates.

**Red flags:**
- "We ask GPT to rate it 1–10 and average." No calibration, no rubric, no bias awareness.
- Uses the model to judge its own output and reports it as ground truth.
- Treats judge scores as absolute truth rather than a proxy that itself needs validation.

---

### Q: Offline vs. online evaluation — when do you use each, and what does each one lie to you about?

**Tests:** Evaluation, Deployment

**What a strong answer covers:**
- **Offline eval**: fast, cheap, reproducible, runs in CI on a frozen dataset. Used as a regression gate before merge/deploy. Its lie: the dataset goes stale, never covers the live distribution, and you can overfit to it (you start optimizing the eval, not the product).
- **Online eval**: real traffic, real users, real distribution. A/B tests, shadow deployments, canary rollouts, and production observability (LangSmith, Langfuse, Braintrust, Arize). Captures things offline never will — but is slow, noisy, costs real user trust, and can't gate a PR.
- The correct posture is a **funnel**: offline regression suite gates merges → canary/shadow on a small % of production traffic → online A/B on a metric that matters → full rollout. Each stage catches a different class of failure.
- Online eval needs proxy/implicit signals when ground truth is delayed: thumbs up/down, user retries, conversation abandonment, "regenerate" clicks, downstream conversion. These are biased (only angry users click thumbs-down) but trend-useful.
- Mentions **feedback loops back into offline**: production failures get triaged and added as new test cases, so the offline set tracks reality.

**Red flags:**
- Thinks offline eval alone is sufficient to ship.
- No concept of canary/shadow — goes straight from CI green to 100% rollout.
- Doesn't realize an offline set rots and needs continuous refresh from production.

---

### Q: How do you build an eval dataset for an agent that didn't exist six months ago, with no benchmark to copy?

**Tests:** Evaluation, Context Engineering

**What a strong answer covers:**
- Starts from **real production traces and real user requests**, not synthetic-first. Mine logs, support tickets, and Slack threads for actual tasks; the distribution of real failures is the dataset.
- Bootstraps coverage with **synthetic generation** but treats it as supplementary — generate edge cases, adversarial inputs, and rare categories a model is likely to fail, then have humans review/label a subset.
- **Stratifies** the set: easy/medium/hard, by feature area, by failure mode. A dataset that's 90% easy happy-path will report 90% and hide every real problem.
- Every example needs a **ground-truth answer or a verifier**, plus metadata (category, difficulty, source) so you can slice results.
- **Freezes and versions** the set (it's an artifact in git/a registry). When you add cases, you bump the version so historical numbers stay comparable.
- Keeps a **held-out set** the team never inspects, to detect overfitting to the dev set.
- Sizes it deliberately: enough per stratum for statistical signal, not 10,000 near-duplicates. Quality and coverage over raw count.
- Continuously grows it: every production incident becomes a regression test (the "eval as a living asset" mindset).

**Red flags:**
- "We'll have an LLM generate 1,000 test cases" with no human review and no real-traffic grounding.
- One flat list of happy-path examples, no stratification, no metadata.
- Never updates the set after launch.

---

### Q: You ship a prompt/model change. How do you know it didn't regress anything — across thousands of behaviors?

**Tests:** Evaluation, Workflow Automation

**What a strong answer covers:**
- A **regression suite that runs in CI** on every change: a fixed set of cases with expected outcomes, with a pass threshold gating merge. Treats prompts/agents like code — no green eval, no merge.
- Reports **per-category deltas**, not just an aggregate. Overall might stay 82% while "refund handling" silently drops from 95% to 60%. Aggregate-only metrics hide regressions.
- Handles non-determinism: multiple seeds per case, flags cases that flip between runs separately from true regressions.
- Maintains a **golden set** of must-never-break cases (paying-customer flows, safety/policy cases) that block deploy on a single failure.
- Uses **diffing on traces**: which cases changed verdict between old and new, surfaced for human review, rather than only a scalar score.
- Knows the cost tradeoff — full suite is expensive, so runs a fast smoke subset on every commit and the full suite nightly / pre-release. Mentions caching and batch APIs to keep cost sane.
- For model-version migrations (e.g. provider deprecates a model), re-runs the full suite and re-calibrates any LLM-judges, since their behavior shifts too.

**Red flags:**
- "We test the change manually on a few prompts before shipping."
- Only looks at the aggregate score.
- No CI integration — evals are a thing someone runs occasionally by hand.

---

### Q: Eval gaming — your numbers go up but the product doesn't get better. How does that happen and how do you prevent it?

**Tests:** Evaluation, AI System Designer

**What a strong answer covers:**
- Goodhart's Law: once a metric is a target, it stops measuring what you care about. Teams unconsciously optimize the eval set, the judge's quirks, or the metric's blind spots.
- Concrete gaming modes: **benchmark contamination** (test data leaked into training/few-shot), overfitting to a static dev set, optimizing for a verbose-biased judge, "teaching to the test," and metrics that reward the wrong proxy (e.g. answer length, keyword presence).
- Defenses: a **held-out set the team never sees**, periodic **fresh** eval sets sampled from new production traffic, rotating cases, and decontamination checks against training data.
- **Triangulate metrics**: never one number. Pair automated success rate with human spot-checks, online behavioral signals, and cost — gaming usually improves one while quietly degrading another.
- Watches for **train/eval distribution drift** — a model can ace the eval and fail production because the eval no longer reflects real inputs.
- Cultural fix: evals are owned to *find problems*, not to produce a number that makes the team look good. The person optimizing the system shouldn't be the sole author of its eval.

**Red flags:**
- Doesn't recognize the problem — "if the metric is up, we're better."
- No held-out data; same set used to develop and to grade.
- Single headline metric drives all decisions.

---

### Q: How do you measure reliability — not average quality, but "can I trust this agent to run unattended"?

**Tests:** Evaluation, Agent Engineering

**What a strong answer covers:**
- Reliability is about the **tail and the variance**, not the mean. A 90%-average agent that catastrophically fails 1-in-10 in unpredictable ways is unshippable for autonomous use.
- Measures **consistency**: run the same task N times, look at the spread of outcomes. Report p50/p95/p99 of quality and latency, and the **catastrophic failure rate** (deleted data, sent wrong email, infinite loop, ran up cost).
- Distinguishes **recoverable vs. unrecoverable** failures and **silent vs. loud** failures. The dangerous one is a confident wrong answer with no error signal — measure how often the agent fails *without flagging it*.
- Tests **error handling and graceful degradation**: inject tool failures, malformed inputs, timeouts — does the agent retry sanely, escalate to a human, or hallucinate through it?
- Measures **knowing when to stop / ask** — calibration of confidence, willingness to say "I can't" instead of guessing. Over-confidence is a reliability bug.
- Sets a **human-handoff / approval boundary** for irreversible actions and measures how well the agent routes to it.
- For long-horizon agents, tracks **error compounding** across steps and **drift** over long context windows.

**Red flags:**
- Reports only average success, ignores variance and tail behavior.
- No distinction between a wrong answer and a wrong *irreversible action*.
- Assumes "it usually works" equals "safe to run unattended."

---

### Q: How do you make Claude Code understand a million-line repo — and how would you evaluate whether it actually does?

**Tests:** Evaluation, Context Engineering, AI Coding

**What a strong answer covers:**
- The system part: you don't stuff a million lines into context. You give Claude Code the means to *navigate* — a good `CLAUDE.md` (architecture map, conventions, where things live, build/test commands), agentic search (grep/glob/ripgrep over the tree), and `@`-references so it pulls only relevant files on demand. Sub-agents for scoped exploration; MCP servers for code intelligence / symbol indexing where useful. Slash commands for repeated workflows. Keep context lean — the goal is precise retrieval, not max stuffing.
- The eval part is the real point: "understands" is only meaningful as a **measured task success rate on repo-specific tasks**. Build an eval set of real tasks from your codebase — fix this bug, add this feature, explain this module, find where X is configured — each with a verifier (tests pass, correct file located, diff matches).
- Measures **retrieval/navigation quality** separately: did it open the right files before acting? Wrong files in context predict wrong answers.
- Tests on tasks that span **cross-module dependencies**, not just single-file edits — that's where million-line repos break naive context.
- Tracks **context efficiency** (tokens used per task) and whether it gets lost / re-reads the same files — a reliability and cost signal.
- Validates that `CLAUDE.md` and conventions are actually followed via lint/style checks on the output, and feeds failures back into improving the memory file.

**Red flags:**
- "Just increase the context window / paste the whole repo."
- Treats "understands the repo" as unmeasurable vibes, no task-based eval.
- Only evaluates trivial single-file tasks and generalizes to the whole repo.

---

### Q: How would you design agent memory, and how do you evaluate that the memory actually helps?

**Tests:** Evaluation, Agent Engineering, Context Engineering

**What a strong answer covers:**
- Design: distinguishes **short-term/working memory** (the conversation/scratchpad in context), **long-term memory** (facts, preferences, past outcomes persisted across sessions), and **episodic vs. semantic** memory. Different stores: vector DB for semantic retrieval, structured store for facts/preferences, summary/compaction for long sessions.
- Memory needs **write policy** (what's worth remembering — not everything), **retrieval policy** (fetch only relevant memories, ranked), and **forgetting/decay/conflict-resolution** (stale or contradicted facts must be updated or evicted, or the agent acts on outdated info).
- The hard, often-skipped part — **evaluating memory**:
  - **Recall**: in a later session, does the agent retrieve the relevant prior fact? Build multi-session eval scenarios where success *requires* remembering something from an earlier turn/session.
  - **Precision / no pollution**: does irrelevant or wrong memory get injected and degrade answers? Measure false-memory and contradiction rates.
  - **Staleness**: when a fact changes, does the agent update or keep using the old one?
  - **A/B**: same task suite with memory on vs. off — does success actually go up, or did you add latency and cost for nothing?
- Watches for **context bloat**: unbounded memory injection blows the window and *reduces* performance ("lost in the middle"). Measure cost/token impact.

**Red flags:**
- "We dump everything into a vector store and retrieve top-k" — no write policy, no forgetting, no conflict handling.
- No way to test that memory improves outcomes; assumes more memory is always better.
- Ignores stale/contradictory memory.

---

### Q: When is MCP the wrong choice for connecting an agent to a tool or data source — and how would that show up in your evals?

**Tests:** MCP, Evaluation, Agent Engineering

**What a strong answer covers:**
- MCP is right for **standardized, reusable, dynamically-discovered** tool/context integration across multiple clients (Claude Desktop, Cursor, your own agents). It shines when many agents/hosts share the same servers.
- It's the *wrong* choice when:
  - **A direct API/function call is simpler** — for a single hardcoded integration in one app, MCP's server/protocol overhead is pure cost. A plain function tool is better.
  - **Latency/throughput-critical** paths — the extra hop and protocol handshake add tail latency.
  - **You have a small, fixed tool set** — dynamic discovery buys you nothing; static tool definitions are cleaner and more testable.
  - **Tight security/permission control** is needed — exposing a broad MCP server can over-grant; sometimes a narrow purpose-built tool is safer and more auditable.
  - **Tool-overload**: piling many MCP servers into context bloats the tool list, raises selection errors, and burns tokens. Fewer, well-scoped tools usually beat a sprawling MCP surface.
- How it shows up in evals: **wrong-tool-selection rate** climbs as the tool surface grows; **latency p95** regresses with the protocol hop; **token cost** rises from large tool schemas in context; **task success** can drop because the model picks the wrong MCP tool. So you eval MCP by measuring tool-selection accuracy, latency, cost, and end-to-end success *with vs. without* it — not by assuming "MCP = more capable."

**Red flags:**
- "MCP is always better because it's the standard" — cargo-culting the protocol.
- Adds many MCP servers without measuring tool-selection accuracy or token cost.
- Can't name a case where a plain function call beats MCP.

---

### Q: Your agent is multi-step. The final answer is wrong — how do you find *which* step caused it?

**Tests:** Evaluation, Agent Engineering, Workflow Automation

**What a strong answer covers:**
- You need **full trace observability** — every LLM call, tool call, input, output, and intermediate state captured (LangSmith, Langfuse, Braintrust, OpenTelemetry-based tracing). You can't debug what you can't see.
- **Trajectory evaluation**: define expected intermediate checkpoints (correct plan, correct tool chosen, correct args, correct retrieval) and score each step, not just the final outcome. Find the **first** step that diverges from a correct trajectory — that's usually the root cause; everything after compounds it.
- Distinguishes **error classes**: planning error, wrong tool selection, bad tool arguments, tool returned garbage, retrieval miss, reasoning error on good data, context overflow/lost-in-middle.
- Uses **step-level metrics** aggregated across many runs to find *systematic* weak steps, not just one anecdote — "retrieval is the bottleneck in 40% of failures" is actionable.
- Can **replay** a trace deterministically (pinned inputs/seeds) and do ablations — swap one step's output for a known-good one and see if the failure disappears, isolating the culprit.
- Feeds confirmed failure traces back into the regression suite so that specific failure can't silently return.

**Red flags:**
- "We re-run it and read the final output again."
- No tracing infrastructure; debugging by adding print statements ad hoc.
- Only scores the final answer, so compounding step errors are invisible.

---

### Q: A stakeholder asks "is our RAG/agent accurate enough to launch?" How do you turn that into something measurable and defensible?

**Tests:** Evaluation, AI System Designer

**What a strong answer covers:**
- Pushes back to define **"accurate enough" against a concrete bar tied to the use case and the cost of being wrong** — a legal/medical assistant needs a far higher bar and a lower acceptable hallucination rate than a brainstorming tool.
- For RAG specifically, decomposes into **retrieval metrics** (recall@k, precision, did the right chunk get retrieved) and **generation metrics** (faithfulness/groundedness — is the answer supported by retrieved context, answer relevance, hallucination rate). A correct answer from wrong retrieval is luck; measure both. References RAGAS-style faithfulness + answer-relevance framing.
- Builds a **representative, stratified eval set** with ground truth, reports success **with confidence intervals**, and slices by query type so you can say "94% on FAQ, 61% on multi-hop — multi-hop isn't ready."
- Frames the launch decision as a **risk/coverage tradeoff**: ship with a confidence threshold and human fallback for low-confidence cases, measure the answerable-vs-deflected rate, and define a rollback trigger.
- Plans **online measurement post-launch** (canary, thumbs, escalation rate) because offline accuracy never fully predicts production, and commits to a feedback loop.
- Translates to business terms the stakeholder cares about: deflection rate, error cost, cost per query — not just an F1 score.

**Red flags:**
- Gives a single accuracy number with no CI, no slicing, no use-case-specific bar.
- For RAG, measures only the final answer and ignores whether retrieval was even correct.
- No notion of confidence thresholding, human fallback, or post-launch monitoring.
