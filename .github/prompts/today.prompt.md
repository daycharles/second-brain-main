---
mode: agent
description: Build or update today's daily plan from due tasks, overdue tasks, and active projects.
---

# Daily Planning

Generate today's plan in `daily/YYYY-MM-DD.md`.

## Workflow

1. Check whether today's daily note already exists.
2. Find tasks due today.
3. Find overdue tasks.
4. Read active projects (`status: active`) and extract each next action.
5. Add recent activity from git history filtered by `cos:` commits when available.
6. Create or update the daily note.

## Update Behavior

- Preserve completed checklist items (`[x]`).
- Preserve user-added custom sections and manually added tasks.
- Only add missing vault-derived items.
- Refresh the recent activity section.

## Suggested Daily Note Shape

- `## Due Today`
- `## Overdue`
- `## Active Projects`
- `## Recent Activity`
