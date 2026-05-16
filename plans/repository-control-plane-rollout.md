# Plan: Repository Control Plane Rollout

## Context

This example plan shows how to introduce a repository instruction layer into
an existing codebase without rewriting all docs at once.

## Goal

Create a minimal but durable control plane that multiple coding agents can use
without relying on repeated prompt boilerplate.

## In Scope

- add a short root `AGENTS.md`
- create indexed docs under `docs/`
- add a thin Copilot adapter
- add one path-specific instruction file for backend code
- define the rule for when a plan is required

## Out of Scope

- rewriting every historical architecture document
- creating adapters for tools the team does not use
- converting every guideline into CI enforcement immediately

## Tasks

### Task 1: Create root map

Requirements:

- define start points
- define hard boundaries
- define plan threshold

Verification:

- root file stays concise
- no duplicated architecture dump appears

### Task 2: Establish docs index

Requirements:

- create architecture, product, and runbook entry points
- move long-form explanation out of the root file

Verification:

- root file links to docs
- source-of-truth locations are clear

### Task 3: Add tool adapters

Requirements:

- add only adapters required by actual team tooling
- keep them thin

Verification:

- no adapter becomes a second full manual
- shared rules still originate in root files or docs

### Task 4: Define rollout validation

Requirements:

- define what reviewers check after instruction changes
- define how plan files are reviewed

Verification:

- runbook exists
- reviewers can distinguish guidance from enforcement

## Escalation Conditions

Stop and ask before continuing if:

- rollout triggers arguments about architecture ownership
- the team wants a new vendor file without a clear use case
- root guidance begins to conflict with deeper docs
