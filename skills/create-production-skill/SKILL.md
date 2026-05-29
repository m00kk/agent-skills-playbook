---
name: create-production-skill
description: >-
  Authors production-grade Agent Skills (SKILL.md) per agentskills.io: frontmatter,
  progressive disclosure, triggers, and validation. Use when creating a new agent
  skill, writing SKILL.md, or improving skill discovery in Cursor or Claude Code.
---

# Create Production Skill

## Directory layout

```
skill-name/
├── SKILL.md          # Required (<500 lines)
├── references/       # Deep docs, loaded on demand
├── scripts/          # Optional CLIs
└── assets/           # Templates
```

Folder name **must** match `name` in frontmatter (lowercase, hyphens).

## Frontmatter template

```yaml
---
name: skill-name
description: >-
  [WHAT in third person]. Use when [triggers: files, verbs, products user mentions].
---
```

### Description rules (discovery)

- Third person: "Builds MCP servers…" not "I can build…"
- Include **trigger terms** users and search engines use
- Max ~1024 chars; specific beats broad

## Body rules

1. Start with **Workflow** checklist agents can copy
2. Prefer commands and templates over prose
3. Link `references/foo.md` for anything >100 lines
4. One decision per section; default + escape hatch
5. No dates like "before 2025 use old API"

## Progressive disclosure

```markdown
## Additional resources
- Checklist: [references/checklist.md](references/checklist.md)
```

Instruct: "Read X only when Y" to save context tokens.

## Optional scripts

- Scripts must be safe, non-interactive, documented argv
- Agent executes scripts; library code stays in project deps

## Validation checklist

```
- [ ] name matches folder
- [ ] description has WHAT + WHEN + keywords
- [ ] SKILL.md < 500 lines
- [ ] No absolute paths or secrets
- [ ] Test: agent invokes /skill-name on realistic prompt
```

## Anti-patterns

- Vague name: `helper`, `utils`
- Wiki dump in SKILL.md
- Conflicting instructions with other installed skills

Install path: `.cursor/skills/` (project) or `~/.cursor/skills/` (global).
