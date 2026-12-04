---
name: code-review
description: Review code changes for bugs, readability and maintainability, and report findings ranked by severity. Use when the user asks to review code, a diff, a PR, or "راجع الكود".
---

# Code Review

## Steps
1. Get the change: `git diff` / `git diff main...HEAD`, or the files the user names.
2. Read enough surrounding code to understand intent. Don't review lines in isolation.
3. Check, in this order:
   1. **Correctness** - logic errors, off-by-one, null/undefined, wrong conditions,
      unhandled errors, race conditions, edge cases (empty, large, unicode).
   2. **Security** - see the `security-check` skill.
   3. **Data & API** - breaking changes, migrations, backwards compatibility.
   4. **Tests** - are the new behaviours tested? Do the tests actually assert something?
   5. **Readability** - naming, function size, duplication, dead code.
4. Verify each finding before reporting it: trace the code path, or run it.

## Report format
For each finding, most severe first:
- **[critical | major | minor | nit]** `file:line` - what is wrong, a concrete failing
  scenario, and a suggested fix.

End with a one-line verdict. If nothing is wrong, say so plainly; don't invent issues.
