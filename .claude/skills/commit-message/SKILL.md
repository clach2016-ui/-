---
name: commit-message
description: Write a clear git commit message for the staged changes, following Conventional Commits. Use when the user asks to commit, or asks for a commit message.
---

# Commit Message

## Steps
1. Run `git diff --staged` (or `git diff` if nothing is staged) and read the whole diff.
2. Run `git log --oneline -10` to match the repository's existing style. If the repo
   already uses a different convention, follow the repo, not this skill.
3. Pick a type: `feat`, `fix`, `docs`, `refactor`, `test`, `perf`, `build`, `ci`, `chore`.
4. Write the message:

```
<type>(<optional scope>): <imperative summary, ≤ 72 chars, no period>

<body: WHY the change was made and what it affects, wrapped at 72 chars.
Skip the body for trivial changes.>

<footer: BREAKING CHANGE: ..., Closes #123>
```

## Rules
- The summary says what the commit does *when applied*: "add", not "added".
- The body explains *why*; the diff already shows *what*.
- One logical change per commit. If the diff mixes unrelated changes, suggest splitting it.
- Never include secrets, tokens or personal data in the message.
