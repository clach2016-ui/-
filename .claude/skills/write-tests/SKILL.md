---
name: write-tests
description: Write focused automated tests for existing or new code using the project's own test framework. Use when the user asks to add tests, "اكتب اختبارات", or before changing risky code.
---

# Write Tests

## Steps
1. Find the existing test setup: look for `jest`/`vitest` in `package.json`, `pytest`, `go test`,
   `cargo test`, etc. Follow the existing folder layout and naming. Add no new framework
   unless none exists (then pick the standard one for the language and say so).
2. List the behaviours to cover before writing code:
   - the normal case
   - edge cases: empty, zero, null, very large, unicode/Arabic text
   - error cases: invalid input, failures from dependencies
3. One behaviour per test; name it after the behaviour ("returns 0 for an empty list").
4. Arrange → Act → Assert. Keep tests independent, with no shared mutable state.
5. Mock only external boundaries (network, time, filesystem), not the code under test.
6. Run the tests and show the result. A test that never failed proves nothing:
   check that it fails when the behaviour is broken.

## Rules
- Never weaken an assertion just to make a test pass. If the code is wrong, report it.
- Prefer a few meaningful tests over many shallow ones.
