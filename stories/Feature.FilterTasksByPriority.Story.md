# Work item — Filter tasks by priority

**Type:** Feature · **Source:** product backlog (tududi) · **Size:** small

## Story

> As a user with a long task list, I want to filter my tasks by priority so I can focus on what matters first.

Right now `GET /api/tasks` returns tasks with a set of existing filters, but there is no way to ask for only high-priority (or medium/low) tasks. Users with many tasks scroll to find the important ones.

## Notes from the reporter

- Task priority already exists on the model (`low` / `medium` / `high`).
- The Today plan already sorts by priority, so the concept is familiar to users.
- Should work with the filters that already exist (e.g. not fight status filtering).
- Nice to have, not urgent — a good first agentic-workflow exercise.
