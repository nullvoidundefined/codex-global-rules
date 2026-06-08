---
name: ship
description: Use when the user wants to validate finished work, create a focused commit, push a branch, or prepare a change set to ship in the current repository.
---

# Ship

Use this skill when implementation is complete and the user wants shipping help.

## Workflow

1. Inspect `git status` and `git diff` before staging anything.
2. Determine which validations apply to the current project and run them.
3. Stop and report if required validation fails.
4. Preserve unrelated user changes. Stage only files that belong to the task.
5. If there is nothing relevant to commit, report that and stop.
6. Create one descriptive commit for the task.
7. Push only if the user asked for it or the workflow clearly requires it.

## Guardrails

- Do not use `git add -A` unless the user explicitly wants every tracked change included.
- Prefer file-by-file staging so unrelated work stays untouched.
- If the worktree contains unexpected changes in relevant files, inspect carefully and avoid overwriting them.
- If a project has documented validation requirements in `AGENTS.md`, `CLAUDE.md`, or repo docs, follow them.
- If pushing or deployment verification cannot run, explain the blocker clearly.

## Output

When done, report:

- which validations ran
- whether a commit was created
- whether the branch was pushed
- any remaining blockers or manual follow-up
