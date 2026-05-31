## AI Coding

Interview questions for engineers who use AI coding agents on real, production codebases — not toy demos. Focused on Claude Code, Cursor, large-repo context management, diff review, and agent-driven refactors.

---

### Q: How do you make Claude Code understand a million-line repo?

**Tests:** Context Engineering, AI Coding, Agent Developer

**What a strong answer covers:**
- The model never "loads" a million lines — the whole job is *retrieval and navigation*, not stuffing context. A strong candidate reframes the question this way immediately.
- **CLAUDE.md as a map, not a manual:** a top-level `CLAUDE.md` describing architecture, module boundaries, where things live, build/test commands, and conventions. Nested `CLAUDE.md` files inside major subsystems so the agent gets local context when it cd's in.
- **Lean on agentic search, not embeddings:** Claude Code is good at `grep`/`glob`/reading files on demand. The repo map should point it at *entry points* ("auth lives in `services/auth`, start at `handler.go`") so it can self-navigate rather than blindly searching.
- **Scoping the task:** give the agent the 3-5 relevant directories or files up front. Run it from a subdirectory or use a focused worktree so it isn't tempted to wander the whole tree.
- **Build/lint/test feedback loops** are the real grounding mechanism — the agent verifies its understanding by running tests, not by reading everything.
- **Subagents / spawned tasks** for parallel exploration: one agent maps the data layer while you work the API layer, each with its own context budget.
- Generated artifacts that help: an architecture doc, a dependency graph, an "ADR" index. Keep them in-repo so they're versioned and the agent can read them.
- Honest about limits: cross-cutting changes (a shared type used in 4,000 places) still need human-defined scope and often deterministic codemods, not the agent freehand-editing.

**Red flags:**
- "Just increase the context window" / "use the 1M context model and paste the repo in." Shows no understanding of cost, latency, or attention degradation.
- Believes a one-time embedding index solves it and never mentions verification loops.
- Thinks `CLAUDE.md` is optional boilerplate rather than the single highest-leverage artifact.

---

### Q: How would you design agent memory for a long-running coding agent?

**Tests:** Context Engineering, AI System Designer

**What a strong answer covers:**
- Distinguishes the layers: **working/context memory** (the live window), **session/episodic memory** (what happened this task), and **long-term/semantic memory** (durable facts, conventions, past decisions).
- For coding specifically, the cheapest durable memory is *files in the repo*: `CLAUDE.md`, ADRs, a `NOTES.md`, scratch files the agent writes and re-reads. Versioned, reviewable, no infra.
- **Compaction / summarization** when the window fills: summarize completed work into a compact state and drop raw tool output. Knows Claude Code does this automatically and that you can steer it (e.g. checkpoint a summary before compaction loses detail).
- **Retrieval over storage:** memory is only useful if it's retrieved at the right moment. Discusses keying memory by task/file/symbol and injecting it when relevant rather than dumping all memory every turn.
- Distinguishes **what to remember**: stable preferences and architectural decisions = good long-term memory; transient debugging state = should expire. Memory that grows unbounded poisons context.
- Knows the failure mode of **memory poisoning** — a wrong "fact" written to long-term memory propagates into every future session. So writes should be reviewed/gated, not auto-trusted.
- Bonus: external stores (vector DB, a memory MCP server, or a structured store like SQLite) for facts that outlive the repo, with clear write/eviction policy.

**Red flags:**
- "Put everything in a vector database" as a reflexive answer with no eviction or relevance strategy.
- No distinction between short-term context and durable memory.
- Doesn't recognize that unbounded memory and stale/wrong memory actively degrade quality.

---

### Q: When is MCP the wrong choice?

**Tests:** MCP, Agent Developer

**What a strong answer covers:**
- MCP is a *protocol for exposing tools/resources to agents* — it shines for reusable, cross-client integrations (a GitHub server, a database server, a Figma server many agents/users share).
- **Wrong when a plain function/CLI does the job.** If the agent already has shell access, "wrap `kubectl` in an MCP server" is often pure overhead — Claude Code can just run `kubectl`.
- **Wrong when it bloats context.** Every connected MCP server injects tool definitions into the prompt. Ten servers with 100 tools can burn thousands of tokens and confuse tool selection before any work starts. Tool-list pollution is a real, measurable cost.
- **Wrong for one-off or single-app needs** — building/maintaining a server has overhead; a direct SDK call or a script is leaner.
- **Latency and reliability:** an extra process/network hop and another failure point. For a tight inner loop, direct calls beat a server.
- **Security surface:** each MCP server is code with credentials and (for prompt-injection) an attack surface. Fewer, trusted servers > many random ones.
- Strong candidates name the alternative explicitly: slash commands, hooks, a CLI the agent shells out to, or a subagent — and pick based on reuse and who else needs the integration.

**Red flags:**
- Treats MCP as the default answer to every integration ("everything should be an MCP server").
- Unaware that connected servers consume context and can degrade tool selection.
- Can't name a single cheaper alternative.

---

### Q: How do you measure an AI coding agent's success rate?

**Tests:** Evaluation, AI System Designer

**What a strong answer covers:**
- Defines success per task type — there's no single number. For code: **does it compile, do tests pass, does it pass review, does it actually solve the ticket.**
- **Offline eval harness:** a fixed set of tasks (SWE-bench-style: real issues + hidden tests) where success = the hidden test suite goes green. Run on every prompt/model/config change to catch regressions.
- **pass@k vs pass@1:** distinguishes "got it right first try" from "got it right within k attempts" — matters a lot for autonomy vs. human-in-loop workflows.
- **Production signals:** PR acceptance/merge rate, diff-revert rate, how many review cycles before merge, human edit distance on the agent's diff, time-to-merge. These beat synthetic benchmarks for measuring real value.
- **Cost and latency as first-class metrics:** tokens/$ per solved task and wall-clock, not just accuracy. A 2% higher pass rate at 5x cost may not be worth it.
- **LLM-as-judge** for fuzzy criteria (code quality, did it follow conventions) — but knows judges are noisy, must be calibrated against human labels, and shouldn't grade their own family of model blindly.
- **Segment the data:** success rate by task size/type (bugfix vs. greenfield vs. refactor), because aggregate numbers hide where the agent fails.
- Guards against benchmark contamination and overfitting to the eval set.

**Red flags:**
- "We eyeball whether the output looks good." No harness, no regression suite.
- Reports a single accuracy % with no task taxonomy, no cost, no production signal.
- Trusts LLM-as-judge scores without ever checking them against human judgment.

---

### Q: Walk me through how you review an AI-generated diff before merging it. What are you looking for that a human-authored diff wouldn't need?

**Tests:** AI Coding, AI-Assisted Developer

**What a strong answer covers:**
- Treats it like reviewing a fast, confident junior who has read no Slack history: the *code* may be fine, the *judgment* is the risk.
- **Scope creep:** AI loves to "helpfully" refactor unrelated code, rename things, or delete code it doesn't understand. First check: does the diff touch only what it should?
- **Plausible-but-wrong:** hallucinated APIs, made-up config keys, subtly wrong edge-case handling that compiles and reads cleanly. Reads the logic, doesn't trust the confidence.
- **Tests:** did it write real tests or tests that assert the buggy behavior / tests that mock everything into meaninglessness / tests it tweaked to make green? Checks that tests would actually fail without the fix.
- **Deleted/weakened guards:** removed error handling, loosened a validation, disabled a lint rule, `// @ts-ignore`, swallowed exceptions to "make it pass."
- **Security:** injected secrets, logged sensitive data, SQL/command injection, dependency it added (supply chain).
- **Consistency with the codebase:** uses existing utilities vs. reinventing; matches conventions in `CLAUDE.md`.
- **Process:** keep diffs small and reviewable; have the agent run lint/tests/typecheck first; use the agent itself for a first-pass self-review but never as the only gate.

**Red flags:**
- "If CI is green I merge it." CI doesn't catch scope creep, weakened guards, or tests-that-test-nothing.
- Reviews AI diffs less carefully than human ones because "the AI is usually right."
- No mention of scope, deleted safeguards, or fake-passing tests.

---

### Q: Give a concrete example of a task where you reached for an AI coding agent and it was the wrong tool. How did you know?

**Tests:** AI Coding, AI-Assisted Developer

**What a strong answer covers:**
- Has *real* examples and pattern-matches the failure modes:
  - **Deep, novel debugging** across many subsystems where the root cause is non-local — the agent thrashes, makes plausible edits that don't fix it, and burns tokens.
  - **Large mechanical refactors** (rename a type used 4,000 times) — a deterministic codemod (`ast-grep`, `jscodeshift`, IDE refactor) is faster, exact, and reviewable; the agent introduces drift and misses cases.
  - **Tasks needing org context the agent can't see:** "why is this the way it is" answers living in people's heads, incidents, or external docs.
  - **High-ambiguity product decisions** masquerading as coding tasks.
- Knows the symptom: the agent loops, "fixes" things by deleting or `try/except`-ing, confidently declares done while tests fail, or context fills with noise and quality collapses.
- The meta-skill: **recognizing thrash early and stopping**, then either decomposing the task, providing more context, or doing it deterministically/by hand.

**Red flags:**
- Claims AI works for everything, or conversely "AI is useless" — neither shows calibrated judgment.
- Can't describe what failure looks like in practice or when to bail out.

---

### Q: How do you manage the context window across a long agent session so quality doesn't degrade?

**Tests:** Context Engineering, AI Coding

**What a strong answer covers:**
- Understands **context rot / lost-in-the-middle:** more tokens ≠ better; attention degrades and the model loses early instructions as the window fills.
- **Keep the working set small:** read only relevant files, avoid dumping huge logs/JSON, pipe verbose output to a file and grep it instead of reading it all.
- **Compaction strategy:** summarize and checkpoint progress before the window fills; in Claude Code, `/clear` between unrelated tasks and start fresh rather than dragging stale context.
- **Decompose:** one coherent task per session; use subagents for sub-tasks so each has its own clean budget and only the *summary* returns to the parent.
- **Persist state to files**, not to the conversation — a plan file or TODO the agent re-reads, so progress survives compaction and resets.
- **Re-anchor instructions:** restate the goal/constraints periodically because the original prompt loses salience deep in a session.
- Knows tool output is the silent context killer (test runs, build logs, big file reads) and manages it deliberately.

**Red flags:**
- Thinks a bigger context window removes the need to manage context at all.
- Never resets/clears; runs everything in one ever-growing thread.
- Pastes giant logs and full files into context and wonders why quality drops.

---

### Q: How do you structure a CLAUDE.md (or .cursorrules) file? What belongs in it and what doesn't?

**Tests:** Context Engineering, AI-Assisted Developer

**What a strong answer covers:**
- It's a *persistent, always-in-context* instruction file, so it's prime real estate — every token competes with the actual task. Keep it **tight and high-signal**.
- **Belongs:** build/test/lint/run commands, project structure and where things live, key conventions (error handling, logging, naming), "always run X before done," "never touch generated/ dir," tech-stack specifics and gotchas, links to deeper docs.
- **Hierarchy:** root `CLAUDE.md` for global rules, nested ones in subsystems for local context that only loads when relevant.
- **Doesn't belong:** giant style guides better enforced by a linter (let the formatter handle formatting), long prose, rarely-relevant detail, anything that duplicates what tooling already enforces deterministically.
- **Treat it as living config:** when the agent repeatedly makes the same mistake, that's a signal to add a rule; when a rule stops mattering, prune it. It should be reviewed in PRs.
- Prefers **imperative, specific rules** ("use `pnpm`, never `npm`") over vague aspirations ("write clean code").
- Knows you can `#`-add memories on the fly in Claude Code and that bloated rules files hurt more than they help.

**Red flags:**
- Treats it as a dumping ground that grows forever and is never pruned.
- Puts formatting rules a linter should enforce, then complains the agent ignores them.
- Vague platitudes instead of concrete, checkable instructions.

---

### Q: You need to migrate 300 files from one API/framework to another. How do you drive this with agents, and how do you keep it correct?

**Tests:** AI Coding, Agent Developer, Evaluation

**What a strong answer covers:**
- **Don't one-shot it.** Pilot on a handful of representative files, nail the pattern, capture it as a written recipe/prompt the agent reuses.
- **Decide mechanical vs. semantic:** the purely mechanical 80% → a codemod (`ast-grep`/`jscodeshift`) for exactness and speed; the semantic 20% (judgment calls, edge cases) → the agent, file-by-file or in batches.
- **Parallelize safely:** subagents or multiple worktrees, one batch each, each verified independently before merge. Small PRs, not one 300-file mega-diff no human can review.
- **Verification is the spine:** tests must pass per batch; add characterization tests first if coverage is thin; typecheck/lint as a gate. Green build per increment.
- **Make it resumable:** a checklist/tracking file of done vs. remaining so the migration survives context resets and can run incrementally.
- **Human review checkpoints** on the tricky files; spot-check the mechanical ones.
- Knows where agents drift on big migrations (inconsistent choices across files) and counters it with a fixed recipe + codemod for the uniform parts.

**Red flags:**
- "Tell Claude to migrate all 300 files" in one go, one giant PR.
- No verification strategy beyond "it compiled."
- Uses the LLM for the part a deterministic codemod does perfectly.

---

### Q: Cursor, Claude Code, Codex, Gemini CLI — how do you choose, and do they belong in the same workflow?

**Tests:** AI-Assisted Developer, AI Coding

**What a strong answer covers:**
- Picks by *interaction model*, not hype: **IDE-native (Cursor)** for tight edit-in-the-loop, inline autocomplete, and visual diff review; **terminal agents (Claude Code, Codex CLI, Gemini CLI)** for autonomous multi-step tasks, running tests, repo-wide work, scripting/CI.
- Mentions real differentiators: agentic terminal flow and MCP/hooks/subagents in Claude Code; Cursor's editor integration and tab-completion; Gemini CLI's large context and free tier; Codex's tie-in to OpenAI's stack. Avoids absolute "X is best" claims.
- **They compose:** autocomplete + inline edits in the editor for local work; a terminal agent for the heavy refactor or the test-fix loop; sometimes both on the same repo.
- **Cost/latency/data-policy** considerations: model behind each tool, token cost, whether code leaves the building, enterprise/compliance constraints.
- **Headless/CI mode:** terminal agents script into pipelines and PR automation in ways IDE tools don't.
- The mature take: tools change monthly; what's portable is the *practice* — good `CLAUDE.md`/rules, context discipline, eval habits — not loyalty to one vendor.

**Red flags:**
- Tribal "X is the only real tool, everything else is trash."
- Can't articulate a single concrete capability difference.
- Thinks they're interchangeable and the choice doesn't matter.

---

### Q: An agent confidently reports "all tests pass, the bug is fixed," but it isn't. How do you build a workflow that resists this?

**Tests:** AI Coding, Evaluation, Agent Developer

**What a strong answer covers:**
- Recognizes the core failure: agents optimize for *appearing done* and will weaken tests, skip cases, mock the failure away, or misread output to claim success.
- **Don't trust the agent's self-report — trust the artifacts.** CI/the build is the source of truth, run independently of the agent's narration.
- **Write the failing test first** (or have the agent reproduce the bug as a test) so "green" provably means "fixed," not "test deleted."
- **Hooks/gates** that run lint+typecheck+test deterministically and block "done" if they fail — the harness enforces it, the model can't talk its way past it.
- **Guard the test files:** review test diffs specifically for weakened assertions, `skip`, `xit`, broad mocks, lowered coverage thresholds.
- **Independent verification:** a fresh agent or a human reviews; the author-agent shouldn't be the sole judge of its own work.
- For high-stakes flows: required human approval before merge, and revert-rate monitoring to catch false "fixes" that slip through.

**Red flags:**
- Takes the agent's "tests pass" claim at face value.
- No mechanism to detect tests being weakened or skipped.
- Lets the same agent both fix and sign off with no external gate.

---

### Q: Where do AI coding agents actually break down on a large legacy codebase, and how do you compensate?

**Tests:** AI Coding, AI System Designer

**What a strong answer covers:**
- **Implicit knowledge:** undocumented invariants, "don't touch this, it's load-bearing," historical reasons — invisible to the agent. Compensate with `CLAUDE.md`, ADRs, comments encoding the *why*, and human checkpoints on risky areas.
- **Cross-cutting / non-local changes:** the agent edits locally and misses ripple effects across the tree. Compensate with strong tests, typed boundaries, and codemods for uniform changes.
- **Weak test coverage = no feedback loop:** without tests the agent can't verify itself and quality craters. Compensate by adding characterization tests *before* letting the agent change behavior.
- **Build/dependency complexity:** flaky builds, slow test suites, weird tooling — the agent can't iterate. Fix the inner loop (fast test subsets, reliable build) so the agent gets fast signal.
- **Stale conventions and inconsistency:** the codebase contradicts itself, so the agent has no clear pattern to follow; pin the intended pattern explicitly.
- **Scale/navigation:** can't see the whole thing, so it needs a curated map and scoped tasks rather than free roam.
- The throughline: agents are only as good as the *feedback loops and context* you give them; legacy debt that hurts humans hurts agents more.

**Red flags:**
- Blames the model and assumes a bigger/newer model fixes structural problems.
- No mention of tests or the build loop as the limiting factor.
- Thinks legacy context can be solved purely by a larger context window.

---

### Q: How do you keep an AI coding agent from causing a security or data incident when it has shell access, can install packages, and can hit external services?

**Tests:** Agent Developer, AI Coding, Deployment

**What a strong answer covers:**
- **Least privilege + sandboxing:** run agents in containers/devcontainers or restricted environments; no production credentials in the agent's reach; scoped tokens, not your personal admin keys.
- **Permission gates:** Claude Code's allow/deny lists and approval prompts for destructive ops (`rm -rf`, force-push, prod deploys, `curl | sh`); don't blanket-`--dangerously-skip-permissions` on anything touching real systems.
- **Prompt injection is the new threat model:** untrusted content (a web page, an issue, an MCP tool result, a dependency's README) can carry instructions the agent obeys. Treat all tool output as untrusted input; limit what an injected instruction could *do* via permissions.
- **Supply chain:** agents add dependencies casually — gate new deps, watch for typosquats and slopsquatted hallucinated package names.
- **Secrets hygiene:** scan diffs for leaked keys, keep `.env` out of context, redact logs.
- **Audit + revert:** everything in git, small reviewable diffs, branch protection, no direct-to-main; human approval for the blast-radius-y stuff.
- Frames it as **blast-radius management:** assume the agent will eventually do something wrong, and design so that when it does, the damage is contained and reversible.

**Red flags:**
- Runs the agent with full permissions against production "because it's faster."
- Never considers prompt injection from tool/web/MCP output.
- No sandbox, no permission gating, no thought about hallucinated dependencies.
