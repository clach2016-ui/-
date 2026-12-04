---
name: sql-database
description: Design database tables, write correct and efficient SQL queries, and explain them. Use when the user asks for a database, a table design, a SQL query, "قاعدة بيانات", or slow queries.
---

# SQL & Database

## Designing tables
- One table per thing (users, orders, products). Every table has a primary key `id`.
- Relations through foreign keys; many-to-many through a join table.
- Correct types: `INTEGER`, `NUMERIC(10,2)` for money (never float), `TIMESTAMP` with
  timezone, `TEXT`/`VARCHAR`. Use `NOT NULL`, `UNIQUE`, `CHECK` where they make sense.
- Add `created_at` / `updated_at`. Store Arabic text as UTF-8 (`utf8mb4` on MySQL).
- For beginners and small apps start with **SQLite** (no server to install).

## Writing queries
- Select only the needed columns, not `SELECT *`, in application code.
- Always use **parameterized queries** (`?` / `$1` / `%s`), never string concatenation.
- `UPDATE`/`DELETE` always with a `WHERE`; run the matching `SELECT` first to see
  which rows are affected, and ask before changing real data.
- Explain each query in plain words after writing it.

## Performance
- Index columns used in `WHERE`, `JOIN` and `ORDER BY`.
- Check with `EXPLAIN` / `EXPLAIN ANALYZE`; watch for full table scans and N+1 queries.
- Paginate large results (`LIMIT` + keyset/`OFFSET`).

## Changes to an existing schema
Write a migration (in the project's migration tool if it has one), make it reversible,
and never drop columns or tables with data without explicit approval.
