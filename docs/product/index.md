# Product Context

This repository is not a software product. It is a reusable pattern library
for teams that want coding agents to behave more reliably across tools.

## Intended Audience

- engineering teams using more than one coding agent
- repo maintainers defining shared AI operating rules
- platform teams building agent-friendly internal repositories
- authors creating task plans or execution specs for code changes

## Problems It Solves

- repeating the same repository guidance in every prompt
- losing task intent across sessions
- drifting between vendor-specific instruction files
- overloading agents with oversized root instruction documents
- confusing guidance with actual deterministic enforcement

## Non-Goals

- replacing tests, hooks, or policy code
- claiming one file format works identically across all tools
- providing a one-size-fits-all architecture for every codebase

## Recommended Usage

Use this repository as a reference when:

- bootstrapping a new agent-aware repository
- cleaning up a messy prompt-first workflow
- introducing plans into an existing codebase
- deciding which instructions belong at the root vs in scoped files
