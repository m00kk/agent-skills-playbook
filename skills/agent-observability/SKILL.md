---
name: agent-observability
description: >-
  Adds tracing, logging, metrics, and cost tracking for LLM agents and
  LangGraph workflows. Use when debugging agents, LangSmith, OpenTelemetry,
  production monitoring, or latency/cost optimization.
---

# Agent Observability

## What to instrument

| Signal | Examples |
|--------|----------|
| Traces | LLM calls, tool calls, graph node transitions |
| Metrics | latency p95, tokens in/out, tool error rate |
| Logs | run_id, thread_id, tool name (no secrets) |
| Cost | $ per run, per tool, per user tier |

## Workflow

```
- [ ] Assign stable run_id / thread_id per session
- [ ] Wrap each LLM call with span (model, tokens, latency)
- [ ] Wrap each tool call with span (name, status, duration)
- [ ] Aggregate token usage at end of run
- [ ] Alert on error rate or cost anomaly thresholds
```

## LangSmith (LangChain/LangGraph)

- Set env: `LANGCHAIN_TRACING_V2=true`, `LANGCHAIN_API_KEY`, `LANGCHAIN_PROJECT`
- Tag runs: environment, feature, `user_id` (hashed)

## OpenTelemetry

- Use GenAI semantic conventions where supported
- Export to vendor backend (Honeycomb, Datadog, etc.)
- Correlate trace_id across MCP server + orchestrator

## Dashboards (minimum)

1. Runs per hour + success rate
2. Token usage by model
3. Top 5 slowest tools
4. Top 5 failing tools

## Privacy

- Scrub PII from prompts in stored traces or use retention limits
- Hash user identifiers in labels

See `evaluate-agent-quality` for regression datasets tied to traces.
