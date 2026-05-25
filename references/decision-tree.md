# Agent-DNA Decision Tree

Use this BEFORE building. Answer these questions to determine what to build and how.

---

## Decision 1: Should This Be an Agent At All?

```
Does the task require...
├── Multi-step reasoning with branching decisions?
│   └── YES → Agent is appropriate
├── Processing ambiguous natural language input?
│   └── YES → Agent (or at least LLM-augmented code)
├── Adapting to unexpected situations at runtime?
│   └── YES → Agent is appropriate
├── Simple CRUD operations with known inputs?
│   └── NO AGENT — just write normal code
├── Fixed sequence of steps, no branching?
│   └── NO AGENT — use a pipeline/workflow (Airflow, cron, etc.)
├── One-shot text transformation (summarize, translate)?
│   └── NO AGENT — single LLM call is enough
└── Unsure?
    └── Start with the simplest approach. Add agentic behavior only when needed.
```

**Rule of thumb:** If you can draw a flowchart with no question marks, you don't need an agent. You need software.

---

## Decision 2: What Type of Agent?

| Type | When to Use | Example |
|------|-------------|---------|
| **Research Agent** | Gather, analyze, and synthesize information | "Find the best CRM tools and compare them" |
| **Automation Agent** | Perform background tasks triggered by events | "When a new order comes in, validate and process it" |
| **Customer-Facing Agent** | Interact with end users in real-time | "Answer support questions, handle refunds" |
| **Data Processing Agent** | Transform, enrich, or analyze data pipelines | "Clean this CSV, enrich with API data, output report" |
| **Multi-Agent System** | Complex tasks requiring multiple specialists | "Plan, build, test, and deploy a feature" |
| **Monitoring Agent** | Watch for conditions and react | "Alert me when the API error rate exceeds 5%" |

---

## Decision 3: What Architecture?

```
How many distinct responsibilities?
├── 1 responsibility, 3-10 steps
│   └── SINGLE AGENT
├── 1 responsibility, but needs different approaches tried
│   └── SINGLE AGENT with fallback chain
├── 2-3 responsibilities, sequential
│   └── PIPELINE — Agent A output feeds Agent B
├── 2-3 responsibilities, independent
│   └── PARALLEL — Agents run simultaneously, results merged
├── 4+ responsibilities, complex dependencies
│   └── ORCHESTRATED SWARM — coordinator + specialists
└── User interaction required at multiple points?
    └── Add HUMAN-IN-THE-LOOP to any pattern above
```

### Architecture Patterns (from Anthropic's guide)

| Pattern | Description | When to Use |
|---------|-------------|-------------|
| **Prompt Chaining** | Sequential steps, each LLM call processes previous output | Task decomposes into fixed subtasks |
| **Routing** | Classify input, direct to specialized handler | Distinct categories needing different treatment |
| **Parallelization** | Run subtasks simultaneously, aggregate results | Independent subtasks or need for diverse perspectives |
| **Orchestrator-Worker** | Central LLM delegates to specialized workers | Complex tasks where subtasks aren't predictable |
| **Evaluator-Optimizer** | One LLM generates, another evaluates and iterates | Output has clear quality criteria |

---

## Decision 4: What Model Tier?

| Task Complexity | Recommended Model | Cost | Examples |
|----------------|-------------------|------|----------|
| **Low** | Haiku / GPT-4o-mini | $0.001/call | Classification, extraction, formatting |
| **Medium** | Sonnet / GPT-4o | $0.01/call | Reasoning, code generation, analysis |
| **High** | Opus / o1 / Deep thinking | $0.10/call | Architecture, complex planning, novel problem-solving |

**Model routing strategy:**
```
For each agent step, determine complexity:
├── Is it classification or extraction? → CHEAP model
├── Is it code writing or multi-step reasoning? → MEDIUM model
├── Is it architecture or complex decision-making? → EXPENSIVE model
└── Is it math, formatting, or lookup? → NO MODEL — use code
```

---

## Decision 5: What Safety Level?

```
What can this agent DO?
├── Read-only operations (search, analyze, summarize)
│   └── SAFETY: LOW
│       • Output validation
│       • Rate limiting
│
├── Internal writes (create issues, update DB, send internal messages)
│   └── SAFETY: MEDIUM
│       • Output validation + schema checking
│       • Rate limiting
│       • Audit logging
│       • Undo capability
│
├── External actions (send emails, post to social, API calls to third parties)
│   └── SAFETY: HIGH
│       • All of MEDIUM plus:
│       • Human approval for first N actions
│       • Content review before sending
│       • Blocklist for sensitive operations
│
├── Financial actions (payments, refunds, transfers)
│   └── SAFETY: CRITICAL
│       • All of HIGH plus:
│       • Human approval for EVERY action
│       • Amount limits and velocity checks
│       • Dual confirmation for large amounts
│       • Full audit trail with timestamps
│
└── Destructive actions (delete data, revoke access, terminate services)
    └── SAFETY: MAXIMUM
        • Human approval required, no exceptions
        • Reversibility check before execution
        • Cooling period before irreversible actions
        • Separate confirmation channel
```

---

## Quick Decision Matrix

Answer these 5 questions, get your build plan:

| Question | Your Answer | Determines |
|----------|-------------|------------|
| What problem does this solve? | _______________ | Scope |
| Who triggers it and how? | _______________ | Architecture |
| What's the worst thing it could do? | _______________ | Safety level |
| How many distinct tasks does it handle? | _______________ | Single vs multi-agent |
| What does success look like? | _______________ | Done condition |
