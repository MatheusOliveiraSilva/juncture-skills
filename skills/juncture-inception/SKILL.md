---
name: juncture-inception
description: Transform intent into a reviewable plan inside a Juncture Room
---

# Juncture inception

Transform intent into a reviewable plan inside a Juncture Room — before any implementation code.

---

## Context gathering (read before acting)

1. [Juncture AGENTS.md](https://github.com/MatheusOliveiraSilva/juncture/blob/main/AGENTS.md) — index and workflow order
2. [CHECKPOINT.md](https://github.com/MatheusOliveiraSilva/juncture/blob/main/docs/CHECKPOINT.md) — domain model, FSM, MCP tools, gates
3. [DEMO-WALKTHROUGH.md](https://github.com/MatheusOliveiraSilva/juncture/blob/main/docs/DEMO-WALKTHROUGH.md) — end-to-end session arc (when demoing)
4. [CURSOR-CLOUD.md §5](https://github.com/MatheusOliveiraSilva/juncture/blob/main/docs/CURSOR-CLOUD.md#5-mcp-servers-user-level-config) — Juncture MCP setup ([juncture-mcp](https://github.com/MatheusOliveiraSilva/juncture-mcp))

---

## When to use

- Starting a new feature, refactor, or architecture decision
- Before any agent writes implementation code

## MCP tools (in order)

1. `create_room` OR `get_room_context`
2. `get_relevant_memories` *(not yet implemented — skip or use room artifacts)*
3. `get_team_standards`
4. `propose_artifact` (requirements, nfrs, risks, units, decisions)
5. `propose_diagram` (Mermaid sequence / dependency graph)
6. `request_approval`

## Rules

- Cite sources for every inferred requirement or risk
- Never declare "the correct solution" — show options + confidence
- Do NOT start implementation until Ready for Execution
- Do NOT approve your own plan
- Do NOT sync to Jira without Design Approved
