# Gemini CLI Adapter

Read `AGENTS.md` first.

Use imported docs as the deeper source of truth when context is needed.

@docs/architecture/index.md
@docs/runbooks/testing.md

## Gemini-Specific Notes

- Keep this adapter thin
- Prefer imported docs over duplicated prose
- If a plan exists for the task, read the matching file in `plans/` before
  making wide edits
