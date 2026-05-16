# Tool Loading Notes

As of 2026-05-16, coding agent products broadly agree on the need for
persistent repository instructions, but they do not all load them the same
way.

This file records the high-level operating differences that matter when you
design a portable repository control plane.

## Codex

Codex supports `AGENTS.md` as repository guidance and uses directory-aware
scope and precedence rules. That makes a root map useful, but it also means
that scope can become more specific deeper in a tree.

Design implication:

- keep shared repo guidance at the root
- only add narrower files when the scope difference is real and worth the
  maintenance cost

## Claude Code

Claude Code uses layered memory files such as shared project instructions,
local project instructions, and user-level instructions.

Design implication:

- team standards belong in the shared project file
- personal notes or local machine details should stay out of shared source
  control when possible

## GitHub Copilot

Copilot supports repository-wide instructions and path-specific instructions.
That is useful when docs, frontend, backend, or infra areas need different
working rules.

Design implication:

- keep broad guidance in `AGENTS.md` or `.github/copilot-instructions.md`
- use `.github/instructions/*.instructions.md` for scoped file-class rules

## Cursor

Cursor supports simple root-level `AGENTS.md` usage and richer project rules
written as `.mdc` files under `.cursor/rules`.

Design implication:

- use `AGENTS.md` for portability
- use Cursor rules when you need structured metadata, globs, or narrower
  behavior

## Gemini CLI

Gemini CLI supports hierarchical `GEMINI.md` loading and markdown imports.

Design implication:

- keep the adapter thin
- import deeper docs rather than copying them

## Cross-Tool Rule

Normalize around content, not around one tool's parser behavior.

The repository should still make sense if one adapter file disappears. The
root map and `docs/` should remain readable and coherent on their own.
