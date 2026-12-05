# Project agent instructions

- Keep changes minimal, module-scoped, and compatible with current repository patterns.
- Read `docs/ai/PROJECT_INDEX.md` and retrieve targeted context before nontrivial edits. Verify notes against current source.
- Use `.agents/skills/task-router/SKILL.md` to choose only relevant specialist skills.
- Run targeted checks and report the exact commands and results. Never claim a check passed without evidence.
- For substantial tasks, update `docs/ai/feature-map/`. For unfinished work, leave a concise handoff in `docs/ai/handoffs/`.
- Record durable architectural decisions in `docs/ai/decisions/` only when materially new.
- Do not read, record, or commit secrets, credentials, signing keys, or private user data.
- A reviewer must not be the sole grader of its own implementation.

## Context routing

Start with `docs/ai/PROJECT_INDEX.md`. Read only notes relevant to the task, then inspect their cited source paths and symbols. Current source is authoritative. Use `python3 tools/context.py search --query "topic" --limit 5` when the index has been populated.
