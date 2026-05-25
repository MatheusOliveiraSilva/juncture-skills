# Juncture skill format

Skills in this repo follow the [Cursor Agent Skills](https://cursor.com/docs/agent/skills) convention.

## File layout

```
skills/
  <skill-name>/
    SKILL.md          # Required — instructions for the agent
```

## SKILL.md frontmatter

```yaml
---
name: juncture-inception
description: One-line summary shown in skill pickers
---
```

| Field | Required | Notes |
|-------|----------|-------|
| `name` | Yes | Lowercase kebab-case; matches folder name |
| `description` | Yes | Short trigger description for when to use the skill |

## Body sections (recommended)

1. **Context gathering** — docs and repos to read first (use absolute GitHub URLs for public skills)
2. **When to use** — bullet triggers
3. **MCP tools (in order)** — tool sequence; must match [juncture-mcp](https://github.com/MatheusOliveiraSilva/juncture-mcp) tool names
4. **Rules** — hard constraints (gates, forbidden actions)

## Design principles

- Skills describe **workflow**, not monorepo-private rules (`.cursor/rules/` stay in the product repo).
- Reference Juncture docs via public GitHub links, not relative monorepo paths.
- Do not embed secrets, tokens, or `.env` values.
- Keep skills agent-agnostic where possible (Cursor, Claude Code, Codex).

## Compiler targets (future)

The Juncture skill compiler (in monorepo `packages/skills`) can emit:

- Cursor rules markdown
- Claude project instructions
- MCP `get_team_standards` payload

Canonical human-edited source remains `SKILL.md` in this repo.
