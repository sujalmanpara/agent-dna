# Agent Implementation Templates

Ready-to-adapt templates for common agent types. Copy, modify, ship.

---

## Template 1: Customer Support Agent

**Architecture:** Router + Specialists (Anthropic-recommended)
**Model routing:** Haiku for classification, Sonnet for reasoning

```python
# Router classifies intent → routes to specialist
SPECIALISTS = {
    "billing": BillingAgent(model="sonnet", tools=[
        "lookup_subscription", "check_invoice", "request_refund_approval"
    ]),
    "technical": TechAgent(model="sonnet", tools=[
        "search_docs", "check_status", "create_ticket"
    ]),
    "general": GeneralAgent(model="haiku", tools=[
        "search_faq", "escalate_to_human"
    ])
}

async def handle(message, customer_id):
    intent = await classify(message, model="haiku")  # Cheap classification
    specialist = SPECIALISTS.get(intent, SPECIALISTS["general"])
    return await specialist.run(message, customer_id)
```

**Key patterns:**
- Human approval on financial actions (Factor 7)
- Fallback to escalation on low confidence
- 3-retry error handling → escalate (Factor 9)
- Cost: ~$0.02-0.05 per conversation

---

## Template 2: Research Agent

**Architecture:** Single agent with search → analyze → synthesize loop
**Model routing:** Sonnet for search queries, Opus for synthesis

```python
TOOLS = [
    "web_search",        # Search multiple sources
    "fetch_page",        # Read a specific URL
    "extract_data",      # Pull structured data from text
    "save_finding",      # Store a finding to memory
    "synthesize_report", # Compile findings into report
]

async def research(query, max_sources=10):
    findings = []
    sources_checked = 0

    while sources_checked < max_sources:
        # Search
        results = await web_search(query, model="sonnet")

        # Analyze each result
        for url in results:
            page = await fetch_page(url)
            data = await extract_data(page, query, model="sonnet")
            if data.relevant:
                findings.append(data)
            sources_checked += 1

        # Check if we have enough
        if len(findings) >= 5:
            break

    # Synthesize with expensive model
    report = await synthesize(findings, model="opus")
    return report
```

**Key patterns:**
- Source limit prevents infinite searching
- Save findings incrementally (resumable)
- Cheap model for search/extract, expensive for final synthesis
- Cost: ~$0.10-0.50 per research task

---

## Template 3: Automation Agent

**Architecture:** Event-driven, single-purpose, mostly deterministic
**Model routing:** Haiku for decisions, code for execution

```python
# Triggered by webhook/cron/event
async def handle_event(event):
    # Classify what to do (cheap model)
    action = await classify_action(event, model="haiku")

    # Execute deterministically (no LLM needed)
    if action.intent == "process_order":
        validate_order(event.data)          # Deterministic
        result = create_order(event.data)   # Deterministic
        notify_customer(result)             # Deterministic

    elif action.intent == "alert":
        severity = assess_severity(event)   # Deterministic
        if severity == "high":
            page_oncall(event)
        else:
            log_alert(event)

    elif action.intent == "needs_review":
        await request_human_review(event)   # Pause + wait

    log_action(event, action, result)       # Always log
```

**Key patterns:**
- LLM only for classification/decision (D8)
- All execution is deterministic code
- Human review for edge cases
- Event-driven, stateless
- Cost: ~$0.001-0.005 per event

---

## Template 4: Data Processing Agent

**Architecture:** Pipeline — extract → transform → validate → load
**Model routing:** Sonnet for extraction, deterministic for the rest

```python
async def process_document(document):
    # Phase 1: Extract (LLM needed)
    extracted = await extract_fields(document, model="sonnet",
        schema={"name": str, "date": str, "amount": float, "items": list})

    # Phase 2: Transform (deterministic)
    normalized = normalize_dates(extracted)
    normalized = normalize_currency(normalized)

    # Phase 3: Validate (deterministic + LLM for edge cases)
    errors = validate_schema(normalized)
    if errors:
        # Try LLM fix for ambiguous fields
        fixed = await fix_fields(normalized, errors, model="haiku")
        errors = validate_schema(fixed)
        if errors:
            return {"status": "failed", "errors": errors}
        normalized = fixed

    # Phase 4: Load (deterministic)
    result = await save_to_database(normalized)
    return {"status": "success", "record_id": result.id}
```

**Key patterns:**
- LLM only in extraction phase (the hard part)
- Everything else is deterministic
- Validation catches LLM mistakes before saving
- LLM retry on validation failures
- Cost: ~$0.01-0.03 per document

---

## Template 5: Multi-Agent Orchestrator

**Architecture:** Orchestrator-Worker with handoffs
**Model routing:** Opus for orchestrator, Sonnet for workers

```python
class Orchestrator:
    def __init__(self):
        self.workers = {
            "coder": CoderAgent(model="sonnet"),
            "reviewer": ReviewerAgent(model="sonnet"),
            "tester": TesterAgent(model="haiku"),
        }

    async def run(self, task):
        # Plan (expensive model for complex reasoning)
        plan = await self.plan(task, model="opus")

        for step in plan.steps:
            worker = self.workers[step.agent]
            result = await worker.execute(step.task)

            if result.needs_review:
                review = await self.workers["reviewer"].review(result)
                if not review.approved:
                    result = await worker.fix(review.feedback)

            plan.update(step, result)

        return plan.synthesize()
```

**Key patterns:**
- Orchestrator plans, workers execute
- Review loop for quality
- Workers don't talk to each other (orchestrator mediates)
- Cost: varies widely ($0.50-5.00 for complex tasks)

---

## Choosing a Template

```
What kind of agent?
├── Handles user conversations? → Template 1 (Support) or Template 2 (Research)
├── Processes events/data automatically? → Template 3 (Automation) or Template 4 (Data)
├── Coordinates multiple sub-tasks? → Template 5 (Multi-Agent)
└── Simple single-purpose? → Don't need a template — just a function + LLM call
```
