---
name: refactor-safely
description: Improve code structure without changing behaviour - small steps, tests green after each step. Use when the user asks to clean up, refactor, simplify or "نظّف الكود".
---

# Refactor Safely

Refactoring changes the shape of the code, never its behaviour.

## Steps
1. **Safety net first.** Run the existing tests. If the code has none, write a few tests
   covering current behaviour (see the `write-tests` skill) before touching anything.
2. **Name the smell:** duplicated code, a function that is too long, unclear names,
   deep nesting, magic numbers, dead code.
3. **One small step at a time:** rename, extract function, inline, remove duplication,
   replace nesting with early returns. Run the tests after each step.
4. **Don't mix** refactoring with new features or bug fixes in the same change.
   If you find a bug, note it and ask.
5. **Summarize:** what changed, why it is better, and confirmation that tests still pass.

## Avoid
- Rewriting everything at once.
- Changing public APIs without saying so.
- "Clever" code that is shorter but harder to read.
