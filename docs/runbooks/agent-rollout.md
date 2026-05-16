# Agent Rollout Runbook

Use this runbook when retrofitting an existing repository for coding agents.

## Phase 1: Establish the root map

Create a short `AGENTS.md` that answers:

- where to start
- what docs matter
- what the hard boundaries are
- when a task needs a plan

Do not attempt full repository documentation in this phase.

## Phase 2: Move deep knowledge into docs

Create or clean up:

- `docs/architecture/`
- `docs/product/`
- `docs/runbooks/`

The root file should link to these sources rather than duplicate them.

## Phase 3: Add adapters only where needed

Add thin tool-specific adapters if the team actually uses those tools.

Examples:

- `CLAUDE.md`
- `GEMINI.md`
- `.github/copilot-instructions.md`
- `.cursor/rules/*.mdc`

If a tool is not in use, do not add its file just because it exists.

## Phase 4: Introduce plans

Define the threshold for when a change needs a plan.

Common triggers:

- multi-file refactors
- public API changes
- schema changes
- architectural work
- risky behavior changes

## Phase 5: Convert prose into enforcement

When the same failure repeats, push the rule down into deterministic systems:

- tests
- hooks
- approvals
- policy code
- CI checks

That is the point where the repository control plane stops being just
documentation and becomes real operational infrastructure.
