# Plan: Checkout Validation Hardening

## Context

This example plan shows how a task-specific execution contract should sit one
layer below the repository instruction files.

Assume a fictional commerce repository with:

- `src/Storefront.Api`
- `src/Storefront.Core`
- `tests/Storefront.Tests`

The repository already has a root `AGENTS.md` and deeper docs under `docs/`.

## Goal

Add deterministic checkout validation for empty carts, missing shipping
country, and unsupported payment method combinations.

## In Scope

- `src/Storefront.Core/Checkout/CheckoutValidator.cs`
- `tests/Storefront.Tests/Checkout/CheckoutValidatorTests.cs`

## Out of Scope

- payment gateway integrations
- API contract changes
- schema or migration changes
- dependency updates

## Tasks

### Task 1: Empty cart refusal

Requirements:

- reject checkout requests with no line items
- return a deterministic validation error code

Verification:

- test covers empty cart rejection
- no API or schema changes introduced

### Task 2: Shipping country requirement

Requirements:

- require shipping country for shippable orders
- allow absence for purely digital orders

Verification:

- tests cover physical and digital order cases
- validator behavior is deterministic

### Task 3: Unsupported payment combination refusal

Requirements:

- block unsupported payment method and country combinations
- keep rule definition inside validator or policy code, not prompt text

Verification:

- tests cover blocked and allowed combinations
- no new dependency is introduced

## Escalation Conditions

Stop and ask before continuing if:

- validation requires a new dependency
- public response contracts need to change
- the API layer must be edited in addition to the validator

## Completion Gate

- changed files match the plan scope
- all verification conditions are satisfied
- no out-of-scope work was added implicitly
