## Rules Files: The Operating Manual for Your AI Pair Programmer

A rules file is the system prompt you ship with your repo. Every time Claude Code, Cursor, Codex, or Gemini CLI touches your code, it reads these files first. Get them right and the assistant writes code that looks like *your* team wrote it. Get them wrong (or skip them) and you spend your day re-explaining the same conventions, rejecting the same hallucinated imports, and reformatting the same output.

This guide covers why rules files matter, what separates a good one from a useless one, the mistakes that quietly poison your output, and four ready-to-copy starter templates. It targets **L2 (AI-Assisted Developer)** and up — if you're past the "git and Docker" stage and now living inside an agentic editor, this is for you.

---

### Why rules files matter

Modern coding agents are stateless between sessions. They don't remember that your team banned default exports, that `src/db/client.ts` is the only blessed way to reach Postgres, or that you run `pnpm`, not `npm`. Without a durable instruction layer, you re-teach those facts in every chat — and the model still forgets mid-session once context fills up.

Rules files fix this by injecting persistent, repo-scoped instructions into the model's context on every run:

- **Consistency** — the same conventions apply across every contributor and every session, human or agent.
- **Less context burn** — the agent stops rediscovering your architecture and spends its tokens on the actual task.
- **Fewer review cycles** — output arrives pre-aligned with your lint rules, naming, and test patterns, so PRs are smaller and cleaner.
- **Onboarding for agents** — a good `CLAUDE.md` is also a good `ARCHITECTURE.md`. New human hires read it too.
- **Guardrails** — "never commit secrets," "never run destructive migrations without confirmation," "always run the test suite before declaring done" become enforced defaults.

As of 2025–2026 this is table stakes. A repo without rules files signals an immature AI workflow the same way a repo without CI did a decade ago.

---

### The file formats, and how they differ

| File | Used by | Scope | Notes |
|---|---|---|---|
| `CLAUDE.md` | Claude Code CLI | Repo root (+ nested per-directory, + `~/.claude/CLAUDE.md` global) | Markdown prose. Loaded automatically. Supports `@path/to/file` imports. Nested files merge as the agent navigates into subdirs. |
| `.cursor/rules/*.mdc` | Cursor | Per-rule files with frontmatter | The current Cursor format. Each rule has metadata (`globs`, `alwaysApply`, `description`) controlling when it activates. |
| `.cursorrules` | Cursor (legacy) | Repo root, single file | Older single-file format. Still read, but Cursor steers you toward `.cursor/rules/`. Keep one for backward compat if you like. |
| `AGENTS.md` | Codex, Gemini CLI, Jules, others | Repo root | The emerging cross-vendor convention. Plain markdown. Many tools now read it as a fallback. |

**`CLAUDE.md` vs `.cursorrules` — the practical differences:**

- **Granularity.** `CLAUDE.md` is prose-first and hierarchical: drop one in root for global context and additional ones in subdirectories (`packages/api/CLAUDE.md`) for local rules. Cursor's `.cursor/rules/*.mdc` instead uses `globs` frontmatter so a rule fires only when matching files are in context — e.g. a React rule scoped to `**/*.tsx`.
- **Imports.** `CLAUDE.md` can pull in other files with `@README.md` or `@docs/conventions.md`, so you avoid duplicating canonical docs. `.cursorrules` has no import mechanism; `.mdc` rules can reference files but it's looser.
- **Invocation.** Claude Code lets you append a quick note to `CLAUDE.md` mid-session with the `#` shortcut. Cursor rules are edited in the file/UI.
- **Tone of content.** Because Claude Code is a terminal agent that runs commands, `CLAUDE.md` should document *how to operate the repo* (build, test, lint, run commands). Cursor is editor-centric, so its rules lean toward *how to write code* (style, patterns, framework idioms). In practice you want both kinds in both files.

The good news: 90% of the content is identical. Write your conventions once, then keep `CLAUDE.md` and your Cursor rules in sync (a short script or a single shared `@conventions.md` import helps).

---

### Principles of a good rules file

**1. Be specific. Generic advice is noise.**
The model already knows "write clean code" and "handle errors." It does *not* know that your codebase uses `Result<T, E>` instead of throwing, or that all dates are UTC ISO-8601. Tell it the things only your team knows.

> Bad: "Write good tests."
> Good: "Tests use Vitest. Co-locate as `*.test.ts` next to source. Mock network with `msw`, never `vi.mock` on fetch directly. One top-level `describe` per exported symbol."

**2. Encode conventions, not preferences the linter already enforces.**
If Prettier and ESLint handle it, don't spend tokens restating it — point at the config instead. Reserve the rules file for things tools *can't* catch: architecture boundaries, naming semantics, which abstraction to reach for.

**3. Point to canonical files.**
The single highest-leverage line in a rules file is a pointer. "When adding an API route, copy the structure of `src/routes/users.ts`." The agent will read that file and mirror it perfectly — far more reliably than following a paragraph of prose.

**4. Keep it short.**
Every token in a rules file is loaded on every request and competes with the actual task for attention. Aim for a tight, skimmable doc — not an exhaustive wiki. If it's over a couple hundred lines, you're probably duplicating docs that should be `@`-imported or linked instead. Long, rambling rules files get partially ignored; the model weights them less as they grow.

**5. Use imperatives and structure.**
Bullet points and short imperative sentences ("Use X." "Never Y.") parse better than flowing paragraphs. Group with headers. The model pattern-matches structure.

**6. Document the build/test/run loop explicitly.**
Agents need to verify their own work. Spell out the exact commands: how to install, run the dev server, run a single test, typecheck, and lint. An agent that can run your tests fixes its own bugs before you see them.

**7. Version it like code.**
Commit rules files. Review changes to them in PRs. They are infrastructure, and a bad edit degrades every future AI interaction in the repo.

---

### Common mistakes

- **Dumping your whole style guide.** A 1,000-line `CLAUDE.md` is worse than a 60-line one. The signal drowns. Prune ruthlessly.
- **Restating the obvious.** "Use meaningful variable names" wastes context. Delete anything a competent dev or linter assumes by default.
- **Letting it rot.** You migrated from `npm` to `pnpm` six months ago but the rules file still says `npm install`. Now the agent runs the wrong command and you debug a non-bug. Stale rules are actively harmful — treat them like any other broken config.
- **No verification loop.** If you don't tell the agent how to run tests, it can't check itself, and it will confidently hand you broken code.
- **Vague boundaries.** "Keep the code modular" means nothing. "Domain logic lives in `src/domain/` and must not import from `src/infra/`" is enforceable.
- **Forgetting `.gitignore`-style exclusions.** Tell the agent which directories to ignore (`dist/`, `.next/`, generated clients) so it doesn't waste a turn reading 40k lines of build output.
- **One giant file for a monorepo.** Use nested `CLAUDE.md` / scoped Cursor `globs` so each package gets only its relevant rules.
- **Treating it as write-once.** The best rules files grow with the project. When the agent repeatedly makes the same mistake, that's your signal to add a rule.

---

### Starter templates

Copy one of these into `CLAUDE.md`, `.cursorrules`, or `.cursor/rules/main.mdc` and edit the bracketed parts. The same content works across tools; adjust the build/run commands to your stack.

#### Generic starter (any language)

```markdown
# Project: [name]

[One-sentence description of what this project does.]

## Stack
- Language: [e.g. Go 1.23]
- Package manager: [e.g. go mod]
- Key deps: [list the 3-5 that matter]

## Commands
- Install:   `[command]`
- Dev/run:   `[command]`
- Test all:  `[command]`
- Test one:  `[command -run TestName]`
- Lint:      `[command]`
- Typecheck: `[command]`

Always run the test and lint commands before considering a task complete.

## Architecture
- Entry point: `[path]`
- [Layer/dir]: [what lives here, what it may/may not import]
- Canonical examples to copy when adding features:
  - New [thing]: mirror `[path/to/example]`

## Conventions
- [Naming rule the linter can't enforce]
- [Error-handling pattern, e.g. "return errors, don't panic"]
- [Anything non-obvious about how this repo works]

## Do not
- Edit generated files in `[dir]` (regenerate with `[command]`).
- Commit secrets, `.env`, or credentials.
- Add a dependency without checking it's not already vendored.
```

#### TypeScript / React starter

```markdown
# Project: [name] — web app

## Stack
- TypeScript (strict), React 19, Next.js (App Router)
- Package manager: pnpm
- Styling: Tailwind CSS v4
- State: [e.g. Zustand / TanStack Query]
- Tests: Vitest + Testing Library; E2E with Playwright

## Commands
- Install:   `pnpm install`
- Dev:       `pnpm dev`
- Test:      `pnpm test`
- Test one:  `pnpm test path/to/file.test.tsx`
- Lint+fix:  `pnpm lint --fix`
- Typecheck: `pnpm typecheck`

Run `pnpm typecheck` and `pnpm test` before declaring done. Fix all type errors — never use `@ts-ignore` or `any` to silence them.

## Conventions
- Functional components only. No class components.
- Named exports only — no default exports.
- Server Components by default; add `"use client"` only when you need hooks or browser APIs.
- Data fetching: TanStack Query in client components; `fetch` in server components. Never fetch in `useEffect`.
- Co-locate tests as `Component.test.tsx` beside the component.
- Tailwind utility classes inline; no separate CSS files. Use `cn()` from `@/lib/utils` to merge conditional classes.
- Imports use the `@/` alias, not deep relative paths.

## Structure
- `app/`        — routes (App Router)
- `components/` — reusable UI; `components/ui/` is shadcn-generated, don't hand-edit
- `lib/`        — pure helpers, no React
- `hooks/`      — custom hooks, prefixed `use`

When adding a new page, mirror `app/dashboard/page.tsx`.
When adding a form, copy the react-hook-form + zod pattern in `components/forms/profile-form.tsx`.

## Do not
- Introduce a new state library or UI kit without asking.
- Use `any`, non-null `!` assertions, or `@ts-ignore`.
- Edit files in `components/ui/` by hand — re-run the shadcn generator.
```

#### Python starter

```markdown
# Project: [name] — Python service

## Stack
- Python 3.12, managed with uv
- Web: FastAPI + Pydantic v2
- DB: SQLAlchemy 2.0 (async) + Alembic
- Tests: pytest + pytest-asyncio
- Lint/format: Ruff (replaces black, isort, flake8)
- Types: mypy (strict)

## Commands
- Install:   `uv sync`
- Run:       `uv run uvicorn app.main:app --reload`
- Test:      `uv run pytest`
- Test one:  `uv run pytest tests/test_x.py::test_name`
- Lint+fix:  `uv run ruff check --fix . && uv run ruff format .`
- Typecheck: `uv run mypy app`

Run pytest and mypy before finishing. All public functions need type hints.

## Conventions
- Pydantic models for all request/response schemas — never raw dicts at API boundaries.
- Async all the way down: async route → async service → async repo. No sync DB calls in request handlers.
- Dependency injection via FastAPI `Depends`, not module-level globals.
- Custom exceptions in `app/errors.py`; map them to HTTP responses in one exception handler. Don't raise `HTTPException` deep in business logic.
- Use `pathlib.Path`, f-strings, and `match` where it reads cleanly.

## Structure
- `app/api/`      — routers (thin; HTTP concerns only)
- `app/services/` — business logic (no FastAPI imports here)
- `app/db/`       — models, session, repositories
- `app/schemas/`  — Pydantic models
- `tests/`        — mirror the `app/` tree

When adding an endpoint, copy `app/api/users.py`.
When adding a DB model, mirror `app/db/models/user.py` and create an Alembic migration with `uv run alembic revision --autogenerate -m "..."`.

## Do not
- Commit migrations without reviewing the autogenerated SQL.
- Use the global `requests` lib — use the async `httpx` client in `app/clients/`.
- Catch bare `except:`.
```

#### Agent / LLM-app starter (L3–L4)

```markdown
# Project: [name] — agentic LLM application

## Stack
- Python 3.12, uv
- Orchestration: LangGraph (stateful graphs, not bare chains)
- Model providers: Anthropic (Claude) primary, via the official SDK
- Tools exposed/consumed via MCP (Model Context Protocol)
- Eval: [e.g. promptfoo / a custom harness in `evals/`]
- Tracing: [e.g. LangSmith / OpenTelemetry]

## Commands
- Install:    `uv sync`
- Run agent:  `uv run python -m app.run`
- Run evals:  `uv run python -m evals.run`        # MUST pass before merge
- Test:       `uv run pytest`
- Lint:       `uv run ruff check --fix .`

Any change to a prompt, tool, or graph node MUST be validated against the eval suite. A change that drops eval scores is a regression, not a feature.

## Architecture
- `app/graph.py`    — the LangGraph state machine. Nodes are pure-ish functions over typed state.
- `app/state.py`    — the `TypedDict`/Pydantic graph state. Single source of truth for what flows between nodes.
- `app/tools/`      — tool definitions. Each tool has a precise docstring (the model reads it) and validated args.
- `app/prompts/`    — prompts as versioned files, not inline strings. Reference by name.
- `app/mcp/`        — MCP server/client config.
- `evals/`          — datasets + graders. Add a case here for every bug you fix.

## Context engineering rules
- Keep the system prompt lean; load reference material on demand via tools/retrieval, not by stuffing the prompt.
- Pass structured state between nodes — never serialize the whole conversation history into every call. Summarize/compact long histories.
- Every tool returns structured, minimal output. No dumping raw 50k-token API responses into context.
- Make tool descriptions specific and action-oriented; the model selects tools by their docstrings.

## Prompt rules
- Prompts live in `app/prompts/*.md`, loaded by name. No hardcoded prompt strings in logic.
- Use prompt caching for stable system/context prefixes to cut latency and cost.
- When editing a prompt, add or update the corresponding eval case in the same change.

## Reliability
- Wrap every model and tool call with timeouts and a retry/backoff policy.
- Validate model output against a schema (Pydantic / structured outputs) before acting on it. Never `eval()` or directly execute model-generated code without a sandbox.
- Log every model call with inputs, outputs, token counts, and latency for tracing.

## Do not
- Add a new tool without an eval case exercising it.
- Hardcode API keys — read from env / secrets manager.
- Let an agent run shell commands or write files without an explicit allowlist and confirmation gate.
```

---

### Keeping rules files alive

Treat your rules file as a living artifact, not a one-time setup:

1. **When the agent repeats a mistake, add a rule.** That friction is free feedback. Each new rule pays for itself across every future session.
2. **When you change tooling, update the commands the same day.** Stale commands are worse than no commands.
3. **Prune quarterly.** Delete rules the linter now enforces, rules nobody follows, and rules for code that no longer exists.
4. **Keep `CLAUDE.md`, `AGENTS.md`, and Cursor rules in sync** — share a canonical `@conventions.md` import where the tool supports it, or script the copy.

A repo whose rules file is tight, current, and points at canonical examples turns any coding agent into a contributor who already knows the codebase. That's the whole game.
