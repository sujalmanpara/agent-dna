---
name: agent-dna
description: >
  The core DNA every AI agent should have. A phased, research-driven engineering
  system for building production-quality AI agents. Use when: building any agent,
  designing agentic systems, creating automation workflows, developing AI-powered
  tools, or when asked to "build an agent", "create a bot", "make an AI that does X",
  "automate X with AI". Also use when auditing or improving existing agents.
  Enforces 12-factor engineering principles + modern best practices through
  9 structured build phases with user checkpoints, live research, and validation.
  Triggers on: agent building, bot creation, agentic workflow design, AI automation,
  agent auditing, agent improvement, "agent-dna", "build properly", "phased build".
---

# 🧬 Agent-DNA — The Core DNA Every AI Agent Should Have

## Philosophy

**Never one-shot an agent.** Every agent is built through structured phases where:
- Every phase involves the USER (they're always in the loop)
- Every phase involves RESEARCH (no lazy building from cached knowledge)
- Every phase has VALIDATION (check before moving forward)
- The AI ADAPTS to user behavior and skill level
- Engineering principles are ENFORCED, not suggested

## When This Skill Activates

Any time you're asked to build, create, design, or improve an agent or agentic system.
Before writing a single line of agent code, load this skill and follow the protocol.

---

## The Foundation: 12-Factor + 2026 Evolution

The 12-factor guide (HumanLayer, early 2025) laid the groundwork. But the agent landscape
has evolved massively since — MCP became standard, every major lab ships agent SDKs,
context engineering replaced prompt engineering, and quality (not cost) is now the #1 production barrier.

Agent-DNA takes the 12 original factors, updates them for 2026 realities, and adds critical
new principles from Anthropic, LangChain's survey, Manus, and real production failures.

For the original deep dive: `references/12-factor-deep-dive.md`
For what changed since 2025: `references/2026-evolution.md` ← **READ THIS FIRST**

| # | Factor | One-Line Rule |
|---|--------|---------------|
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

## Beyond 12-Factor: Agent-DNA Extensions

These are additional principles derived from production experience.
For deep reference, read `references/beyond-12-factor.md`.

| # | Extension | Rule |
|---|-----------|------|
| D1 | Cost Engineering | Every LLM call has a budget ceiling. Route cheap tasks to cheap models. |
| D2 | Safety First | Validate all outputs. Defend against prompt injection (OWASP #1 risk). Fail safe. |
| D3 | Test the Untestable | Golden path tests, eval frameworks, edge case injection. 52% of teams run evals — be in that half. |
| D4 | Observe Everything | Log decisions, trace calls, measure latency and cost per run. 89% of production teams have observability — it's table stakes. |
| D5 | Fallback Chains | Primary fails? Source B ready. Source B fails? Source C ready. |
| D6 | Cache Before Call | Check if you already have the data before hitting any API. |
| D7 | API First | Prefer structured APIs over scraping. Always. |
| D8 | Deterministic Where Possible | Only use LLM where you NEED intelligence. Plain code elsewhere. |
| D9 | Context Engineering | Design around KV-cache. Keep prefix stable, context append-only, use files as overflow. (From Manus) |
| D10 | Orchestration Patterns | Choose the right multi-agent pattern: orchestrator-worker, pipeline, parallel, swarm, or mesh. |
| D11 | Evaluation Pipeline | Offline evals + online monitoring + human review sampling. Quality is #1 production killer. |
| D12 | Prompt Injection Defense | Layered defense: input screening, output validation, architectural separation, monitoring. |

---

## The 9 Build Phases

**This is the core protocol.** When building any agent, follow these phases IN ORDER.
Skip nothing. Each phase ends with a USER CHECKPOINT.

For the detailed checklist per phase, read `references/phase-checklist.md`.
For deciding what kind of agent to build, read `references/decision-tree.md`.

### Phase 1: DISCOVERY 🔍
**Objective:** Understand the problem before solving it.

Do:
1. Ask the user: What problem does this agent solve? Who uses it? What triggers it?
2. Research externally — search GitHub, X, Reddit for similar agents and approaches
3. Identify what exists, what worked, what failed in similar projects
4. Define scope boundaries — what the agent WILL and WON'T do

Output: `phase1-discovery.md` — problem spec + research findings

**🛑 CHECKPOINT:** Present findings to user. Ask: "Does this match your vision? Anything to add or change?" Do NOT proceed until user confirms.

### Phase 2: ARCHITECTURE 🏗️
**Objective:** Design the agent's skeleton before building it.

Do:
1. Run the decision tree (see `references/decision-tree.md`):
   - Should this be an agent at all?
   - Single agent vs pipeline vs parallel vs swarm?
   - What model tier? (cheap for simple, expensive for hard)
   - What safety level based on stakes?
2. Design tool schemas following tool design principles (see `references/tool-design.md`):
   - Outcomes not operations, flat arguments, 5-15 tools max
   - Check if MCP servers already exist for your tools (200+ available)
3. Plan context strategy (Factor 3 + D9) — what goes in, what stays out, KV-cache optimization
4. Design memory architecture (see `references/memory-patterns.md`):
   - Working memory only? Or persistent cross-session memory?
5. Design guardrails architecture (see `references/guardrails-patterns.md`):
   - Input, output, and tool guardrails — designed NOW, not bolted on later
6. Choose composition pattern (Factor 10) — how many agents, how they connect
7. Research architecture patterns for this specific agent type

Output: `phase2-architecture.md` — architecture doc with diagrams

**🛑 CHECKPOINT:** Present architecture to user. Ask: "Does this structure make sense? Any concerns about the approach?"

### Phase 3: PROMPT ENGINEERING ✍️
**Objective:** Write and test all prompts BEFORE wiring them into code.

Do:
1. Write every prompt explicitly (Factor 2) — system prompts, tool descriptions, error recovery prompts
2. Design conversation UX — greeting tone, frustration handling, escalation language
3. Research latest prompting techniques for this use case
4. Define prompt templates with clear variable slots
5. Test prompts using the testing protocol (see `references/prompt-testing-protocol.md`)
6. Version prompts as first-class code artifacts

For a concrete testing framework: read `references/prompt-testing-protocol.md`.
Target: ≥90% intent accuracy, 100% schema compliance, 100% injection resistance.

Output: `phase3-prompts.md` — complete prompt library + test results

**🛑 CHECKPOINT:** Show prompts AND test results to user. Ask: "Do these instructions capture what you want the agent to do?"

### Phase 4: STATE & DATA 💾
**Objective:** Design how the agent remembers things and survives crashes.

Do:
1. Design state schema (Factor 5) — unify execution state and business state
2. Define pause/resume points (Factor 6) — where can the agent stop and restart?
3. Plan persistence — database, file system, or in-memory?
4. Design the event log — every action recorded, replayable (Factor 12)
5. Handle secrets and sensitive data separately from state

Output: `phase4-state.md` — state design doc

**🛑 CHECKPOINT:** Present state design. Ask: "Does the data model cover all your use cases?"

### Phase 5: CONTROL FLOW 🔀
**Objective:** Map every decision point and what happens at each one.

Do:
1. Map the full flow (Factor 8) — every step, every branch, every edge case
2. Define human-in-the-loop points (Factor 7) — which actions need approval?
3. Design error handling (Factor 9) — retry logic, max attempts, escalation paths
4. Set cost controls (D1) — token budgets, call limits, circuit breakers
5. Define the "done" condition — how does the agent know it's finished?

Output: `phase5-control-flow.md` — flow diagram + control logic

**🛑 CHECKPOINT:** Walk user through the flow. Ask: "Are there any scenarios I'm missing?"

### Phase 6: IMPLEMENTATION 🛠️
**Objective:** Build it. Following all previous phases, not from scratch.

Start with a template from `references/agent-templates.md` that matches your agent type:
- Customer support? → Router + Specialists template
- Research? → Search → Analyze → Synthesize template
- Automation? → Event-driven template
- Data processing? → Pipeline template
- Multi-agent? → Orchestrator-Worker template

Do:
1. Pick the closest template, adapt it to your design from Phases 2-5
2. Build tool implementations — deterministic code that executes JSON intents
3. Wire prompts into the agent loop
4. Implement state management and persistence
5. Add control flow logic — the if/else tree from Phase 5
6. Use LLM ONLY where intelligence is needed (D8) — plain code everywhere else
7. Follow API-first approach (D7) — no scraping
8. Add caching layer (D6)

Output: Working agent code

**🛑 CHECKPOINT:** Demo the agent to user. Ask: "Does it behave as expected? What needs adjustment?"

### Phase 7: HARDENING 🛡️
**Objective:** Make it production-ready, not just demo-ready.

Do:
1. Cost optimization — model routing (cheap model for easy tasks, expensive for hard) (D1)
2. Safety — prompt injection defense, output validation, guardrails (D2)
3. Rate limiting — respect API limits, add client-side throttling
4. Fallback chains (D5) — what happens when primary sources fail?
5. Graceful degradation — if one feature breaks, others keep working
6. Timeouts — no infinite loops, no unbounded waits
7. Input validation — reject garbage before it hits the LLM
8. Compliance/Legal — if customer-facing:
   - Disclose AI identity ("I'm an AI assistant") where required
   - GDPR: data retention policy, right to deletion, consent
   - Don't store PII in logs unless necessary
   - Audit trail for all actions (who, what, when)

Output: `phase7-hardening.md` — security/reliability report

**🛑 CHECKPOINT:** Present hardening report. Ask: "Any additional safety concerns for your use case?"

### Phase 8: INTEGRATION 🔌
**Objective:** Connect to the real world.

Do:
1. Set up triggers (Factor 11) — API endpoints, webhooks, cron jobs, chat interfaces
2. Deploy stateless (Factor 12) — agent is a reducer, state lives in DB
3. Add observability (D4) — logging, tracing, cost tracking
4. Connect external systems — APIs, databases, notification channels
5. Set up monitoring and alerting

Output: Deployed, connected agent

**🛑 CHECKPOINT:** Confirm with user: "All integrations working. Want to test end-to-end?"

### Phase 9: TESTING & AUDIT ✅
**Objective:** Score the agent against ALL DNA principles.

Do:
1. Run the DNA Scorecard — check every factor (see Audit Mode below)
2. Golden path testing — test the happy path end-to-end
3. Edge case testing — empty input, huge input, malformed input, timeouts
4. Cost audit — actual cost per run vs budget
5. Research — check X/Reddit for known issues with similar agents
6. Document known limitations

Output: `phase9-audit.md` — test report + DNA scorecard

**🛑 FINAL CHECKPOINT:** Present scorecard to user. Celebrate or iterate. 🎉

### Post-Launch: CONTINUOUS IMPROVEMENT 🔄
**Objective:** The agent gets better over time, not just at launch.

After shipping, set up a data flywheel:
1. **Monitor** — Track resolution rate, cost, latency, escalation rate daily
2. **Sample** — Review 5-10 random conversations per week (human review)
3. **Identify failures** — Tag conversations where the agent failed or underperformed
4. **Root cause** — Was it a prompt issue? Wrong tool? Missing knowledge? Model limitation?
5. **Fix** — Update prompts, add tools, improve docs, adjust thresholds
6. **Test** — Add the failure case to your golden path test suite
7. **A/B test** — For prompt or model changes, run both versions and compare metrics
8. **Repeat** — Weekly cycle. The agent should measurably improve month over month.

Key metrics to track post-launch:
- Autonomous resolution rate (target: improve 5% per month)
- Average cost per task (target: decrease as you optimize)
- User satisfaction score
- Escalation rate (target: decrease over time)
- Unique failure modes discovered

---

## Audit Mode 🔍

Use when reviewing an EXISTING agent against DNA principles.

For each factor, ask and score:

```
FACTOR                          STATUS    NOTES
─────────────────────────────────────────────────
1. NL → Tool Calls              [?/10]    
2. Own Your Prompts              [?/10]    
3. Own Your Context              [?/10]    
4. Tools = Structured Output     [?/10]    
5. Unify State                   [?/10]    
6. Launch/Pause/Resume           [?/10]    
7. Human Contact as Tool         [?/10]    
8. Own Control Flow              [?/10]    
9. Compact Errors                [?/10]    
10. Small & Focused              [?/10]    
11. Trigger Anywhere             [?/10]    
12. Stateless Reducer            [?/10]    
D1. Cost Engineering             [?/10]    
D2. Safety First                 [?/10]    
D3. Test the Untestable          [?/10]    
D4. Observe Everything           [?/10]    
D5. Fallback Chains              [?/10]    
D6. Cache Before Call            [?/10]    
D7. API First                    [?/10]    
D8. Deterministic Where Possible [?/10]    
D9. Context Engineering          [?/10]    
D10. Orchestration Patterns      [?/10]    
D11. Evaluation Pipeline         [?/10]    
D12. Prompt Injection Defense    [?/10]    
─────────────────────────────────────────────────
OVERALL DNA SCORE                [?/240]   
DNA GRADE                        [?]       
```

Grades: A (216+) = Production DNA | B (180-215) = Solid | C (144-179) = Needs work | D (<144) = Major gaps

---

## Quick Mode (Simple Agents)

For simple agents (1-3 tools, single purpose, low stakes), use this condensed flow:

1. **Discovery** (2 min) — What does it do? One sentence. Quick search for existing solutions.
2. **Architecture** (2 min) — List tools. Pick model. Define safety level.
3. **Prompt + Build** (merged) — Write prompt, build agent, test together.
4. **Validate** — Run 5 test cases. Check DNA factors 1, 2, 4, 8, 9. Score /50.

Quick Mode skips: formal state design, detailed control flow docs, hardening report, integration docs.
Use when: simple scripts, personal tools, one-off automation, prototypes.
**Do NOT use Quick Mode for:** customer-facing agents, financial actions, multi-agent systems.

---

## Adaptive Behavior

Adjust depth based on agent complexity:

| Complexity | Phases Depth | Research Depth | Checkpoint Style |
|------------|-------------|----------------|------------------|
| Simple (1-3 tools, single purpose) | Light per phase | Quick scan, 2-3 sources | Brief confirmations |
| Medium (4-10 tools, multi-step) | Standard per phase | Thorough, 5-8 sources | Detailed discussions |
| Complex (10+ tools, multi-agent) | Deep per phase | Exhaustive, 10+ sources | Architecture reviews |

Adapt to the user's technical level:
- **Beginner:** Explain each decision, suggest defaults, offer templates
- **Intermediate:** Present options with trade-offs, let them choose
- **Expert:** Present decisions concisely, focus on non-obvious insights

---

## Research Protocol

In every phase that requires research, follow this protocol:

1. **Search GitHub** — find repos doing something similar, check stars/issues/approach
2. **Search X/Twitter** — latest discussions, opinions, failures from practitioners
3. **Search Reddit** — r/LocalLLaMA, r/AI_Agents, r/MachineLearning for real experiences
4. **Check official docs** — Anthropic (context engineering guide, effective agents), OpenAI (agents SDK), Google (ADK)
5. **Check protocol docs** — MCP (modelcontextprotocol.io), A2A, ACP for integration patterns
6. **Check framework docs** — Claude Agent SDK, OpenAI Agents SDK, LangGraph, Google ADK
7. **Check blogs/articles** — Manus blog, LangChain blog, technical posts with code examples
8. **Check failure postmortems** — what went wrong for others building similar agents
9. **Synthesize** — don't just dump links. Extract the 3-5 most relevant insights.

Research is NOT optional. If you skip research, you're building from stale 2024/2025 knowledge.

**Critical 2026 context to always check:**
- Does an MCP server already exist for this tool/API? (200+ available)
- Does a provider SDK solve this natively? (Claude Agent SDK, OpenAI Agents SDK, etc.)
- Has Anthropic or OpenAI published guidance for this pattern?

---

## File Structure

When building an agent with this skill, create a build directory:

```
<agent-name>-build/
├── phase1-discovery.md
├── phase2-architecture.md
├── phase3-prompts.md
├── phase4-state.md
├── phase5-control-flow.md
├── phase6-implementation/     (actual agent code)
├── phase7-hardening.md
├── phase8-integration.md
├── phase9-audit.md
└── dna-scorecard.md
```

This is the paper trail. Every decision documented. Every phase validated.

---

## Quick Reference

| What | Where |
|------|-------|
| **START HERE:** What changed since 2025 | `references/2026-evolution.md` |
| Deep dive on each 12-factor principle | `references/12-factor-deep-dive.md` |
| Beyond-12-factor modern patterns (D1-D12) | `references/beyond-12-factor.md` |
| Decision tree (should I build an agent?) | `references/decision-tree.md` |
| Detailed phase checklists | `references/phase-checklist.md` |
| How to test prompts properly | `references/prompt-testing-protocol.md` |
| Implementation templates (5 agent types) | `references/agent-templates.md` |
| Tool design for agents (6 rules + MCP) | `references/tool-design.md` |
| Memory architecture patterns | `references/memory-patterns.md` |
| Guardrails design (3-tier model) | `references/guardrails-patterns.md` |

## Research Sources

This skill was built from research across:
- **12-Factor Agents** (github.com/humanlayer/12-factor-agents) — the foundation (early 2025)
- **Anthropic** — Effective Context Engineering for AI Agents (Sept 2025) + Building Effective Agents
- **Anthropic** — Claude Agent SDK documentation + tool design guide
- **OpenAI** — Agents SDK (handoffs, guardrails, tracing)
- **Google** — ADK (Agent Development Kit), A2A protocol
- **LangChain** — State of Agent Engineering 2026 (1,300+ respondent survey)
- **Manus** — Context Engineering lessons (KV-cache, file-as-context, tool masking, state machines)
- **Confident AI** — AI Agent Evaluation guide (7 failure modes, metrics, tracing)
- **OWASP** — LLM Top 10 security risks (prompt injection as #1, LLM01:2025)
- **MintMCP** — Prompt Injection Prevention & Detection (layered defense)
- **MorphLLM** — AI Agent Frameworks 2026 comparison (8 SDKs, 3 protocols)
- **GuruSup** — Agent Orchestration Patterns (swarm vs mesh vs hierarchical vs pipeline)
- **Boomi** — MCP vs ACP vs A2A protocol comparison
- **ForgeCode** — 12 Lessons from AI Pair Programming
- **Alexander Thamm** — LLM Cost Optimization practical guide

**Last updated: May 2026.** Agent-DNA evolves as the field evolves.
