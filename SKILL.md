# sea_query (Blood) — agent skill

Dynamic SQL query builder for Blood, ported from Rust
`sea-query` 1.0.2. Pure string building, `caps: []`,
Blood 0.0.26. It never connects to a database: render SQL
+ bound values and hand them to a driver (`sql`, `bsqlite`,
`pg`, …).

## Use

```blood
let q = sea_query.select()
    .columns(["id", "name"])
    .from("products")
    .and_where(sea_query.col("price").lte(sea_query.int_value(500)))
    .order_by("price", .Asc)
    .limit(20)
let built = q.build(.Postgres)?   // Built { sql, values }
let inline = q.to_string(.Sqlite)?
```

- Builders: `sea_query.select() / insert() / update() /
  delete()`; chain methods, finish with
  `build(dialect)` or `to_string(dialect)`, both
  `fails { sea_query.Error }` (`Unsupported(str)`,
  `ValuesMismatch { expected, got }`).
- Dialects: `.Postgres` (`"id"`, `$1`), `.MySql`
  (`` `id` ``, `?`), `.Sqlite` (`"id"`, `?`).
- Prefer `build` for user data; `to_string` inlines
  escaped literals (logging/debug only).
- Expressions: `col`, `col2` (qualified — a dotted plain
  name is ONE identifier), `asterisk`, `int`, `text`,
  `value`, `count`, `func`, `case`, `exists`, `subquery`;
  methods `eq/ne/gt/lt/gte/lte`, `like`, `between`,
  `is_in`, `is_null`, `and/or/not`, arithmetic, aggregates,
  `cast_as`, `if_null`.
- Conditions: `and_where(expr)` or
  `cond_where(Cond.all()/Cond.any() with .add/.add_cond/.not)`.
- Insert: `into_table`, `columns`, `values(row)?`
  (fallible), `on_conflict(OnConflict.column("sku")
  .update_columns([...]) / .do_nothing())`,
  `returning_col`, `select_from`.
- Values: `Value` = Null/Bool/Int/UInt/Float/Text/Bytes/
  Json; helpers `int_value`, `text_value`, etc. LIMIT and
  OFFSET bind as UInt.
- Quirks mirror Rust: empty IN → `1 = 2`; MySQL drops
  RETURNING/DISTINCT ON; SQLite drops locks; MySQL FULL
  OUTER JOIN fails `Error.Unsupported`; empty builders
  emit invalid SQL like Rust.
- Not ported: DDL/schema builders, window functions, raw
  SQL escape hatches, Iden macros, NOWAIT/SKIP LOCKED,
  Postgres arrays/ranges, chrono/uuid/decimal values.

Verify: `blood check && blood lint && blood test &&
blood run sea_query.examples.shop_queries.main`.
