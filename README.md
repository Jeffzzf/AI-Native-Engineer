## AI-Native-Engineer

### The Capability Standard for AI-era software engineers

> **The complete capability map for AI-era software engineers.**

**What should developers actually learn in the AI era?** The industry has no agreed answer. Bootcamps still teach 2019 syllabi. "AI engineer" job posts contradict each other. LeetCode measures nothing that matters when an agent writes the code. **This repo is the answer** — a versioned, open capability standard spanning 10 dimensions and 5 levels, from writing your first Dockerfile to architecting autonomous agent organizations.

<p align="center">
  <a href="https://github.com/ai-native-engineer/AI-Native-Engineer/stargazers"><img src="https://img.shields.io/github/stars/ai-native-engineer/AI-Native-Engineer?style=for-the-badge&logo=github&color=ffd33d" alt="Stars"></a>
  <a href="https://github.com/ai-native-engineer/AI-Native-Engineer/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License: MIT"></a>
  <a href="https://github.com/ai-native-engineer/AI-Native-Engineer/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge" alt="PRs Welcome"></a>
  <a href="https://twitter.com/intent/tweet?text=The%20Capability%20Standard%20for%20AI-era%20software%20engineers&url=https://github.com/ai-native-engineer/AI-Native-Engineer"><img src="https://img.shields.io/badge/Share%20on-X-000000?style=for-the-badge&logo=x" alt="Share on X"></a>
</p>

> ### ⭐ If this is the map you wish you'd had, **star the repo** — it's the single thing that decides whether the next engineer finds it.

---

## 🧭 The AI-Native Engineer Radar

Ten dimensions. This is the surface area of the job in 2026 — not "knows Python," but *can you ship an evaluated, deployed agent system on top of a context architecture you designed.*

```
                          CODING
                            ▲
         RESEARCH  •────────┼────────•  AI CODING
                  ╱         │         ╲
                 ╱          │          ╲
   DEPLOYMENT  •            │            •  AGENT
                ╲           │           ╱   ENGINEERING
                 ╲          │          ╱
                  ╲         │         ╱
       WORKFLOW   •─────────┼─────────•  CONTEXT
      AUTOMATION  ╲         │         ╱   ENGINEERING
                   ╲        │        ╱
                    ╲       │       ╱
          PROMPT     •──────┼──────•   MCP
          DESIGN            │
                            ▼
                       EVALUATION

        ┌───────────────────────────────────────┐
        │  Score yourself 0–5 on each spoke.     │
        │  The shape of your radar = your edge.  │
        └───────────────────────────────────────┘
```

→ **[Open the full radar](radar/)** to self-assess each dimension with concrete rubrics.

---

## 🪜 The Ladder: L1 → L5

Five levels. Every line item is a thing you can *do*, not a thing you've *heard of*.

| Level | Title | You can... | Signature tools |
|:-----:|:------|:-----------|:----------------|
| **L1** | **Programmer** | Ship, version, containerize, and test real software | Git, Docker, REST/gRPC, pytest/vitest, CI |
| **L2** | **AI-Assisted Developer** | Drive AI to write production code — and *review* what it returns | Claude Code, Cursor, Codex, Gemini CLI, effective prompting |
| **L3** | **Agent Developer** | Build agents that call tools, hold memory, and orchestrate workflows | MCP, A2A, tool calling, LangGraph, persistent memory |
| **L4** | **AI System Designer** | Design multi-agent systems with eval harnesses and knowledge/context architectures | Multi-agent orchestration, eval pipelines, RAG/knowledge graphs |
| **L5** | **AI-Native Architect** | Stand up a digital workforce — agent organizations that run autonomously | Agent orgs, autonomous company design, human-in-the-loop governance |

→ **[Read the full roadmap](roadmap/)** with the exact skills, projects, and signals for each level.

---

## 🗺️ Repo map

| Folder | What's inside |
|:-------|:--------------|
| 📡 **[radar/](radar/)** | The AI-Native Engineer Radar — the 10-dimension capability map and scoring rubric |
| 🪜 **[roadmap/](roadmap/)** | The 5 capability levels, L1 Programmer → L5 AI-Native Architect, with milestones |
| 🎤 **[interview/](interview/)** | Real interview question banks per dimension — AI Coding, Agent Engineering, Context Engineering, MCP, Evaluation, Workflow Automation, Prompt Design, Deployment & Production |
| 🎭 **[mock-interview/](mock-interview/)** | Full mock interview scripts per role — Frontend AI, Backend AI, Agent Engineer, AI Product Engineer |
| 🤖 **[skills/interviewer/](skills/interviewer/)** | A Claude Code `/interviewer` skill that runs an adaptive mock interview on you |
| 🧩 **[agent-patterns/](agent-patterns/)** | Agent design pattern catalog — the reusable building blocks of L3+ systems |
| 🔌 **[mcp/](mcp/)** | Practical Model Context Protocol guide — servers, tools, transports, real wiring |
| 📐 **[cursor-rules/](cursor-rules/)** | Battle-tested AI coding rules templates for Cursor / Claude Code |
| 📚 **[resources/](resources/)** | Curated awesome list — the signal, none of the noise |

---

## 🚀 Quick start

**1. Assess yourself on the radar.** Score 0–5 across all ten dimensions and find your weakest spoke.
```bash
git clone https://github.com/ai-native-engineer/AI-Native-Engineer.git
open AI-Native-Engineer/radar/README.md
```

**2. Find your level.** Open [`roadmap/`](roadmap/) and locate the highest rung where you can *do* every line item — not the highest you recognize.

**3. Run a mock interview in Claude Code.** Drop the `/interviewer` skill in and get grilled adaptively on your target role.
```text
/interviewer role=agent-engineer level=L3
```

**4. Close the gap.** Drill the [`interview/`](interview/) banks for your weak dimensions, then build the project at the next rung up.

---

## 👥 Who is this for?

| You are... | Use it to... |
|:-----------|:-------------|
| 🎯 **Job seekers** | Stop grinding LeetCode for jobs that no longer exist. Train on what AI-era interviews actually ask. |
| 👩‍💻 **Developers** | Get an honest map of your gaps and a concrete path from L2 to L4. |
| 🧑‍💼 **Eng managers** | A shared vocabulary for leveling, hiring rubrics, and growth plans. |
| 🏛️ **CTOs** | A capability standard to benchmark and upskill your whole org. |
| 🚀 **AI founders** | Define the roles you're hiring for — before the titles even stabilize. |

---

## 🔥 The questions everyone screenshots

A taste of the flagship banks. If these make you pause, that's the point — full answers and follow-ups live in [`interview/`](interview/).

- **Context Engineering** — Your agent's context window is 90% full mid-task. Walk me through *exactly* what you evict, what you summarize, and what you offload to external memory — and how you decide.
- **MCP** — Design an MCP server that exposes a production database. How do you scope tools, handle auth, and stop the model from issuing a destructive query?
- **Evaluation** — Your agent passes every unit test but users say it "feels worse." Build the eval harness that catches *that*.
- **Agent Engineering** — Single agent with 20 tools, or 5 specialized sub-agents with handoffs? Defend your choice on cost, latency, and failure modes.
- **Prompt Design** — A prompt works at 95% on Sonnet and 60% after a model upgrade. Diagnose it without retraining anything.

---

## 🤝 Contributing

This is a **living standard** — the field moves monthly, and so should this map. We want new interview questions from real loops, agent patterns you've shipped, MCP recipes, and roadmap corrections.

- Read [`CONTRIBUTING.md`](CONTRIBUTING.md), open a PR, or file an issue with the `question` / `pattern` / `roadmap` label.
- High bar: everything is concrete, tool-specific, and current. No fluff, no listicles.

**PRs welcome** — especially from people who interview *and* get interviewed.

---

## 📈 Star history

If this saved you a month of guessing, the star is the thanks. Watch the curve go vertical:

[![Star History Chart](https://api.star-history.com/svg?repos=ai-native-engineer/AI-Native-Engineer&type=Date)](https://star-history.com/#ai-native-engineer/AI-Native-Engineer&Date)

> ### ⭐ **Star the repo** · 🔁 **Share it on X/Reddit** · 🧭 **Send it to the engineer who needs the map**

---

## 📄 License

[MIT](LICENSE). Use it, fork it, teach with it, build your hiring rubric on it. Attribution appreciated, not required.
