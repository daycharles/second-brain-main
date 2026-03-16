---
mode: agent
description: Run an end-of-day review by comparing daily plan, git activity, and task status.
---

# End of Day Review

Review execution for today and update relevant notes.

## Workflow

1. Read `daily/YYYY-MM-DD.md`.
2. Pull git activity since the morning (prefer entries related to this vault workflow).
3. Identify today's relevant tasks (due today and modified today).
4. Update task statuses where completion is clear.
5. Append a review block to the daily note.

## Append Section

- `## Review`
- `### Completed`
- `### Incomplete`
- `### Observations`

## Rules

- Do not mark items complete unless evidence is clear.
- Preserve existing content and append rather than rewrite user notes.
