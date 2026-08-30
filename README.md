# nl-agents-md-repository-control-plane

An educational, markdown-first repository demonstrating how to design a
portable instruction layer for coding agents.

This project is the companion repository for the newsletter issue
"AGENTS.md and the Repository Control Plane for Coding Agents."

## Overview

Modern coding agents no longer depend on a single prompt alone. They work
better when a repository provides a durable control plane that answers:

- where to start
- which docs are authoritative
- what commands matter
- what boundaries are hard
- when a plan is required before code changes

This repository shows a practical layered pattern:

- `AGENTS.md` as the portable root map
- `CLAUDE.md` and `GEMINI.md` as thin vendor adapters
- `.github/copilot-instructions.md` and `.github/instructions/*.instructions.md`
  for Copilot-specific guidance
- `.cursor/rules/*.mdc` for richer Cursor project rules
- `docs/` as the system of record for architecture and runbooks
- `plans/` as task-specific execution contracts

## Repository Type

This is a markdown-first template repository.

- No application runtime
- No framework dependency
- No build pipeline required

The files are designed to be read directly, copied into real repositories,
and adapted to live codebases.

## What This Repository Demonstrates

- how to keep a root `AGENTS.md` short and operational
- how to avoid turning one file into a knowledge dump
- how to separate persistent repository guidance from task-specific plans
- how to add thin tool-specific adapters without creating five competing
  sources of truth
- how to document rollout and validation steps for teams adopting agentic
  coding workflows

## Quick Start

1. Read `AGENTS.md`.
2. Read `docs/architecture/index.md`.
3. Read `docs/reference/tool-loading-notes.md`.
4. Review the tool-specific adapter files under `.github/`, `.cursor/`,
   `CLAUDE.md`, and `GEMINI.md`.
5. Review the example plans in `plans/`.

## Project Structure

```text
.
+-- .github/
|   +-- copilot-instructions.md
|   +-- instructions/
|       +-- backend.instructions.md
|       +-- docs.instructions.md
+-- .cursor/
|   +-- rules/
|       +-- backend.mdc
|       +-- docs.mdc
+-- AGENTS.md
+-- CLAUDE.md
+-- GEMINI.md
+-- LICENSE
+-- README.md
+-- docs/
|   +-- architecture/
|   |   +-- index.md
|   +-- product/
|   |   +-- index.md
|   +-- reference/
|   |   +-- tool-loading-notes.md
|   +-- runbooks/
|       +-- agent-rollout.md
|       +-- testing.md
+-- plans/
|   +-- checkout-validation.md
|   +-- repository-control-plane-rollout.md
+-- examples/
|   +-- AGENTS.minimal.md
|   +-- CLAUDE.adapter.md
|   +-- GEMINI.adapter.md
|   +-- backend.instructions.example.md
|   +-- backend.rule.example.mdc
|   +-- copilot-instructions.example.md
```

## Design Principles

### 1. Keep the root file small

The root instruction file should behave like a map. It should point to
deeper sources of truth instead of duplicating them.

### 2. Treat docs as the system of record

Architecture notes, runbooks, product context, and rollout notes should live
under `docs/`, not as scattered fragments copied into every adapter file.

### 3. Keep plans task-specific

Plans are not permanent repository memory. They define one bounded change at
a time and should be reviewed like any other execution artifact.

### 4. Use vendor files as adapters

If Codex, Claude Code, Copilot, Cursor, and Gemini all touch the same
repository, do not maintain five competing manuals. Keep shared truth in the
repo map and docs. Keep adapters thin.

### 5. Back important rules with enforcement

Markdown instructions improve agent behavior, but deterministic systems still
need tests, approvals, hooks, and policy code.

## Suggested Adoption Flow

1. Start with a short `AGENTS.md`.
2. Move long-form knowledge into indexed docs.
3. Add vendor adapters only where needed.
4. Define when a change requires a plan.
5. Convert frequently repeated instructions into deterministic enforcement.

## Notes

- This repository uses fictional paths such as `src/Storefront.Api` in its
  plan examples. Replace those with real project paths in a production repo.
- The tool-loading notes summarize the broad behavior of current agent
  products, but you should still verify the latest vendor docs before relying
  on a specific scoping rule in a production environment.

## License

See the [LICENSE](LICENSE) file for details.

## Contributing

Contributions are welcome for improvements within current project scope.

Suggested areas:

- add more adapter examples for coding tools without duplicating root guidance
- expand rollout plans for teams adopting repository control planes
- add validation checks for broken links and conflicting instruction files
- improve examples for plan scope, escalation rules, and verification steps
- document patterns for keeping long-form project knowledge under `docs/`
