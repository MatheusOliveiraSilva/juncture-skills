# juncture-skills

Public agent skills for [Juncture](https://github.com/MatheusOliveiraSilva/juncture) — workflow instructions that coding agents (Cursor, Claude Code, Codex) follow when interacting with Juncture rooms via [juncture-mcp](https://github.com/MatheusOliveiraSilva/juncture-mcp).

## Skills

| Skill | Path | When to use |
|-------|------|-------------|
| **juncture-inception** | [`skills/juncture-inception/SKILL.md`](./skills/juncture-inception/SKILL.md) | Before implementation — transform intent into a reviewable plan inside a Room |

## How agents consume skills

### Cursor (local or Cloud)

1. Clone or symlink this repo, or copy a skill folder into your skills path.
2. Enable the skill in Cursor Settings → Rules / Skills, or reference it from `AGENTS.md` in your project.
3. Configure [juncture-mcp](https://github.com/MatheusOliveiraSilva/juncture-mcp) in MCP settings.
4. Run the skill workflow using MCP tools listed in each `SKILL.md`.

The Juncture monorepo keeps thin pointers under `.cursor/skills/` that link here for contributors.

### MCP `get_team_standards`

The Juncture MCP server compiles `juncture-inception` into markdown rules returned by the `get_team_standards` tool. Keep skill content in this repo as the **canonical source**; update juncture-mcp's compiled snapshot when skill semantics change.

## Skill format

See [docs/SKILL-FORMAT.md](./docs/SKILL-FORMAT.md) for frontmatter, structure, and conventions.

## Related repos

- [juncture](https://github.com/MatheusOliveiraSilva/juncture) — product monorepo (API, web, domain)
- [juncture-mcp](https://github.com/MatheusOliveiraSilva/juncture-mcp) — MCP server (stdio)

## License

MIT
