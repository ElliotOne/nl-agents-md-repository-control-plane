# Validation Runbook

This repository is markdown-first, so validation focuses on consistency and
traceability rather than compilation.

## Required Checks

Before completing a change:

1. Confirm every referenced file path exists
2. Confirm `AGENTS.md` still points to the right source-of-truth docs
3. Confirm vendor adapters do not contradict the root guidance
4. Confirm any plan under `plans/` still matches the actual intended change
5. Confirm examples are still examples and not outdated pseudo-policy

## Review Questions

- Did a root file become too long?
- Did duplicated guidance appear where a link would be better?
- Did a tool-specific adapter add rules that should really live in `docs/`?
- Did any document imply deterministic enforcement without an actual control
  mechanism behind it?

## If This Template Is Copied Into a Live Repo

Replace this runbook with project-specific commands such as:

- build commands
- test commands
- lint commands
- type-check commands
- schema validation steps

Keep the validation section explicit. Agents perform better when "done" is
operationally visible.
