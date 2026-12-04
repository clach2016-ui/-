---
name: api-design
description: Design and build clean REST/JSON APIs - resource naming, HTTP methods, status codes, validation, errors, pagination and docs. Use when the user builds a backend, an API, endpoints, or "واجهة برمجية".
---

# API Design

## Resources & methods
- Plural nouns, no verbs: `GET /users`, `GET /users/42`, `POST /users`,
  `PATCH /users/42`, `DELETE /users/42`. Nest only one level: `/users/42/orders`.
- `GET` never changes data. `PUT` replaces, `PATCH` updates partially.

## Status codes
`200` OK, `201` Created, `204` No Content, `400` bad input, `401` not logged in,
`403` not allowed, `404` not found, `409` conflict, `422` validation failed,
`429` rate limited, `500` server bug.

## Requests & responses
- JSON, consistent naming (pick `snake_case` or `camelCase` and keep it).
- Validate every input at the edge (schema: zod, pydantic, joi...).
- One error shape everywhere:
  `{ "error": { "code": "validation_failed", "message": "...", "details": [...] } }`
- Never leak stack traces or internal details in errors.
- Pagination for lists: `?limit=20&cursor=...` and return the next cursor.
- Dates in ISO 8601 UTC.

## Security & ops
- Authentication (token/session) and an authorization check on **every** endpoint.
- Rate limiting on login and public endpoints; HTTPS only.
- Version the API (`/v1/`) once others depend on it.

## Deliver
Working endpoints, tests for the main paths and errors (see `write-tests`), and a short
docs table or an OpenAPI file with an example request/response per endpoint.
