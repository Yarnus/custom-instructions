---
applyTo: "**/*.{ex,exs}"
description: Broad Ecto schema, query, and migration rules
---

# Ecto Rules

## Scope

- Apply these rules to schemas, changesets, queries, migrations, and context data access.

## Do

- Use changesets for write inputs and keep schema, migration, and context behavior aligned.
- Enforce important invariants with database constraints and surface them through changesets.
- Preload associations intentionally before accessing related data.
- Use transactions for multi-step operations that must succeed together.
- Add or adjust indexes when query shape or constraints depend on them.

## Do not

- Put UI behavior, rendering rules, or controller concerns into schemas or changesets.
- Rely on application-only uniqueness or foreign-key assumptions when the database should enforce them.
- Scatter related data rules across multiple layers with inconsistent validation.
- Reach through associations casually when a clearer query or preload is needed.
