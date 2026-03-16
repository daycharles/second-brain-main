# Second Brain

> Your AI-powered Second Brain and Chief of Staff

A git-tracked Obsidian vault designed for GitHub Copilot in VS Code.
Natural language in, organized knowledge out.

---

## What It Does

Second Brain turns Copilot into an executive assistant that:

- Captures naturally: "meeting with Sarah Friday about Q2 planning" can become linked person notes, tasks, and project entries
- Plans your day: aggregates due tasks, overdue items, and active projects into a daily note
- Reviews progress: compares planned vs actual and updates status signals
- Delegates work: creates structured delegation briefs and tracks outputs
- Keeps structure clean: enforces consistent frontmatter, folder placement, and linking

---

## Prerequisites

| Requirement    | Details                                      |
| -------------- | -------------------------------------------- |
| VS Code        | Latest stable release                        |
| GitHub Copilot | Active Copilot subscription                  |
| Obsidian       | Recommended for vault editing and navigation |
| Git            | For version history and audit trail          |

---

## Installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/bradautomates/second-brain.git
cd second-brain
```

### Step 2: Open in VS Code

1. Open VS Code
2. Open folder: `second-brain`
3. Confirm GitHub Copilot Chat is enabled

### Step 3: Open as Obsidian Vault (Optional but Recommended)

1. Open Obsidian
2. Click "Open folder as vault"
3. Select the same `second-brain` folder

### Step 4: Configure Your Context

Edit files in `context/` to personalize behavior and writing style:

- `context/writing-style.md`
- `context/business-profile.md`

### Step 5: Copilot Instruction Sources

Copilot uses:

- `.github/copilot-instructions.md` for workspace-wide behavior
- `.github/prompts/` for reusable task prompts

---

## Prompt Commands

This repo includes prompt files mapped from the original skill set.
Use them from Copilot Chat prompt picker or slash prompt workflow (name based on filename):

| Prompt                         | Purpose                             |
| ------------------------------ | ----------------------------------- |
| `new.prompt.md`                | Quick capture and classification    |
| `today.prompt.md`              | Build/update today's daily plan     |
| `daily-review.prompt.md`       | End-of-day review and carry-forward |
| `history.prompt.md`            | Summarize recent activity           |
| `delegate-task.prompt.md`      | Create and run delegation briefs    |
| `start-second-brain.prompt.md` | Initialize a new vault structure    |

---

## Vault Structure

```
tasks/      - Items with due dates
projects/   - Ongoing work with next actions
people/     - Relationship notes
ideas/      - Captured thoughts
context/    - LLM context (writing style, business profile)
daily/      - Daily plans (YYYY-MM-DD.md)
weekly/     - Weekly summaries (YYYY-WNN.md)
outputs/    - Deliverables (YYYY-MM-DD-<slug>.<ext>), linked from source file
```

Files go directly in folders: `tasks/my-task.md`

---

## File Formats

All files use YAML frontmatter.
Reference templates in `.github/reference/file-formats.md`.

| Type    | Key Fields                                                                                     |
| ------- | ---------------------------------------------------------------------------------------------- |
| Task    | `type: task`, `due: YYYY-MM-DD`, `status` in `pending`, `in-progress`, `complete`, `cancelled` |
| Project | `type: project`, `status` in `active`, `paused`, `complete`, `archived`; next action in body   |
| Person  | `type: person`, `last-contact: YYYY-MM-DD`, follow-ups in body                                 |
| Idea    | `type: idea`, description in body                                                              |

---

## Classification Model

When capturing new input:

1. Decompose into one or more entities
2. Classify each as task, project, person, or idea
3. Extract due dates, tags, names
4. Link related notes with Obsidian links (`[[slug]]`)
5. Create or update files in the correct folder

Confidence guidance:

| Score   | Action                         |
| ------- | ------------------------------ |
| 0.9+    | Proceed without confirmation   |
| 0.7-0.9 | Proceed, likely correct        |
| 0.5-0.7 | Proceed with noted uncertainty |
| <0.5    | Ask for clarification          |

---

## Context Files

Before writing long-form content or making complex decisions, read:

- `context/writing-style.md`
- `context/business-profile.md`

---

## Version History

Use Git as your audit trail:

```bash
git log --oneline --since="7 days ago"
git diff HEAD~1
git log -p tasks/my-task.md
```

---

## Legacy Claude Assets

This repository still contains `.claude/` assets for compatibility and historical reference.
Current Copilot-native instruction flow is in `.github/copilot-instructions.md` and `.github/prompts/`.
