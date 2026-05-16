---
applyTo: "src/**/*.cs,tests/**/*.cs"
---

Backend changes should preserve layer boundaries.

- Keep HTTP entry points in API projects
- Keep business logic in core or service layers
- Update tests with any behavior change
- Ask before adding dependencies, schema changes, or public API changes
- If the change is broad, require a plan in `plans/` before editing code
