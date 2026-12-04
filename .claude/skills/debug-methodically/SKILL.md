---
name: debug-methodically
description: Hypothesis-driven debugging - reproduce, isolate, form one hypothesis at a time, verify with evidence, then fix the root cause. Use when a bug, failing test, crash or "it doesn't work" is reported.
---

# Debug Methodically

Guessing and patching symptoms wastes time. Follow the loop below and keep notes.

## 1. Reproduce
- Get the exact command, input, error message and stack trace.
- Make the failure happen on demand. If you can't reproduce it, say so before changing code.

## 2. Isolate
- Shrink the failing case: smallest input, single test, fewest moving parts.
- If it used to work, use `git bisect` or compare against the last good version.

## 3. Hypothesize, one at a time
- Write down: "I think X happens because Y. If true, then Z should be observable."
- Pick the cheapest check that could prove the hypothesis *wrong*.

## 4. Verify with evidence
- Add logging, a breakpoint or an assertion; read the actual values.
- Don't trust your memory of how the code works; read it.

## 5. Fix the root cause
- Fix why it happened, not only where it surfaced.
- Add a regression test that fails before the fix and passes after.
- Never disable, skip or weaken a test to get green.

## 6. Report
- One paragraph: symptom, root cause (`file:line`), fix, how it was verified.
