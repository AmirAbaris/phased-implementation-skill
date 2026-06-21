# Phased Implementation

An agent skill (`SKILL.md` format) that breaks non-trivial implementation work into small, reviewable phases. The agent plans first, gets approval before coding, and stops after each phase for feedback instead of shipping a large change in one pass.

Works with any agent that supports `SKILL.md` (Cursor, Claude Code, Codex CLI, Gemini CLI, Copilot, etc.).

## When to use

Use this skill when:

- The task spans multiple files, modules, routes, components, services, or database changes
- The implementation plan is large or uncertain
- The user may disagree with parts of the plan
- The work benefits from staged review

Skip it for tiny one-file fixes unless the user explicitly asks for phased delivery.

## Installation

A skill is a folder named after the `name` in `SKILL.md` frontmatter. Copy this repo as `phased-implementation` into your agent's skills directory:

| Agent | Personal (all projects) | Project (per repo) |
| --- | --- | --- |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Other agents | `~/.<agent>/skills/` | `.<agent>/skills/` |

```bash
git clone https://github.com/AmirAbaris/phased-implementation-skill.git
cp -r phased-implementation-skill ~/.cursor/skills/phased-implementation   # example: Cursor global
# or
cp -r phased-implementation-skill .cursor/skills/phased-implementation      # example: project-level
```

Restart or reload your agent so it picks up the new skill.

## How it works

### Goal

Avoid building large plans in one sloppy pass. Convert implementation work into small reviewable phases, ask for user feedback between phases, and only continue after approval or requested changes.

### Core rules

1. Never implement the whole plan in one go.
2. First create a phased plan.
3. Each phase must include:
   - goal
   - scope
   - files likely touched
   - expected output
   - risks / decisions
   - review checkpoint
4. Ask for approval before starting Phase 1.
5. After each phase, stop and summarize:
   - what changed
   - what remains
   - what needs user review
6. Do not continue to the next phase until the user approves or modifies the direction.
7. If the user changes direction, update the remaining phases instead of forcing the original plan.
8. Keep phases small enough for code review.

### Workflow

**Step 1 — Understand the task**

Identify the user goal, current codebase shape, unknowns, risky assumptions, and areas that may need user input. Ask only the minimum needed question when critical info is missing; otherwise state a reasonable assumption explicitly.

**Step 2 — Create a phased plan**

Present phases using this template:

```txt
Phase 1 — Foundation
Goal:
Scope:
Files likely touched:
Expected output:
Risks / decisions:
Review checkpoint:

Phase 2 — Core Implementation
Goal:
Scope:
Files likely touched:
Expected output:
Risks / decisions:
Review checkpoint:

Phase 3 — Polish / Edge Cases
Goal:
Scope:
Files likely touched:
Expected output:
Risks / decisions:
Review checkpoint:

Phase 4 — Tests / Cleanup
Goal:
Scope:
Files likely touched:
Expected output:
Risks / decisions:
Review checkpoint:
```

Phase count and names are flexible; keep each phase reviewable and scoped.

## Repository layout

```text
phased-implementation/
└── SKILL.md    # skill definition (required)
```

## License

MIT — see [LICENSE](LICENSE).
