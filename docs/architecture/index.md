# Repository Control Plane Architecture

This repository demonstrates a layered instruction architecture for coding
agents.

## Layers

### Layer 1: Portable root map

The root `AGENTS.md` file should answer:

- where to start
- what the repository contains
- which docs are authoritative
- when a plan is required
- what hard boundaries the agent must respect

It should not try to fully explain architecture, product behavior, or every
historical decision in the codebase.

### Layer 2: Vendor adapters

Vendor adapters translate the repository into each tool's instruction model.
Examples in this repository:

- `CLAUDE.md`
- `GEMINI.md`
- `.github/copilot-instructions.md`
- `.github/instructions/*.instructions.md`
- `.cursor/rules/*.mdc`

These files should stay thin. They are adapters, not independent manuals.

### Layer 3: System-of-record docs

The `docs/` tree should contain the long-form knowledge that agents and humans
both need:

- architecture
- product context
- runbooks
- reference notes

This is where deep explanation belongs.

### Layer 4: Task-specific plans

The `plans/` tree is for bounded execution contracts. Plans are scoped to one
change or one rollout effort. They are not permanent repository memory.

## Why This Split Works

Without layers, teams usually end up with one of two failures:

1. One huge root instruction file that crowds out the actual task
2. Many duplicated vendor files that slowly drift out of sync

The layered model avoids both:

- the root file stays small
- the adapters stay shallow
- the docs stay authoritative
- plans stay task-shaped

## Design Rule

Whenever you want to add more text to the root file, first ask:

"Is this durable repo guidance, or is it deeper documentation?"

If the answer is deeper documentation, put it in `docs/` and link to it from
the root file instead of expanding the root file itself.
