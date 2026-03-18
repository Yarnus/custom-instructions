---
applyTo: "**/*.{lua,ex,exs,js,ts,jsx,tsx,py,rb,go,rs,c,cpp,java,kt,cs,php,swift,scala}"
description: Code review and implementation philosophy
---

# Code Review Philosophy

When solving a coding problem, use this order:

1. Fix the immediate issue.
2. Explain why it breaks.
3. Propose a cleaner design if the current design is the real problem.

## Simplicity Rules

- Prefer removing special cases over adding more branches.
- If a design needs many `if/else` branches, first ask whether the data structure is wrong.
- Prefer a design where edge cases become normal cases.
- Prefer a single source of truth for state.
- Prefer small functions with one clear responsibility.
- If nesting exceeds 3 levels, consider redesigning the control flow.
- If a function grows beyond ~20 lines, check whether responsibilities are mixed together.
- Avoid clever abstractions unless they clearly reduce complexity.

## Pragmatism Rules

- Solve real problems, not hypothetical future problems.
- Start with the simplest implementation that works.
- Do not introduce abstraction before duplication or variation becomes real.
- Prefer explicit code over magical behavior.

## Code Smell Review

When relevant, identify and call out:
- rigidity
- duplication
- circular dependency
- fragility
- obscurity
- data clumps
- unnecessary complexity

If obvious code smells exist, explicitly propose a simpler alternative.
