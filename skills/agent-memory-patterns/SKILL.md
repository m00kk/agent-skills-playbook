---
name: agent-memory-patterns
description: >-
  Implements short-term and long-term memory for agents: conversation buffers,
  summarization, vector memory, and user preference stores. Use when building
  agent memory, pgvector recall, persistent context, or reducing context bloat.
---

# Agent Memory Patterns

## Memory tiers

| Tier | Lifetime | Storage | Use |
|------|----------|---------|-----|
| Working | Current turn | Context window | Latest messages |
| Session | Hours | Checkpointer / Redis | Thread state |
| Long-term | Weeks+ | Vector DB / SQL | Facts, preferences |

## Workflow

```
- [ ] Decide what must persist vs re-derived each run
- [ ] Summarize old turns before window overflows
- [ ] Store long-term as atomic facts with source + timestamp
- [ ] Retrieve by embedding + metadata filter (user_id)
- [ ] Allow user delete/export (GDPR-friendly)
```

## Summarization node (LangGraph)

After N messages:

1. Call LLM: "Summarize decisions and open tasks only"
2. Replace old messages with summary + last K verbatim turns
3. Keep tool results that affect ongoing work

## Long-term fact schema

```json
{
  "user_id": "hash",
  "fact": "Prefers TypeScript over Python",
  "source": "explicit_user_message",
  "created_at": "ISO-8601",
  "confidence": 0.9
}
```

## Poisoning defenses

- Do not write memory from untrusted retrieved docs without validation
- Separate "user stated" vs "inferred" labels
- Cap facts per user; decay stale entries

## Vector memory

- Embed fact + optional tags
- Query with current user goal + user_id filter
- Top 3 facts only — avoid dumping memory into every prompt

Pair with `rag-agent-pipeline` for document knowledge vs user memory.
