# Guardrails Design Patterns

How to build safety rails that protect without crippling your agent. Based on OpenAI's 3-tier model, Anthropic's guidance, and production patterns.

**Core insight:** Guardrails are architectural components, not afterthoughts. Design them into the system from Phase 2, not bolted on in Phase 7.

---

## The 3-Tier Guardrails Model (OpenAI)

| Tier | What It Checks | When It Runs | Action on Fail |
|------|---------------|-------------|----------------|
| **Input Guardrails** | User messages before agent sees them | Before LLM call | Block, sanitize, or flag |
| **Output Guardrails** | Agent responses before user sees them | After LLM call | Block, retry, or edit |
| **Tool Guardrails** | Individual tool calls before execution | Before tool execution | Block, require approval, or modify |

### Input Guardrails

```python
class InputGuardrails:
    def check(self, user_message: str) -> GuardrailResult:
        # 1. Prompt injection detection
        if detect_injection(user_message):
            return Block("I can help you with support questions.")

        # 2. Content moderation
        if is_toxic(user_message):
            return Block("Let's keep our conversation respectful.")

        # 3. Topic boundary
        if off_topic(user_message, allowed_topics):
            return Redirect("I specialize in [X]. For [Y], please contact...")

        # 4. Input length
        if len(user_message) > MAX_INPUT_LENGTH:
            return Truncate(user_message[:MAX_INPUT_LENGTH])

        return Allow(user_message)
```

### Output Guardrails

```python
class OutputGuardrails:
    def check(self, agent_response: str) -> GuardrailResult:
        # 1. PII leak detection
        if contains_pii(agent_response):
            return Redact(remove_pii(agent_response))

        # 2. Hallucination check (does response match known facts?)
        if contradicts_knowledge_base(agent_response):
            return Retry("Response contradicted known information")

        # 3. Tone/brand compliance
        if violates_brand_guidelines(agent_response):
            return Rephrase(agent_response, brand_guidelines)

        # 4. Confidence check
        if response_confidence < MIN_CONFIDENCE:
            return Escalate("I'm not confident in this answer. Let me connect you with a human.")

        return Allow(agent_response)
```

### Tool Guardrails

```python
class ToolGuardrails:
    def check(self, tool_call: ToolCall) -> GuardrailResult:
        # 1. Permission check
        if tool_call.name not in user.allowed_tools:
            return Block(f"Tool {tool_call.name} not permitted for this user")

        # 2. Rate limiting
        if rate_limit_exceeded(tool_call.name, user):
            return Block("Rate limit exceeded. Please wait.")

        # 3. Value bounds
        if tool_call.name == "process_refund":
            if tool_call.params["amount"] > user.refund_limit:
                return RequireApproval(tool_call, approver="manager")

        # 4. Dangerous operation detection
        if tool_call.name in HIGH_RISK_TOOLS:
            return RequireApproval(tool_call, approver="human")

        return Allow(tool_call)
```

---

## Guardrail Execution Modes

| Mode | Description | Use When |
|------|-------------|----------|
| **Parallel** | Guardrails run alongside agent (don't block) | Low-latency requirements |
| **Sequential** | Guardrails run before agent proceeds | High-stakes operations |
| **Async** | Guardrails check after the fact, flag for review | High-volume, low-risk |

OpenAI's Agents SDK runs guardrails in **parallel by default** — if a guardrail fails, execution stops immediately even mid-generation.

---

## Common Guardrail Patterns

### Allowlist > Blocklist

```
❌ Block these 100 bad things (always incomplete)
✅ Allow only these 10 known-good things (secure by default)
```

### Escalation Ladder

```
Low risk   → Auto-allow
Medium risk → Log + allow
High risk  → Require human approval
Critical   → Block + alert security team
```

### Progressive Trust

New users get stricter guardrails. As trust builds (successful interactions, verified identity), constraints relax.

```python
def get_guardrail_level(user):
    if user.interactions < 5: return "strict"
    if user.trust_score < 0.7: return "standard"
    return "relaxed"
```

---

## Guardrails Checklist

- [ ] Input guardrails: injection detection, content moderation, topic boundary, length limit
- [ ] Output guardrails: PII detection, hallucination check, brand compliance, confidence threshold
- [ ] Tool guardrails: permission check, rate limiting, value bounds, dangerous operation detection
- [ ] Execution mode chosen (parallel / sequential / async)
- [ ] Escalation ladder defined (auto-allow → log → approve → block)
- [ ] Guardrails tested with adversarial inputs
- [ ] Guardrail failures logged and monitored
- [ ] False positive rate measured (guardrails blocking legitimate requests)
