# Agent-DNA Phase Checklist

Detailed checklist for each build phase. Follow in order. Skip nothing.

---

## Phase 1: DISCOVERY 🔍

**Objective:** Understand the problem deeply before writing any code.

### Key Questions
- What problem does this agent solve?
- Who is the user? How technical are they?
- What triggers the agent? (user message, webhook, cron, event)
- What are the success criteria? How do you know it worked?
- What's the worst thing this agent could do? (defines safety level)
- Does an agent already exist that solves this? (avoid reinventing)

### Checklist
- [ ] Problem statement written in one clear sentence
- [ ] User persona defined (who uses this, how)
- [ ] Trigger events listed (what starts the agent)
- [ ] Success criteria defined (measurable outcomes)
- [ ] Failure modes identified (what can go wrong)
- [ ] Scope boundaries set (what agent WILL and WON'T do)
- [ ] Similar agents/tools researched (GitHub, X, Reddit, blogs)
- [ ] Competitive landscape understood (what exists, what gaps remain)

### Research Directive
Search for:
- GitHub repos doing something similar (check stars, issues, approach)
- X/Twitter discussions about this type of agent
- Reddit threads about challenges people faced
- Blog posts / case studies about similar systems
- Official provider guides (Anthropic, OpenAI) for relevant patterns

### Validation Criteria
Phase is done when you can answer: "What does this agent do, for whom, triggered by what, and how do we know it succeeded?"

### User Checkpoint Prompt
> "Here's what I understand about what we're building: [summary]. Does this match your vision? Anything to add, remove, or change before we design the architecture?"

---

## Phase 2: ARCHITECTURE 🏗️

**Objective:** Design the agent's skeleton — tools, context, composition, models.

### Key Questions
- Should this be an agent at all? (see decision-tree.md)
- Single agent or multi-agent? If multi, what pattern?
- What tools does the agent need? What data sources?
- What model tier for each component? (cheap vs expensive)
- What safety level is required? (see decision-tree.md)
- How does context flow? What goes in, what stays out?

### Checklist
- [ ] Decision tree completed (should this be an agent?)
- [ ] Architecture pattern chosen (single / pipeline / parallel / orchestrator / swarm)
- [ ] Tool schemas defined (JSON schemas for every tool)
- [ ] Model tier assigned per component (haiku/sonnet/opus equivalent)
- [ ] Context strategy planned (what data enters context, how to summarize)
- [ ] Safety level determined (low / medium / high / critical)
- [ ] External dependencies listed (APIs, databases, services)
- [ ] Latency budget defined (max time per step, max total time)
- [ ] Cost budget defined (max cost per run)
- [ ] Architecture diagram drawn (even if simple)

### Research Directive
Search for:
- Architecture patterns used by similar agents (Anthropic's patterns: chaining, routing, parallel, orchestrator-worker, evaluator-optimizer)
- Model routing strategies (which model for which task)
- Context management techniques (from Manus blog, RAG patterns)
- Best practices for this specific agent type

### Validation Criteria
Phase is done when: you have a clear diagram of how data flows, what tools exist, what models are used where, and what the safety boundaries are.

### User Checkpoint Prompt
> "Here's the architecture I'm proposing: [diagram/summary]. The agent will use [N tools], running on [model], with [safety level] safety. Does this structure make sense? Any concerns?"

---

## Phase 3: PROMPT ENGINEERING ✍️

**Objective:** Write, test, and version every prompt before wiring anything together.

### Key Questions
- What is the system prompt? (agent's identity, rules, boundaries)
- What are the tool descriptions? (clear enough for the LLM to use correctly)
- What's the error recovery prompt? (what to say when things fail)
- How should the agent ask for human help? (tone, format)
- What output format is expected? (JSON schema, natural language)

### Checklist
- [ ] System prompt written (clear role, rules, boundaries)
- [ ] Tool descriptions written (every tool has a clear description with parameter types)
- [ ] Output schema defined (JSON structure for tool calls)
- [ ] Error recovery prompt written (what the agent sees when a tool fails)
- [ ] Human escalation prompt written (how to ask for help)
- [ ] Edge case prompts prepared (empty input, ambiguous input, out-of-scope)
- [ ] Prompts tested in isolation (sent raw to LLM, outputs verified)
- [ ] Prompt versioning set up (prompts tracked like code)
- [ ] Context template designed (how prompt + data + history combine)

### Research Directive
Search for:
- Latest prompting techniques for this type of task
- Anthropic/OpenAI official prompting guides
- Examples of system prompts for similar agents
- Structured output best practices (JSON mode vs function calling vs constrained generation)

### Validation Criteria
Phase is done when: every prompt, tested independently against the LLM, produces valid structured output that matches your schema.

### User Checkpoint Prompt
> "Here are the prompts I've written for the agent. The system prompt defines [identity/rules], and there are [N] tool descriptions. Do these capture what you want the agent to do and how it should behave?"

---

## Phase 4: STATE & DATA 💾

**Objective:** Design how the agent remembers, persists, and recovers.

### Key Questions
- Where does state live? (database, file system, in-memory)
- What's the event schema? (what gets logged, in what format)
- Can the agent resume after a crash? (state persistence)
- What data is sensitive? (needs separate handling)
- How long is state kept? (TTL, cleanup)

### Checklist
- [ ] Event schema defined (every action type has a schema)
- [ ] State storage chosen (DB, file, memory — based on durability needs)
- [ ] Event log is append-only (no mutations of past events)
- [ ] Pause/resume points identified (where can the agent stop and restart)
- [ ] State serialization is deterministic (consistent JSON key ordering)
- [ ] Sensitive data handled separately (secrets not in event log)
- [ ] State can be replayed (feed events → reconstruct state)
- [ ] Cleanup/TTL policy defined (how long to keep state)
- [ ] State size bounded (prevent unbounded growth)

### Research Directive
Search for:
- Event sourcing patterns for AI agents
- State management in long-running workflows
- Database choices for agent state (PostgreSQL, SQLite, Redis)

### Validation Criteria
Phase is done when: you can serialize the agent's state, kill the process, deserialize, and resume from exactly where it left off.

### User Checkpoint Prompt
> "The agent will store its state in [storage]. Events are append-only and replayable. The agent can pause at [points] and resume later. Does the data model cover all your use cases?"

---

## Phase 5: CONTROL FLOW 🔀

**Objective:** Map every decision point, every branch, every edge case.

### Key Questions
- What happens after each tool call? (continue, pause, done)
- Which actions need human approval? (define the line)
- What's the retry strategy? (max attempts, backoff)
- What's the escalation path? (agent stuck → ?)
- What's the "done" condition? (how does the agent know to stop)
- What's the timeout? (max time / max steps before forced stop)

### Checklist
- [ ] Every tool call type mapped to a handler (continue / pause / done)
- [ ] Human approval points defined (which actions, what threshold)
- [ ] Retry strategy defined (max 3 retries per tool, exponential backoff)
- [ ] Escalation path defined (3 failures → human escalation)
- [ ] Done condition defined (explicit check, not just "LLM says done")
- [ ] Timeout/circuit breaker defined (max N steps, max M seconds)
- [ ] Cost ceiling enforced (stop if cost exceeds budget)
- [ ] Infinite loop prevention (detect repeated identical tool calls)
- [ ] Unknown tool call handling (what if LLM outputs something unexpected)
- [ ] Graceful degradation plan (if one feature breaks, others keep working)

### Research Directive
Search for:
- Control flow patterns in production agents
- Circuit breaker patterns for LLM systems
- Human-in-the-loop workflow designs

### Validation Criteria
Phase is done when: you can trace through EVERY possible path the agent might take, including error paths, and know exactly what happens.

### User Checkpoint Prompt
> "Here's the full flow map. Human approval is required for [actions]. The agent retries up to 3 times, then escalates. Max [N] steps per run. Are there any scenarios I'm missing?"

---

## Phase 6: IMPLEMENTATION 🛠️

**Objective:** Build it. Follow all previous phases.

### Checklist
- [ ] Tool implementations written (deterministic code for each tool)
- [ ] Prompts wired into agent loop
- [ ] State management implemented
- [ ] Control flow logic implemented (the if/else tree from Phase 5)
- [ ] LLM used ONLY where intelligence needed (plain code elsewhere)
- [ ] API-first approach followed (no scraping when API exists)
- [ ] Caching layer added (check cache before API calls)
- [ ] Input validation on all external inputs
- [ ] Output validation on all LLM outputs
- [ ] Error handling with context feedback (errors → back to LLM)
- [ ] Logging added (every decision logged with structured data)
- [ ] Code reviewed against Phases 1-5 docs (does implementation match design?)

### Research Directive
Search for:
- Implementation examples for this specific agent type
- Best libraries/tools for the chosen language
- Known pitfalls with the chosen model's tool calling

### Validation Criteria
Phase is done when: the agent runs end-to-end on the happy path, produces correct output, and the code matches the architecture from Phase 2.

### User Checkpoint Prompt
> "The agent is built and running. Here's a demo of it handling [scenario]. Does it behave as expected? What needs adjustment?"

---

## Phase 7: HARDENING 🛡️

**Objective:** Make it production-ready. Demo-quality is not production-quality.

### Checklist
- [ ] Model routing implemented (cheap model for easy, expensive for hard)
- [ ] Token budget per run enforced
- [ ] Prompt injection defenses added (input screening + output validation)
- [ ] Rate limiting implemented (per user, per session, per API)
- [ ] Fallback chains implemented (primary → secondary → tertiary source)
- [ ] Timeouts on ALL external calls (no unbounded waits)
- [ ] Graceful degradation verified (break one thing, rest keeps working)
- [ ] Input sanitization on user-provided content
- [ ] Output bounds checking (amounts, lengths, counts)
- [ ] Audit log captures all actions with timestamps
- [ ] Least-privilege access (agent can only access what it needs)
- [ ] Sensitive operations require confirmation
- [ ] KV-cache optimization (stable prefix, append-only, deterministic serialization)
- [ ] Context compaction strategy (summarize old context, don't just truncate)

### Research Directive
Search for:
- Prompt injection attack patterns and defenses
- Cost optimization techniques for this model
- Production hardening checklists for LLM systems
- Rate limiting best practices for API-heavy agents

### Validation Criteria
Phase is done when: the agent handles adversarial inputs gracefully, stays within cost budget, and degrades gracefully under failure.

### User Checkpoint Prompt
> "Hardening complete. Here's the security/reliability report. The agent is defended against [threats], costs max $[X] per run, and degrades gracefully. Any additional safety concerns for your use case?"

---

## Phase 8: INTEGRATION 🔌

**Objective:** Connect the agent to the real world and make it triggerable.

### Checklist
- [ ] API endpoint(s) created (REST/GraphQL/webhook)
- [ ] Chat interface connected (if applicable)
- [ ] Cron/schedule triggers set up (if applicable)
- [ ] Webhook handlers implemented (for async resume)
- [ ] Notification channels connected (how agent reports results)
- [ ] Monitoring dashboard set up (or at minimum, structured logs)
- [ ] Health check endpoint added
- [ ] Deployment pipeline configured (how to update the agent)
- [ ] Environment variables externalized (no hardcoded secrets)
- [ ] Documentation written (how to trigger, what to expect, how to monitor)

### Research Directive
Search for:
- Deployment patterns for AI agents (serverless vs. long-running)
- Monitoring/observability tools for LLM systems (Langfuse, LangSmith, etc.)
- Best practices for webhook-based agent resume

### Validation Criteria
Phase is done when: the agent can be triggered from at least 2 different channels, results are observable, and there's a way to monitor health.

### User Checkpoint Prompt
> "The agent is deployed and connectable via [channels]. Monitoring is set up at [location]. Want to run an end-to-end test from trigger to result?"

---

## Phase 9: TESTING & AUDIT ✅

**Objective:** Score the agent against ALL DNA principles. Identify gaps. Celebrate or fix.

### Checklist
- [ ] DNA Scorecard completed (all 20 factors scored)
- [ ] Golden path tests passing (happy path end-to-end)
- [ ] Edge case tests passing (empty input, huge input, malformed, timeout)
- [ ] Adversarial tests passing (prompt injection attempts)
- [ ] Consistency test run (same input N times → consistent results)
- [ ] Cost audit completed (actual cost vs budget)
- [ ] Latency audit completed (actual time vs target)
- [ ] Security audit completed (least privilege, injection defense, audit trail)
- [ ] Known limitations documented
- [ ] Improvement backlog created (what to fix next)

### Research Directive
Search for:
- Known issues with similar agents in production
- Edge cases others have encountered
- Evaluation frameworks and benchmarks for this agent type

### Validation Criteria
Phase is done when: DNA score ≥ 150/200 (Grade B or higher), all golden path tests pass, and known limitations are documented.

### User Checkpoint Prompt
> "Audit complete. DNA Score: [X/200] (Grade [X]). Here's the scorecard: [summary]. Top strengths: [list]. Areas to improve: [list]. Ready to ship, or want to iterate on specific areas?"
