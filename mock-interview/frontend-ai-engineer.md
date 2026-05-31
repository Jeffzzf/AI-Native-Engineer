## Frontend AI Engineer — Mock Interview

**Role scope.** You build user-facing AI products: streaming chat surfaces, generative UI (model-driven components, `useChat`/`streamUI` patterns), agent loops embedded in the browser, tool-calling that touches the DOM, and the glue between a React/Next.js front end and an LLM backend. You are the person who makes "AI" feel fast, trustworthy, and non-janky to a real user. You are expected to be a daily driver of Claude Code / Cursor, not someone who occasionally pastes into a chat window.

**Leveling target.** This interview targets **L2 (AI-Assisted Developer) solidly, with a clear bar for L3 (Agent Developer)**. We want every hire to be a strong L2 — fast with Claude Code/Cursor, ruthless about reviewing AI output, fluent in modern frontend. The senior bar is L3: you can wire MCP tools, manage agent memory/state on the client, and orchestrate multi-step tool-calling without it falling apart. We are explicitly **not** requiring L4/L5 (multi-agent eval harnesses, agent orgs) for this role, but L4 signals on evaluation and context engineering are a strong plus and move you up a band.

**Format.** 45 minutes, 5 questions, escalating. Roughly: 5 min intro/Q1, 8 min Q2, 8 min Q3, 12 min Q4 (open design), 8 min Q5, 4 min candidate questions.

**Dimensions covered:** Coding, AI Coding, Agent Engineering, Context Engineering, MCP, Prompt Design, Evaluation, Deployment.

---

### Q1 — Streaming a chat UI (warm-up)

**Q.** A user types a question and we call an LLM. Walk me through how you stream the response into a React UI token-by-token. What are you rendering, how does the data get there, and what breaks if you do it naively?

**What we're testing**
- Capability: **L1 Programmer**, **L2 AI-Assisted Developer**
- Dimensions: **Coding**, **Deployment** (transport), **AI Coding**

**Scoring rubric**

| Score | Signal |
|-------|--------|
| 1 | Thinks you wait for the full response then `setState`. No notion of streaming transport. |
| 2 | Knows streaming exists, hand-waves "websockets or something," can't explain SSE vs. polling. |
| 3 | Server-Sent Events / chunked `fetch` with `ReadableStream`; appends deltas to state; mentions an abort/cancel path. |
| 4 | Names the AI SDK (`useChat`/`streamText`), handles backpressure, partial-token flushing, markdown re-render cost, and `AbortController` on unmount. |
| 5 | Above + discusses render thrash (batching tokens per frame), optimistic UI, error/retry mid-stream, and resumable streams after a dropped connection. |

**A strong answer.** "Backend exposes a streaming endpoint — SSE or chunked HTTP. On the client I'd use the Vercel AI SDK's `useChat`, which gives me a `messages` array that updates as deltas arrive; under the hood it reads a `ReadableStream` and appends token deltas to the assistant message. I render markdown, but re-parsing the full string on every token is expensive, so I batch tokens to ~1 per animation frame and only re-highlight code blocks when a fence closes. I keep an `AbortController` so navigating away or hitting stop cancels the request — otherwise you leak a stream and keep billing tokens. For dropped connections I'd want resumable streams (AI SDK supports a `resume` flow with a stored stream ID) so a refresh doesn't lose a half-written answer. Errors mid-stream get rendered inline, not as a toast that wipes the partial text."

**A weak answer.** "I'd `await fetch`, get the JSON, and set it in state. If I wanted it to feel live I could add a typing animation that reveals the text character by character." — Falls short: this is fake streaming over a blocking request, so the user stares at a spinner for 8 seconds before any "typing" starts. No transport understanding, no cancellation, no concept that the latency win of streaming is real, not cosmetic.

---

### Q2 — Living in the agentic IDE

**Q.** You're shipping a moderately complex feature — say a multi-step form wizard with validation and an API integration — using Claude Code or Cursor. How do you actually drive the tool? What goes in your prompt, what context do you give it, and how do you keep it from going off the rails on a large codebase?

**What we're testing**
- Capability: **L2 AI-Assisted Developer**
- Dimensions: **AI Coding**, **Context Engineering**, **Prompt Design**

**Scoring rubric**

| Score | Signal |
|-------|--------|
| 1 | "I ask it to build the feature and copy what it gives me." One-shot, no review. |
| 2 | Iterates by chatting but feeds no project context; surprised when output ignores conventions. |
| 3 | Uses a `CLAUDE.md`/`.cursorrules`, points at relevant files, reviews diffs, runs tests before accepting. |
| 4 | Decomposes into a plan first, uses subagents/parallel tasks or plan mode, curates context (right files, not the whole repo), commits in small reviewable chunks. |
| 5 | Above + has a mental model of the context window as a budget, uses custom slash commands/hooks, writes the spec as a doc the agent reads, and treats AI output with the same review rigor as a junior's PR. |

**A strong answer.** "First I don't one-shot it. I have the agent write a plan — Claude Code's plan mode, or I just ask for an implementation outline and approve it before any code. I keep a `CLAUDE.md` describing our stack (Next.js App Router, Zod for validation, TanStack Query, our component library) so it doesn't invent patterns. For context I point it at the existing form components and the API client rather than dumping the whole repo — context is a budget and irrelevant files dilute the signal. I build in small commits: scaffold the steps, then validation, then the API wiring, reviewing each diff like a junior dev's PR. I have it run the test suite and typecheck before I accept. When it spins on a hard bug I stop, read the actual error myself, and give it a tighter prompt instead of letting it guess five times. For repeated chores I have slash commands and a hook that runs lint on save."

**A weak answer.** "Cursor's pretty good now, so I describe the feature in the chat and let it generate the files, then I tweak whatever looks off." — Falls short: no context curation, no plan, no test gate, and "tweak whatever looks off" means bugs that aren't visually obvious ship. This person is a passenger, not a driver — they'll be fast on greenfield toys and dangerous in a real codebase.

---

### Q3 — Generative UI and tool-calling on the client

**Q.** Instead of the model just returning text, we want it to render real interactive components — a weather card, a date picker, a confirm-purchase button. How do you architect "generative UI" where the LLM decides which components to render? How does a tool call become a React component, and how do you keep it safe?

**What we're testing**
- Capability: **L2 → L3**
- Dimensions: **Agent Engineering** (tool calling), **Coding**, **Context Engineering**

**Scoring rubric**

| Score | Signal |
|-------|--------|
| 1 | Wants the model to return raw HTML and `dangerouslySetInnerHTML` it. |
| 2 | Knows tools exist but maps them loosely; no schema; no safety thought. |
| 3 | Defines tools with typed schemas (Zod), maps each tool name to a whitelisted React component, renders with validated props. |
| 4 | Uses `streamUI`/tool-result rendering, streams loading→final component states, handles the human-in-the-loop confirm action round-tripping back to the model. |
| 5 | Above + treats the component registry as the security boundary (no arbitrary render), validates every prop, handles tool errors as renderable states, and reasons about prompt-injection causing unwanted component renders. |

**A strong answer.** "The model never produces UI directly — it calls tools, and tools map to a fixed registry of components. I define each tool with a Zod schema (`getWeather` returns `{ city, tempF, condition }`), and the renderer has a switch: tool name → whitelisted component, props validated against the schema before render. With the AI SDK's `streamUI` I can stream an intermediate loading component while the tool runs, then swap to the final card. For an action like confirm-purchase, the button's click dispatches a new tool result back into the conversation so the model knows the user confirmed — that's the human-in-the-loop round trip. Crucially the registry is the security boundary: the model can only ever render components I've allowlisted, with props I've validated, so a prompt injection in retrieved content can't make it render an `<iframe>` or exfiltrate anything. Tool errors render as an error card, not an unhandled throw."

**A weak answer.** "I'd have the model output a JSON blob describing the UI, maybe even some JSX or HTML, and I'd render that dynamically so it's flexible." — Falls short: rendering model-authored markup is a direct XSS/injection hole, and "flexible" arbitrary rendering means you can't reason about what ever appears on screen. No schema validation, no allowlist, no concept of the component registry as a trust boundary.

---

### Q4 — Open design: embed a support agent in a web app

**Q.** Design a customer-support agent embedded in our SaaS web app. It should answer product questions, take actions on the user's account (e.g., change a plan, issue a refund up to $50), and escalate to a human when it can't help. Walk me through the frontend architecture, how the agent loop works, what state/memory lives where, what tools it gets, and — importantly — how you'd know it's actually working in production. Assume a real org will run this.

**What we're testing**
- Capability: **L3 Agent Developer**, reaching into **L4 AI System Designer**
- Dimensions: **Agent Engineering**, **MCP**, **Context Engineering**, **Evaluation**, **Workflow Automation**, **Deployment**

**Scoring rubric**

| Score | Signal |
|-------|--------|
| 1 | A chatbot that answers FAQs. No tools, no memory, no eval, no escalation logic. |
| 2 | Adds a couple of tools but no auth/permission boundary; memory is "just keep the messages"; "we'd test it manually." |
| 3 | Tool-calling loop with typed tools, server-side action execution with auth checks, conversation memory + session state, a defined escalation path. |
| 4 | Above + memory tiers (short-term thread vs. durable user/account context via retrieval), MCP for backend tools, human-in-the-loop confirmation for risky actions, guardrails on the $50 refund limit enforced server-side, and an **evaluation** plan (offline eval set + production traces/observability). |
| 5 | Above + orchestration framework reasoning (LangGraph/AI SDK agent loop with explicit state machine), failure containment (tool retries, fallbacks, "I don't know" path), eval as a harness with scored test cases + LLM-as-judge + regression gating on deploy, latency/cost budgets, and a rollout strategy (canary, kill switch). |

**A strong answer.** "**Frontend:** a chat widget (streaming, the Q1/Q3 stack) with generative UI — plan changes and refund confirmations render as real components with a confirm button, never as the model 'doing it' silently. The widget holds only ephemeral UI state; the agent loop and all authority live server-side.

**Agent loop:** I'd model it as an explicit state machine — LangGraph or the AI SDK's agent loop — not an open-ended while-loop, because support has clear states: gather context → answer or act → confirm → escalate. The model gets a tool set, calls tools, observes results, repeats until it answers or hits the escalation node.

**Tools (via MCP so the same servers back web + internal tools):** `searchDocs` (RAG over product docs), `getAccount`, `changePlan`, `issueRefund`, `createTicket` (escalation). Every tool runs server-side and re-checks auth — the agent's identity is the logged-in user's session; it cannot act on another account. The $50 refund cap is enforced in the `issueRefund` handler, not by trusting the prompt — the model asking for $500 just gets rejected. Risky tools require a human-in-the-loop confirm: the model proposes, the user clicks confirm, the confirmation is the thing that actually fires the action.

**Memory:** short-term is the thread (the message list, trimmed/summarized as it grows to stay in budget). Durable memory is the user's account + entitlement data, pulled via retrieval at the start of each turn rather than stuffed permanently — context engineering, not a giant system prompt. Past tickets get retrieved when relevant.

**Escalation:** explicit. Low confidence, an out-of-policy request, repeated tool failure, or the user asking for a human → `createTicket` with the conversation transcript attached, and the UI hands off gracefully.

**How I know it works (the part most people skip):** offline I build an eval set of real support scenarios with expected outcomes — did it pick the right tool, stay within the refund cap, escalate when it should — scored with assertions plus LLM-as-judge for answer quality. That eval runs in CI and gates deploys so a prompt change can't silently regress. In production I instrument every run with tracing (Langfuse/LangSmith-style): tool calls, latency, cost, resolution vs. escalation rate, and thumbs-up/down. I roll out as a canary behind a flag with a kill switch, watch the dashboards, then ramp. Latency and per-conversation cost are budgets I track, not afterthoughts."

**A weak answer.** "I'd use a chat component connected to the LLM with a good system prompt that explains the product and the refund rules, give it functions for the account actions, and keep the chat history so it has memory. For testing I'd try a bunch of questions and see if the answers look right." — Falls short on the things that make it a *system*: the $50 cap lives in the prompt (the model can be talked past it), no auth boundary on the tools (a serious security gap), "keep the chat history" isn't a memory strategy and will blow the context window, escalation is undefined, and "try a bunch of questions" is not evaluation — there's no regression gate, no production observability, no rollout safety. It would demo fine and fail in week one.

---

### Q5 — Reviewing the agent's own output (judgment)

**Q.** Your AI coding agent just produced a 600-line PR that adds a new streaming endpoint and rewires three components. The tests pass. What do you actually do before merging — and tell me about a time AI-generated code looked right but was subtly wrong.

**What we're testing**
- Capability: **L2 AI-Assisted Developer** (the review muscle), maturity/judgment
- Dimensions: **AI Coding**, **Coding**, **Evaluation**

**Scoring rubric**

| Score | Signal |
|-------|--------|
| 1 | "Tests pass, so I merge." Treats green CI as proof of correctness. |
| 2 | Skims the diff, trusts the agent for anything that looks plausible. |
| 3 | Reads the whole diff, checks it against the actual requirement, runs it locally, looks for missing edge cases. |
| 4 | Specifically hunts for the failure modes of AI code: plausible-but-wrong logic, hallucinated APIs, weak error handling, missing cancellation/cleanup, tests that assert the bug. Has a concrete war story. |
| 5 | Above + a systematic review stance — security/injection surface, perf regressions, scope creep beyond the ask, and a sense for which parts to trust vs. scrutinize. Treats passing tests as necessary, never sufficient. |

**A strong answer.** "Passing tests are necessary, not sufficient — agents happily write tests that assert their own buggy behavior. I read the entire diff against the original requirement first: did it do what I asked, and only what I asked? 600 lines for this smells like scope creep, so I'd check it didn't 'helpfully' refactor unrelated things. Then the AI-specific failure modes: hallucinated or wrong API usage on the streaming endpoint, missing `AbortController` cleanup on unmount (classic), error paths that just swallow exceptions, and any place it touched auth or rendered untrusted content. I run it locally and try the unhappy paths the tests skip. A concrete case: an agent wrote a `useEffect` that fetched on a dependency that changed every render, so it looked correct and passed a shallow test but fired an infinite request loop in the browser — only caught it watching the network tab. Lesson: for AI output I trust the boring parts and scrutinize anything touching async lifecycle, security, and state."

**A weak answer.** "If the tests pass and the code reads cleanly, I'll approve it — that's the whole point of having the AI and the tests. If something's broken we'll catch it in QA." — Falls short: green tests are exactly the trap, "reads cleanly" is the failure mode of AI code (it always reads cleanly), and outsourcing correctness to downstream QA is how subtly-wrong agent output reaches users. No review muscle, which is the single most important L2 skill.

---

### What a hire looks like

- **Strong L2 (the bar):** fluent driver of Claude Code/Cursor, real streaming/frontend chops (Q1–Q2), and — non-negotiable — the review judgment in Q5. Solid on Q3.
- **L3 (senior):** everything above plus a coherent Q4 design — typed tools, server-side auth boundary, memory tiers, MCP, human-in-the-loop, and a genuine evaluation + observability story.
- **L4 signals (level up):** treats evaluation as a regression-gating harness, reasons explicitly about context as a budget and an agent loop as a state machine. Bonus, not required for the role.

**Auto-fail signals:** merges on green tests, renders model-authored HTML, enforces business rules (the $50 cap) in the prompt, or has never actually shipped with an agentic IDE.
