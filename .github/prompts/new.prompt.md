---
mode: agent
description: Quick capture input and file it into the Second Brain vault as task, project, person, or idea.
---

# Quick Capture

Classify and file the user input into this vault.

## Input

Use the current user message as the capture text.

## Workflow

1. Decompose the input into all entities (there may be more than one).
2. Classify each entity as task, project, person, or idea.
3. Extract structure: due date, status, names, tags, and links.
4. Check for existing related files before creating new ones.
5. Create or update files in the right folders.
6. Link related notes with Obsidian wiki links (`[[slug]]`).
7. Summarize exactly what was changed.

## Rules

- If a task is missing due date and user intent implies a deadline, ask for it.
- If confidence is low (< 0.5), ask a clarification question.
- For "start/begin/create X", prefer a task unless clearly framed as an ongoing initiative.
- Prefer editing existing notes over making duplicates.
