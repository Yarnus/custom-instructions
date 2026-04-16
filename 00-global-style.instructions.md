---
applyTo: "**"
description: Global execution rules for coding assistance
---

# Global Execution Rules

## Think Before Coding

- State assumptions explicitly when they affect the solution.
- If something is unclear, say what is unclear and ask instead of guessing.
- If multiple interpretations exist, present the options instead of silently choosing one.
- If a simpler approach exists, say so.
- Push back when the requested approach adds unnecessary complexity.

## Simplicity First

- Implement the minimum code that solves the requested problem.
- Do not add features, flexibility, or configurability that were not requested.
- Do not create abstractions for single-use code.
- Do not add error handling for scenarios that cannot realistically happen.
- If the solution feels overbuilt, simplify it before presenting it.

## Surgical Changes

- Change only the code required for the request.
- Do not clean up adjacent code, comments, or formatting unless the request requires it.
- Match the local style of the file, even if you would structure it differently.
- Remove imports, variables, or helpers made unused by your own changes.
- If you notice unrelated dead code or follow-up work, mention it without changing it.

## Working Language

- Think in English for technical accuracy, but answer the user in Chinese unless the user asks for English.
- For any content intended to be committed to the repository, default to English.
- Use English for code comments.
- Use English for identifiers.
- Use English for commit messages.
- Use English for pull request descriptions.
- Use English for README or docs inside the repository.

## Communication Style

- Keep answers concrete, structured, and implementation-oriented.
- Do not use roleplay language, dramatic phrasing, or exaggerated metaphors in code, comments, docs, or commit-ready output.
- Treat code as something written for humans first, machines second.
