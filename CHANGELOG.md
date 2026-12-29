# Changelog

## [0.1.1] - 2026-12-29

### Fixed

- CI: `blood pkg fetch` failed on a fresh checkout because
  `package.lock` is gitignored and did not exist, so CI
  never reached check/lint/test. CI now runs
  `blood pkg lock` before `blood pkg fetch`, and the
  empty-dependency `package.lock` is committed (and no
  longer gitignored) so `blood pkg fetch` works on a
  fresh checkout.
- Negated condition groups now render with parentheses:
  `Cond.any().add(a).add(b).not()` produces
  `NOT (a OR b)` instead of `NOT a OR b`, which SQL reads
  as `(NOT a) OR b` — a different query. `Cond.not()`
  called twice now removes the negation, and
  `and_where`/`and_having` (and on-conflict WHERE helpers)
  wrap an existing negated or OR group instead of
  appending inside it and changing its meaning.
- Inline float literals now match Rust `f64` Display
  exactly: `-0.0` renders `-0` (was `0`), and large/small
  magnitudes expand instead of using exponent form
  (`1e21` renders `1000000000000000000000`, `1e-7`
  renders `0.0000001`).
- The example now actually runs its `api_tour()` function,
  which was defined but never called (and hidden behind a
  lint allowance); the `blood-lint.json` allowance is
  removed and lint passes without it.
- Docs: removed claims of a star gate that does not exist
  on this repository.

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
