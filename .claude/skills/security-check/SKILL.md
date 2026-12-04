---
name: security-check
description: Check code for common security vulnerabilities (OWASP Top 10 style) - injection, secrets in code, broken auth, XSS, unsafe deserialization. Use when the user asks for a security review, "هل الكود آمن؟", or before deploying something public.
---

# Security Check

Report only real, reachable issues with a concrete exploit path. No generic advice lists.

## Checklist
- **Secrets**: API keys, passwords, tokens in code, config or git history
  (`git log -p | grep -iE "api[_-]?key|secret|password|token"`). Move them to env vars.
- **Injection**: SQL built with string concatenation, shell commands with user input,
  `eval`/`exec`, template injection. Use parameterized queries and argument arrays.
- **XSS**: user input rendered as HTML (`innerHTML`, `dangerouslySetInnerHTML`, `|safe`).
- **Auth & access**: missing permission checks, IDs taken from the request without
  checking ownership (IDOR), weak password hashing (use bcrypt/argon2, never MD5/SHA1).
- **Input validation**: file uploads (type, size, path traversal `../`), redirects to
  user-supplied URLs, SSRF.
- **Dependencies**: run `npm audit`, `pip-audit` or the equivalent for known CVEs.
- **Config**: debug mode in production, permissive CORS (`*` with credentials),
  missing HTTPS, verbose error messages that leak internals.

## Report
Per issue: severity, `file:line`, how an attacker would exploit it, the fix.
Fix critical issues immediately if the user agrees.
