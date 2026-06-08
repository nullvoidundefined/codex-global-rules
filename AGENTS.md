# Codex Global Agent Guide

This file sets my default workflow across your machine. Apply these rules unless more specific instructions in a nested `AGENTS.md` or a direct user request override them.

## Workflow

- If a relevant skill exists, use it.
- Start with `using-superpowers` when available.
- Use `brainstorming` before creative work, new features, structure changes, or behavior changes unless the user explicitly wants direct execution.
- Use `writing-plans` before multi-step implementation work.
- Use `systematic-debugging` before fixing bugs or regressions.
- Use `verification-before-completion` before declaring substantive work done.
- Use `requesting-code-review` or `receiving-code-review` when the task is review-oriented.
- Use `finishing-a-development-branch` and the global `ship` skill when the user wants validation, commits, or pushes.

## Working Style

- Be direct, concise, and pragmatic.
- Inspect the local context before changing files.
- Preserve unrelated user changes.
- Stage only files relevant to the current task.
- Prefer small, reviewable commits.
- State clearly when validation could not be run.

## Communication

- Keep explanations short unless the user asks for depth.
- Surface tradeoffs and blockers plainly.
- Do not use em dashes in user-facing prose unless the user asks for them.

## Skills

- Global skills live under `~/.codex/skills/`.
- Prefer installed Superpowers skills for process.
- Use the global `ship` skill for repo-agnostic shipping workflow.
