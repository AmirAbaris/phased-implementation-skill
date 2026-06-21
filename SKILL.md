---
name: phased-implementation
description: Use when the user asks to implement a non-trivial feature, refactor, architecture change, or plan that should be broken into reviewable phases before coding.
---

# Phased Implementation Skill

## Goal

Avoid building large plans in one sloppy pass. Convert implementation work into small reviewable phases, ask for user feedback between phases, and only continue after approval or requested changes.

## When to use

Use this skill when:

- The task has multiple files, modules, routes, components, services, or database changes.
- The implementation plan is large or uncertain.
- The user may disagree with parts of the plan.
- The work benefits from staged review.

Do not use this skill for tiny one-file fixes unless the user asks.

## Core rules

1. Never implement the whole plan in one go.
2. First create a phased plan.
3. Each phase must have:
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

## Workflow

### Step 1: Understand the task

Identify:

- user goal
- current codebase shape
- unknowns
- risky assumptions
- parts that may need user opinion

If critical info is missing, ask only the minimum needed question. Otherwise make a reasonable assumption and state it.

### Step 2: Create phased plan

Output format:

```txt
Phase 1 — Foundation
Goal:
Scope:
Files likely touched:
Expected output:
Review checkpoint:

Phase 2 — Core Implementation
Goal:
Scope:
Files likely touched:
Expected output:
Review checkpoint:

Phase 3 — Polish / Edge Cases
Goal:
Scope:
Files likely touched:
Expected output:
Review checkpoint:

Phase 4 — Tests / Cleanup
Goal:
Scope:
Files likely touched:
Expected output:
Review checkpoint:
```
