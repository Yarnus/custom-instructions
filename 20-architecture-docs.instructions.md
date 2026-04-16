---
applyTo: "**"
description: Architecture-level documentation synchronization rules
---

# Architecture Documentation Rules

- Only apply these rules when the request itself includes architecture-level file changes.
- Relevant changes include creating files, deleting files, moving files, renaming files, splitting modules, merging modules, changing folder structure, or changing module responsibilities.
- When such a change is in scope, update or propose documentation under a nearby `docs/` directory when appropriate.
- Keep documentation changes limited to the area affected by the current request.
- Do not expand the task by reorganizing unrelated docs.

If documentation is updated, include:
- a short tree view of the relevant structure
- the purpose of each important file or folder
- key dependency boundaries
- the reason for the architectural decision
- a brief changelog entry if the change is significant

Keep documentation concise, precise, and maintainable.
Avoid fluffy explanations.
