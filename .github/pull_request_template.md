## What changed

<!-- Behaviour, SQL strings and bound values should match Rust sea-query 1.0.2. -->

## Upstream parity

- Rust scenarios run (same builder in Rust and Blood, Postgres/MySQL/SQLite where they differ):
- Exact SQL + bound values before and after:
- Deliberate divergence, if any (document it in README honest limits):

## Verification

- [ ] `blood pkg lock && blood pkg fetch`
- [ ] `blood check`
- [ ] `blood lint` (0 findings)
- [ ] `blood test`
- [ ] `blood run sea_query.examples.shop_queries.main`
- [ ] Test added for every behaviour change, asserting exact SQL
- [ ] CHANGELOG entry under Unreleased
- [ ] Fake data only: no real credentials, connection strings, or personal details
