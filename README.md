# 🧬 Agent-DNA

**The core DNA every AI agent should have.**

A phased, research-driven engineering system for building production-quality AI agents. Stop one-shotting agents. Start engineering them.

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)

---

## What is Agent-DNA?

Agent-DNA is an **engineering methodology** — not a framework, not a library — for building AI agents that actually work in production.

Every time you say "build me an agent," Agent-DNA enforces:

- **9 structured build phases** with user checkpoints
- **24 engineering principles** (12 original factors + 12 modern extensions)
- **Mandatory external research** at every phase (no lazy building)
- **A DNA scorecard** (/240) to audit any agent's quality
- **Adaptive complexity** — light for simple agents, deep for complex ones

## The Problem It Solves

Most AI agents are built in one shot: get a prompt, grab some tools, loop until done, ship it. This works for demos. It fails in production because:

- No research on what already exists
- No explicit architecture decisions
- No prompt testing before integration
- No error handling strategy
- No cost controls
- No human-in-the-loop design
- No testing against known failure modes

Agent-DNA fixes this by making every agent go through a disciplined engineering process.

## The 24 Principles

### 12-Factor Foundation (from [HumanLayer](https://github.com/humanlayer/12-factor-agents), updated for 2026)

| # | Factor | Rule |
|---|--------|------|
| 1 | NL → Tool Calls | LLM converts language to structured JSON. Your code executes it. |
| 2 | Own Your Prompts | Write prompts explicitly. Never let a framework hide them. |
| 3 | Own Your Context | Curate what the LLM sees. Every token costs money and attention. |
| 4 | Tools = Structured Output | Tool calls are just JSON. LLM decides WHAT, your code decides HOW. |
| 5 | Unify State | Agent state and business state live together. One source of truth. |
| 6 | Launch/Pause/Resume | Agents must save state, pause, and resume after interruptions. |
| 7 | Human Contact as Tool | "Ask a human" is a tool call, not a failure mode. |
| 8 | Own Control Flow | YOU write the if/else after each step. Not the framework. |
| 9 | Compact Errors | Errors go back into context. Let the LLM self-heal (max 3 retries). |
| 10 | Small & Focused | One agent, one job. Compose small agents, don't build mega-agents. |
| 11 | Trigger Anywhere | Same agent, many entry points — API, webhook, cron, chat, email. |
| 12 | Stateless Reducer | Each step = pure function. (state + event) → new_state. Replayable. |

### 12 DNA Extensions (modern production patterns)

| # | Extension | Rule |
|---|-----------|------|
| D1 | Cost Engineering | Every LLM call has a budget ceiling. Route cheap tasks to cheap models. |
| D2 | Safety First | Validate all outputs. Defend against prompt injection (OWASP #1 risk). |
| D3 | Test the Untestable | Golden path tests, eval frameworks, edge case injection. |
| D4 | Observe Everything | Log decisions, trace calls, measure latency and cost per run. |
| D5 | Fallback Chains | Primary fails? Source B ready. Source B fails? Source C. |
| D6 | Cache Before Call | Check if you already have the data before hitting any API. |
| D7 | API First | Prefer structured APIs over scraping. Always. |
| D8 | Deterministic Where Possible | Only use LLM where you NEED intelligence. Plain code elsewhere. |
| D9 | Context Engineering | Design around KV-cache. Keep prefix stable, context append-only. |
| D10 | Orchestration Patterns | Choose the right multi-agent pattern for your needs. |
| D11 | Evaluation Pipeline | Offline evals + online monitoring + human review sampling. |
| D12 | Prompt Injection Defense | Layered defense: input screening, output validation, monitoring. |

## The 9 Build Phases

```
Phase 1: DISCOVERY 🔍      — Understand the problem. Research what exists.
Phase 2: ARCHITECTURE 🏗️    — Design tools, context, models, safety level.
Phase 3: PROMPT ENGINEERING ✍️ — Write, test, and version all prompts.
Phase 4: STATE & DATA 💾    — Design persistence, events, pause/resume.
Phase 5: CONTROL FLOW 🔀   — Map every decision point and error path.
Phase 6: IMPLEMENTATION 🛠️  — Build it using templates and previous phases.
Phase 7: HARDENING 🛡️      — Cost optimization, safety, rate limiting, compliance.
Phase 8: INTEGRATION 🔌    — Triggers, deployment, monitoring, observability.
Phase 9: TESTING & AUDIT ✅ — DNA scorecard, golden path tests, edge cases.
Post-Launch: CONTINUOUS IMPROVEMENT 🔄 — Monitor, sample, fix, A/B test, repeat.
```

Every phase ends with a **user checkpoint** — the AI doesn't proceed until the human confirms.

## The DNA Scorecard

Audit any agent against all 24 principles:

```
OVERALL DNA SCORE    [?/240]
DNA GRADE            [?]

A (216+) = Production DNA
B (180-215) = Solid
C (144-179) = Needs work
D (<144) = Major gaps
```

## File Structure

```
agent-dna/
├── SKILL.md                              ← Main skill (start here)
└── references/
    ├── 2026-evolution.md                 ← What changed since 2025 (READ FIRST)
    ├── 12-factor-deep-dive.md            ← Deep dive on each factor
    ├── beyond-12-factor.md               ← D1-D12 extensions with code examples
    ├── decision-tree.md                  ← Should you build an agent?
    ├── phase-checklist.md                ← Detailed checklist per phase
    ├── prompt-testing-protocol.md        ← How to test prompts properly
    └── agent-templates.md                ← 5 ready-to-adapt implementation templates
```

## Research Sources

Built from research across:

- **[12-Factor Agents](https://github.com/humanlayer/12-factor-agents)** — The foundation (HumanLayer, 2025)
- **[Anthropic](https://www.anthropic.com/engineering/building-effective-agents)** — Building Effective Agents + Context Engineering guide
- **[LangChain](https://www.langchain.com/state-of-agent-engineering)** — State of Agent Engineering 2026 (1,300+ respondents)
- **[Manus](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)** — Context Engineering lessons (KV-cache, file-as-context)
- **[Confident AI](https://www.confident-ai.com/blog/definitive-ai-agent-evaluation-guide)** — Agent Evaluation guide (7 failure modes)
- **OWASP** — LLM Top 10 (prompt injection as #1 risk)
- **MorphLLM** — AI Agent Frameworks 2026 (8 SDKs compared)
- **GuruSup** — Agent Orchestration Patterns
- **Boomi** — MCP vs ACP vs A2A protocol comparison

## Usage

### As an OpenClaw Skill

Place the `agent-dna/` folder in your OpenClaw skills directory. The skill auto-activates when you ask to build any agent.

### As a Standalone Guide

Read `SKILL.md` for the full methodology. Start with `references/2026-evolution.md` for modern context, then follow the 9 phases.

### Quick Mode (Simple Agents)

For 1-3 tool agents, use the condensed 4-step flow described in SKILL.md. Full phases are overkill for simple scripts.

## Test Results

Tested by building a customer support agent through all 9 phases:
- **DNA Score:** 209/240 (Grade A-)
- **Test Report Rating:** 8.5/10
- **Verdict:** "The difference between building with Agent-DNA and without is night and day."

## Contributing

This is a living document. The agent landscape evolves fast. Contributions welcome:

- Found a new pattern? Open a PR.
- Principle outdated? Open an issue.
- Built something cool with Agent-DNA? Share it!

## License

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) — Share and adapt freely, with attribution.

---

*Built by [Sujal Manpara](https://github.com/sujalmanpara) with ❤️ and way too much research.*
