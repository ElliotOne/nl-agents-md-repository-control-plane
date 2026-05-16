# Repository Map

This repository demonstrates a portable control plane for coding agents.
Treat it as a source of reusable patterns, not as an application runtime.

## Start Here

- Read `README.md` for repository purpose and file map
- Read `docs/architecture/index.md` for the layered model
- Read `docs/reference/tool-loading-notes.md` for tool behavior differences
- Read `docs/runbooks/testing.md` before declaring changes complete
- Read `plans/` when a task requires bounded execution

## Working Rules

- Keep edits narrow and artifact-specific
- Keep the root instruction files short
- Put long-form knowledge under `docs/`
- Use plans for bounded changes, not for permanent repository guidance
- If two files say different things, prefer the deeper source-of-truth doc and
  then fix the drift

## Change Boundaries

Ask first before:

- changing the structure of the root instruction layer
- inventing new directory conventions
- adding another vendor-specific instruction file without clear benefit
- turning a markdown rule into a claimed enforcement mechanism

Never:

- duplicate large chunks of docs into root instruction files
- mix one-off task scope into persistent repository guidance
- treat markdown alone as enforcement for high-risk behavior

## Plans

For any change larger than a small wording fix, write or update a plan in
`plans/<topic>.md` before changing multiple instruction artifacts.

Each plan should define:

- context
- goal
- in-scope files
- out-of-scope changes
- verification steps
- escalation conditions

## Validation

Before marking work complete:

- confirm all referenced files exist
- confirm adapter files do not conflict with `AGENTS.md`
- confirm docs still point to the right source-of-truth files
- confirm plan scope still matches the intended change
