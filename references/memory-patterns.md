# Agent Memory Patterns

How agents remember across turns, sessions, and time. Based on Mem0's State of Agent Memory 2026 and Anthropic's context engineering guidance.

**Core insight:** In 2026, memory is a first-class architectural component — not an afterthought. Stateless agents that forget everything between sessions are no longer acceptable for production.

---

## Memory Taxonomy

| Type | Scope | Lifetime | Example |
|------|-------|----------|---------|
| **Working Memory** | Current conversation | Single session | "User asked about order #123" |
| **Short-Term Memory** | Recent interactions | Hours to days | "User prefers dark mode" |
| **Long-Term Memory** | Persistent knowledge | Weeks to forever | "User is a Python developer on the Pro plan" |
| **Episodic Memory** | Specific past events | Permanent | "On May 15, user reported a billing bug we fixed" |
| **Semantic Memory** | General facts/preferences | Permanent | "User's company uses PostgreSQL" |
| **Procedural Memory** | How to do things | Permanent | "When user asks about billing, check subscription first" |

## Memory Architecture Decision

```
Does the agent need to remember across sessions?
├── No → Working Memory only (conversation context)
│   └── Use: Context window management (Factor 3)
│
├── Yes, user preferences/facts → Short + Long Term Memory
│   └── Use: Memory store (Mem0, custom DB, vector store)
│
├── Yes, specific past events → Episodic Memory
│   └── Use: Event log + retrieval (Factor 5 + RAG)
│
└── Yes, learned procedures → Procedural Memory
    └── Use: Updatable prompt templates or fine-tuning
```

## Implementation Patterns

### Pattern 1: In-Context Memory (Simplest)

Store everything in the conversation context. Works for single-session agents.

```python
# Just manage the context window well
context = [system_prompt] + recent_messages[-10]  # Last 10 messages
# Summarize older messages if needed
if len(all_messages) > 10:
    summary = summarize(all_messages[:-10])
    context = [system_prompt, summary] + recent_messages[-10]
```

**When:** Single-session agents, short conversations
**Limit:** Context window size, no persistence

### Pattern 2: Retrieval-Augmented Memory (Most Common)

Store memories externally, retrieve relevant ones per turn.

```python
# Store
memory_store.add(
    text="User prefers Python over JavaScript",
    user_id="user_123",
    metadata={"type": "preference", "confidence": 0.9}
)

# Retrieve (just-in-time, per turn)
relevant_memories = memory_store.search(
    query=current_message,
    user_id="user_123",
    limit=5
)

# Inject into context
context = [system_prompt, format_memories(relevant_memories)] + recent_messages
```

**When:** Multi-session agents, personalization, support agents
**Tools:** Mem0, Zep, custom vector store + retrieval

### Pattern 3: Event-Sourced Memory (Most Robust)

Store every event. Reconstruct state by replaying. Query by time, type, or content.

```python
# Every action is an event
events = [
    {"ts": "...", "type": "user_preference", "data": {"lang": "python"}},
    {"ts": "...", "type": "issue_resolved", "data": {"ticket": "T-123"}},
    {"ts": "...", "type": "plan_changed", "data": {"from": "free", "to": "pro"}},
]

# Query relevant events for current context
relevant_events = query_events(
    user_id="user_123",
    types=["user_preference", "issue_resolved"],
    since="30d"
)
```

**When:** Agents needing audit trails, compliance, debugging
**Combines with:** Factor 5 (Unify State) + Factor 12 (Stateless Reducer)

## Hard Problems in Agent Memory (2026)

From Mem0's benchmark research:

1. **Cross-session identity** — recognizing the same user across different sessions/channels
2. **Temporal reasoning** — knowing WHEN something happened and what's still current
3. **Memory staleness** — user changed their preference but old memory persists
4. **Memory conflicts** — user said "I love Python" last month but "I'm switching to Rust" today
5. **Scale** — 10M+ tokens of historical data per user at production scale

## Memory Checklist

- [ ] Memory type chosen (working / short-term / long-term / episodic)
- [ ] Storage mechanism selected (context / vector store / DB / hybrid)
- [ ] Retrieval strategy defined (semantic search / keyword / recency / hybrid)
- [ ] Memory staleness policy defined (TTL, explicit updates, conflict resolution)
- [ ] Memory loaded just-in-time (not pre-stuffed into context)
- [ ] Sensitive data excluded from memory (PII, secrets, payment info)
- [ ] Memory size bounded (max memories per user, max tokens per retrieval)
- [ ] Memory tested for accuracy (does retrieval return relevant memories?)
