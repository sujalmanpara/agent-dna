# 12-Factor Agents — Deep Dive Reference

Source: github.com/humanlayer/12-factor-agents by Dex (HumanLayer)

---

## Factor 1: Natural Language → Tool Calls

**Principle:** The LLM's job is to convert natural language into structured JSON that your deterministic code can execute.

**Why it matters:** This is the fundamental contract between LLM intelligence and software reliability. The LLM handles the ambiguity of human language. Your code handles the precision of API calls. Mixing these responsibilities creates fragile systems.

**Pattern:**
```python
# LLM converts "send $750 to Terri" into:
{
  "intent": "create_payment_link",
  "parameters": {
    "amount": 750,
    "customer": "cust_123",
    "memo": "February AI meetup sponsorship"
  }
}

# Your code executes it:
if next_step.intent == "create_payment_link":
    result = stripe.payment_links.create(next_step.parameters)
```

**Common mistakes:**
- Letting the LLM directly call APIs (no validation layer)
- Not defining clear schemas for each tool
- Mixing tool selection and tool execution in the same LLM call

**Audit question:** Does your agent have a clear boundary between "LLM decides what" and "code decides how"?

---

## Factor 2: Own Your Prompts

**Principle:** Write prompts explicitly as first-class code. Never outsource prompt engineering to a black-box framework.

**Why it matters:** Your prompt IS your product. If a framework hides it behind `Agent(role="...", goal="...")`, you can't debug, test, iterate, or understand what the LLM actually sees. Getting past 80% quality requires full prompt control.

**Pattern:**
```python
# BAD — framework hides the prompt
agent = Agent(role="deployer", goal="deploy safely", tools=[deploy, check])

# GOOD — you write the exact prompt
SYSTEM_PROMPT = """
You are a deployment assistant. Before deploying:
1. Check the environment (staging vs production)
2. Verify the tag exists
3. Request approval for production deployments
4. Deploy to staging first

Output your decision as JSON with intent and parameters.
"""
```

**Common mistakes:**
- Using framework abstractions that hide the actual tokens sent to the model
- Not versioning prompts alongside code
- Not testing prompts independently before wiring them in
- Assuming framework defaults are optimal for your use case

**Audit question:** Can you see, modify, and test every prompt your agent uses without reverse-engineering a framework?

---

## Factor 3: Own Your Context Window

**Principle:** YOU decide what goes into the LLM's input. Curate it carefully — every token costs money, attention, and accuracy.

**Why it matters:** LLMs are stateless functions: input → output. The quality of output is directly proportional to the quality of input. Dumping raw API responses, full conversation histories, or irrelevant data into context wastes tokens and confuses the model.

**Pattern:**
```python
# BAD — dump everything
context = full_conversation_history + raw_api_response + all_tool_results

# GOOD — curate strategically
context = {
    "system": system_prompt,
    "recent_events": last_5_relevant_events,
    "current_task": summarized_task_state,
    "available_tools": tool_schemas
}
```

**Techniques:**
- Summarize long API responses before adding to context
- Use XML/structured tags to organize context sections
- Remove resolved events from context (compact as you go)
- Pre-fetch and inject only the data the LLM needs for the NEXT decision

**Common mistakes:**
- Blindly appending all tool results to conversation history
- Not summarizing or compacting old context
- Using standard chat message format when a custom format would be more token-efficient
- Including irrelevant system info that burns tokens

**Audit question:** For any given LLM call, can you explain why EVERY piece of context is there?

---

## Factor 4: Tools Are Just Structured Outputs

**Principle:** A "tool call" is just the LLM outputting JSON. Your code reads that JSON and decides what to actually do. The LLM never directly executes anything.

**Why it matters:** This reframe gives you total flexibility. The LLM's "tool call" is a recommendation, not an execution. Your code can validate it, modify it, queue it, require approval, or ignore it entirely.

**Pattern:**
```python
class CreateIssue:
    intent: "create_issue"
    title: str
    description: str

class SearchIssues:
    intent: "search_issues"
    query: str

# LLM outputs one of these as JSON
# Your code decides what to do with it
if next_step.intent == "create_issue":
    # Maybe validate first, maybe require approval
    if is_high_priority(next_step):
        await request_approval(next_step)
    else:
        linear.create_issue(next_step)
```

**Common mistakes:**
- Treating tool calls as atomic function invocations (they're not)
- Auto-executing every tool call without validation
- Not separating the schema definition from the execution logic

**Audit question:** Does your agent treat tool outputs as structured data to process, or as functions to blindly execute?

---

## Factor 5: Unify Execution State and Business State

**Principle:** Don't maintain separate systems for "where the agent is" and "what has happened." Store everything together as one event log.

**Why it matters:** Separate state systems create complexity, sync bugs, and debugging nightmares. If all state lives in one event log, you get: one source of truth, trivial serialization, easy debugging, instant recovery from crashes.

**Pattern:**
```python
# Everything is an event in one thread
thread = {
    "events": [
        {"type": "user_message", "data": "Deploy v1.2.3"},
        {"type": "tool_call", "data": {"intent": "list_tags"}},
        {"type": "tool_result", "data": {"tags": ["v1.2.3", "v1.2.2"]}},
        {"type": "tool_call", "data": {"intent": "deploy", "tag": "v1.2.3"}},
        {"type": "waiting_for_approval", "data": {"approver": "admin"}},
        # ^ execution state IS business state
    ]
}
```

**Common mistakes:**
- Storing conversation in one DB and agent "status" in another
- Using framework-specific state stores you can't inspect
- Tracking retry counts, step numbers, etc. separately from the event log

**Audit question:** Can you infer the agent's exact state by reading its event log alone?

---

## Factor 6: Launch/Pause/Resume with Simple APIs

**Principle:** Agents must be able to stop mid-task, persist their state, and resume later when triggered — without losing progress.

**Why it matters:** Real agents don't run in one shot. They wait for human approval, external API callbacks, scheduled events, or long-running computations. If your agent can't survive a server restart mid-task, it's a toy.

**Pattern:**
```python
# Agent pauses when it needs human input
if next_step.intent == "request_approval":
    save_state(thread)
    notify_human(next_step)
    return  # Break the loop

# Later, a webhook resumes it
@app.post("/webhook/approval")
def handle_approval(req):
    thread = load_state(req.thread_id)
    thread.events.append({"type": "approval", "data": req.body})
    continue_agent(thread)  # Resume the loop
```

**Common mistakes:**
- Keeping agent state only in memory (lost on crash)
- Not supporting pause between tool selection and tool execution
- Using `while...sleep` patterns instead of event-driven resume

**Audit question:** Can your agent be killed mid-task and resume exactly where it left off?

---

## Factor 7: Contact Humans with Tool Calls

**Principle:** "Ask a human" should be a first-class tool — just like "search database" or "call API." The agent can pause and wait for human input.

**Why it matters:** Humans in the loop isn't a limitation — it's a feature. For high-stakes actions (refunds, deployments, external communications), human approval transforms an unreliable agent into a trusted system.

**Pattern:**
```python
class RequestHumanInput:
    intent: "request_human_input"
    question: str
    context: str
    urgency: Literal["low", "medium", "high"]
    format: Literal["free_text", "yes_no", "multiple_choice"]

# In the agent loop:
if next_step.intent == "request_human_input":
    save_state(thread)
    await send_to_slack(next_step.question)
    break  # Wait for human response via webhook
```

**Common mistakes:**
- Treating human contact as an error/failure case
- Not providing context with the question (human gets a bare "yes/no?")
- No escalation path when humans don't respond

**Audit question:** Does your agent have a defined tool for asking humans, with proper pause/resume?

---

## Factor 8: Own Your Control Flow

**Principle:** YOU write the if/else logic that decides what happens after each LLM step. Don't delegate control flow to a framework.

**Why it matters:** Different tool calls require different handling. Some should continue the loop (fetch data). Some should break it (wait for approval). Some need rate limiting, caching, or custom logic. Only you know which is which.

**Pattern:**
```python
while True:
    next_step = await determine_next_step(thread)

    if next_step.intent == "fetch_data":
        result = await fetch(next_step)
        thread.events.append(result)
        continue  # Sync — keep looping

    elif next_step.intent == "deploy":
        await request_approval(next_step)
        save_state(thread)
        break  # Async — wait for human

    elif next_step.intent == "done":
        return next_step.result  # Complete

    else:
        handle_unknown(next_step)
```

**Common mistakes:**
- Letting a framework auto-execute every tool call in the same way
- No distinction between sync (continue) and async (break) tool calls
- Not handling unknown/unexpected tool calls

**Audit question:** Do you have explicit code handling each tool call type differently?

---

## Factor 9: Compact Errors into Context Window

**Principle:** When a tool call fails, feed the error back into context so the LLM can self-heal. But limit retries (max 3) and escalate if stuck.

**Why it matters:** LLMs are surprisingly good at reading error messages and adjusting their approach. But without limits, they'll spin in infinite retry loops.

**Pattern:**
```python
consecutive_errors = 0
while True:
    next_step = await determine_next_step(thread)
    try:
        result = await execute(next_step)
        consecutive_errors = 0  # Reset on success
        thread.events.append({"type": "result", "data": result})
    except Exception as e:
        consecutive_errors += 1
        if consecutive_errors < 3:
            thread.events.append({"type": "error", "data": str(e)})
            continue  # Let LLM try again
        else:
            await escalate_to_human(thread, e)
            break  # Give up and ask for help
```

**Common mistakes:**
- Crashing on first error instead of feeding it back
- No retry limit (infinite error loops)
- Not escalating to humans when self-healing fails
- Not formatting errors clearly for the LLM

**Audit question:** Does your agent retry on errors, limit retries, and escalate when stuck?

---

## Factor 10: Small, Focused Agents

**Principle:** Build small agents that do one thing well (3-20 steps max). Compose them together instead of building one mega-agent.

**Why it matters:** As context grows, LLMs lose focus and accuracy. Keeping agents focused on specific domains with manageable context windows = better performance, easier testing, simpler debugging.

**Pattern:**
```
# BAD — one agent does everything
support_agent = Agent(tools=[refund, shipping, billing, tech_support, ...])

# GOOD — small specialists
refund_agent = Agent(tools=[lookup_order, calculate_refund, process_refund])
shipping_agent = Agent(tools=[track_package, update_address, reroute])
router_agent = Agent(tools=[classify_intent, route_to_specialist])
```

**Key insight from the guide:** Even as LLMs get smarter with bigger context windows, the principle holds. You can gradually expand agent scope as models improve, but starting small gives you results TODAY.

**Common mistakes:**
- One agent with 50+ tools
- Context windows growing unbounded over long tasks
- Not defining clear handoff protocols between agents

**Audit question:** Does each agent have a single clear purpose with <20 tools?

---

## Factor 11: Trigger from Anywhere

**Principle:** Enable your agent to be started from any channel — API, Slack, email, webhook, cron, chat — using the same core logic.

**Why it matters:** Agents that only work from a chat UI are limited. Real production agents are triggered by events: a customer email arrives, a cron fires, a webhook hits, a Slack message comes in. Same agent, many entry points.

**Pattern:**
```python
# Core agent logic — channel-agnostic
async def run_agent(trigger_event: Event):
    thread = create_or_load_thread(trigger_event)
    # ... agent loop ...

# Multiple entry points
@app.post("/api/run")         # API trigger
@slack.event("message")       # Slack trigger
@schedule("0 9 * * *")        # Cron trigger
@webhook.handler("email")     # Email trigger
def handle(event):
    run_agent(normalize_event(event))
```

**Common mistakes:**
- Hardcoding the agent to one input format (e.g., chat messages only)
- Different logic for different channels (should be the same agent)
- Not normalizing trigger events into a common format

**Audit question:** Can your agent be triggered from at least 3 different channels without code changes?

---

## Factor 12: Stateless Reducer

**Principle:** Each agent step should be a pure function: `(current_state, new_event) → new_state`. No hidden state. Replay the event log and you get the exact same result.

**Why it matters:** Stateless reducers are: debuggable (replay any point), testable (deterministic given same inputs), recoverable (replay from any checkpoint), forkable (copy state, try different paths).

**Pattern:**
```python
# The agent is a fold/reduce over events
def agent_step(state: AgentState, event: Event) -> AgentState:
    prompt = state_to_prompt(state)
    next_step = llm.determine_next_step(prompt)
    result = execute(next_step)
    return state.append(next_step, result)

# Replay = fold over event log
final_state = reduce(agent_step, event_log, initial_state)
```

**Common mistakes:**
- Hidden mutable state that changes behavior between runs
- Side effects inside the reducer (should be separated)
- Not logging events in a way that enables replay

**Audit question:** Can you replay your agent's event log and reach the same state?
