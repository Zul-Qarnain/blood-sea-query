# Changelog

## [0.1.0] - 2026-12-29

- Initial Blood port of Rust `sea-query` 1.0.2 (pilot #8 of
  the Rust to Blood series).
- Select/insert/update/delete builders with expressions,
  conditions, joins, group/having, order/limit/offset,
  distinct, unions, CTEs, on-conflict, returning and row
  locks.
- Postgres, MySQL and SQLite dialects with Rust-identical
  quoting, placeholders, escaping and value binding order;
  `build` (SQL + bound values) and `to_string` (inline).
- Pure Blood, `caps: []`, pinned to Blood 0.0.26.
