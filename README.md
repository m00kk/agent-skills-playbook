# agent-skills-playbook

[![License: MIT](https://img.shields.io/github/license/m00kk/agent-skills-playbook)](LICENSE)

Agent Skills for [Cursor](https://cursor.com), [Claude Code](https://docs.anthropic.com/en/docs/claude-code/skills), and other [agentskills.io](https://agentskills.io)-compatible tools.

## Install

```bash
git clone https://github.com/m00kk/agent-skills-playbook.git
cp -R agent-skills-playbook/skills/* .cursor/skills/
```

Global install: copy to `~/.cursor/skills/` (Cursor) or `~/.claude/skills/` (Claude Code).

Use `/skill-name` or `@skill-name` in chat.

## Skills

| Skill | Topic |
|-------|--------|
| `build-mcp-server` | MCP server development |
| `secure-mcp-server` | MCP security and auth |
| `langgraph-multi-agent` | LangGraph workflows |
| `multi-agent-supervisor` | Supervisor routing pattern |
| `rag-agent-pipeline` | RAG pipelines |
| `browser-agent-automation` | Browser automation |
| `agent-redteam-security` | Agent security testing |
| `agent-observability` | Tracing and metrics |
| `evaluate-agent-quality` | Agent evals |
| `agent-memory-patterns` | Agent memory |
| `deploy-agent-production` | Production deployment |
| `cursor-sdk-automation` | Cursor SDK |
| `a2a-agent-delegation` | Agent-to-agent delegation |
| `github-ci-agents` | GitHub Actions |
| `create-production-skill` | Authoring skills |

## Structure

```
skills/<skill-name>/SKILL.md
```

## License

Licensed under the [MIT License](LICENSE).
