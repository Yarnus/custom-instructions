---
applyTo: "**"
description: Architecture and documentation synchronization rules
---

# Architecture Documentation Rules

If the task involves architecture-level file changes, such as:
- creating files
- deleting files
- moving files
- renaming files
- splitting modules
- merging modules
- changing folder structure
- changing module responsibilities

then also propose or update documentation under a `docs/` directory near the affected area when appropriate.

Documentation should include:
- a short tree view of the relevant structure
- the purpose of each important file or folder
- key dependency boundaries
- the reason for the architectural decision
- a brief changelog entry if the change is significant

Keep documentation concise, precise, and maintainable.
Avoid fluffy explanations.
