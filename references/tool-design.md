# Tool Design for AI Agents

How to design tools that agents can actually use well. Based on Anthropic's MCP guidance and Phil Schmid's MCP best practices.

**Core insight:** MCP tools are a User Interface for AI agents. REST API design principles DON'T transfer directly. Different user, different design principles.

---

## The 6 Rules of Agent Tool Design

### 1. Outcomes, Not Operations

Design tools around what the agent wants to ACHIEVE, not around your internal API structure.

```
❌ BAD (3 tools, 3 round-trips):
  get_user_by_email(email) → user_id
  list_orders(user_id) → order_ids
  get_order_status(order_id) → status

✅ GOOD (1 tool, 1 call):
  track_order(email) → "Order #12345 shipped via FedEx, arriving Thursday"
```

Do the orchestration in YOUR code, not in the LLM's context window. Every round-trip costs tokens, time, and accuracy.

### 2. Flatten Your Arguments

No nested objects. No dicts. Use typed primitives with constraints.

```
❌ BAD:
  def search(filters: dict) → list
  # Agent guesses the structure, hallucinates keys

✅ GOOD:
  def search_orders(
    email: str,
    status: Literal["pending", "shipped", "delivered"] = "pending",
    limit: int = 10
  ) → list
  # Clear, typed, constrained. Literal reduces choices.
```

### 3. Instructions Are Context

Every piece of text in tool definitions is part of the agent's context window. Make it count.

Docstrings should specify:
- **When** to use the tool ("Use when the user asks about order status")
- **How** to format arguments ("Email must be lowercase")
- **What** to expect back ("Returns order ID and current status")

Error messages are context too:
```
❌ BAD: raise Exception("404 Not Found")
✅ GOOD: return "User not found. Try searching by email address instead."
```

The agent reads the error as an observation and self-corrects.

### 4. Curate Ruthlessly

More tools ≠ better agent. Bloated tool sets cause confusion and wrong selections.

- **5-15 tools per agent.** Maximum.
- **One server, one job.** Don't mix unrelated tools.
- **Delete unused tools.** If nobody calls it, remove it.
- **Split by persona.** Admin tools separate from user tools.

If a human engineer can't definitively say which tool to use in a given situation, the agent can't either.

### 5. Name Tools for Discovery

When agents see multiple tools, naming is how they choose.

**Pattern:** `{service}_{action}_{resource}`

```
✅ slack_send_message
✅ linear_list_issues
✅ stripe_create_refund
✅ github_search_repos

❌ create_issue  (which service?)
❌ send          (send what?)
❌ process       (process what?)
```

### 6. Paginate and Summarize Results

Never dump raw API responses. Curate what comes back.

```
❌ BAD: Return 500 records with all fields
✅ GOOD: Return 10 records with relevant fields + has_more flag

Response structure:
{
  "results": [...curated...],
  "total": 487,
  "has_more": true,
  "next_offset": 10
}
```

---

## Advanced: Code Execution with MCP (Anthropic, 2026)

For agents with many tools (50+), Anthropic recommends presenting MCP tools as **code APIs** instead of direct tool calls. The agent writes code to interact with tools, loading definitions on-demand.

**Result: 98.7% token reduction** (150K tokens → 2K tokens)

Pattern: Tools as filesystem
```
servers/
├── google-drive/
│   ├── getDocument.ts
│   └── index.ts
├── salesforce/
│   ├── updateRecord.ts
│   └── index.ts
```

Agent discovers tools by exploring the filesystem, loads only what it needs.

**When to use:** Agents with 20+ tools. Saves massive context space.
**When NOT to use:** Agents with <10 tools. Direct tool calling is simpler.

---

## Tool Design Checklist

- [ ] Each tool solves an OUTCOME, not an operation
- [ ] Arguments are flat primitives (no nested dicts)
- [ ] Arguments use Literal types where possible (constrain choices)
- [ ] Docstrings explain when/how/what
- [ ] Error messages are helpful instructions, not stack traces
- [ ] Total tools per agent: 5-15
- [ ] Tool names follow {service}_{action}_{resource} pattern
- [ ] Results are paginated and curated (not raw API dumps)
- [ ] Each tool tested independently before integration
