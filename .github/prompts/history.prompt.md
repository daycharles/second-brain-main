---
mode: agent
description: Summarize recent git activity for Second Brain operations.
---

# Activity History

Generate a readable summary of recent repository activity.

## Workflow

1. Read git log for the past 7 days.
2. Prioritize entries matching the workflow prefix `cos:` when present.
3. Group by day.
4. Provide a concise daily summary of actions.
