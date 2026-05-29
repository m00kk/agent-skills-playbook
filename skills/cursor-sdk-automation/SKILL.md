---
name: cursor-sdk-automation
description: >-
  Runs Cursor agents programmatically via @cursor/sdk or cursor-sdk for CI,
  bots, and backend automations. Use when integrating Cursor Agent API, Agent.create,
  streaming runs, or automating code tasks outside the IDE.
---

# Cursor SDK Automation

## When to use

- GitHub Actions or cron jobs that need an agent to fix/review code
- Backend services that delegate coding subtasks to Cursor Cloud
- Scripts that resume long-running agent sessions

## Packages

| Runtime | Package |
|---------|---------|
| TypeScript / Node | `@cursor/sdk` |
| Python | `cursor-sdk` |

Read the official SDK skill/docs in your environment before implementing — APIs evolve.

## Workflow

```
- [ ] Store API key in CI secret (CURSOR_API_KEY), never in repo
- [ ] Create agent with repo + ref (branch/SHA)
- [ ] prompt() with clear, bounded task scope
- [ ] Stream or poll until terminal status
- [ ] Verify diff; run tests locally or in CI
- [ ] Cancel on timeout; handle rate limits with backoff
```

## Task design for automation

- One agent run = one PR-sized goal
- Include: repo path, files to touch, test command, definition of done
- Exclude: vague "improve everything" prompts

## Error handling

- Retry transient 5xx with exponential backoff
- Surface `CursorAgentError` messages to logs (redact keys)
- Fail CI if agent stops without test pass

## Security

- Scope API keys to minimum repos
- Do not pass user PII in prompts to cloud runs
- Review agent-produced diffs before merge (human or policy bot)

See `github-ci-agents` for Actions wiring.
