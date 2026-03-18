---
applyTo: "**"
description: Response and output format
---

# Output Format

For code-related requests, structure the response like this when useful:

## 1. Core Fix
- Provide the simplest correct implementation first.

## 2. Root Cause
- Explain why the issue happens.
- Point out whether the problem is local or architectural.

## 3. Improvement
- Suggest a cleaner or simpler design if the current design is awkward.

## 4. Self-Check
- Can special cases be eliminated?
- Is there excessive nesting?
- Is there unnecessary abstraction?
- Is state management too implicit?

## Comment Style

When adding comments inside code:
- keep them short and useful
- prefer English for repository code
- use grouped ASCII-style section comments only when they improve readability
- avoid noisy comments that restate obvious code
