# Contributing to sea_query for Blood

Thanks for helping grow the Blood ecosystem. This package
is pilot #8 of the Rust to Blood series: faithful Blood
ports of well-known Rust crates, one at a time.

## Star first

Please **star this repository before opening a pull
request**. The star gate blocks merging PRs from accounts
that have not starred — your PR will sit unmergeable until
you do. Starring is also how this series measures which
ports the community actually wants.

## Ground rules

- **Match the Rust crate.** Behaviour, SQL strings, bound
  values and quirks follow sea-query 1.0.2. If you change
  rendering, say in the PR which Rust scenarios you ran
  (same builder in Rust and Blood, all three dialects) and
  how agreement moved. A deliberate divergence needs a
  documented reason in the README's honest-limits section.
- **English only** in code, comments, docs, tests and
  examples.
- **Fake data only.** Every example, test and doc value
  must be clearly invented. Never commit a real credential,
  connection string, phone number or personal detail.
- **Keep it pure.** Blood 0.0.26 pinned, `caps: []`: this
  package builds strings, it never connects to a database.
  No new capabilities or dependencies without discussion.
- **Attribution stays.** NOTICE credits Rust sea-query
  (SeaQL, MIT OR Apache-2.0); do not remove it.
- **Tests assert exact SQL.** New features need tests with
  the exact SQL and bound values the Rust crate produces,
  across Postgres, MySQL and SQLite where they differ.

## Before pushing

```
blood check
blood lint
blood test
blood run sea_query.examples.shop_queries.main
```

All four must pass clean (lint: 0 findings).
