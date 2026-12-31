# sea_query for Blood

[![BloodPkg](https://bloodpkg.org/badge/zul-qarnain/blood-sea-query.svg)](https://bloodpkg.org/pkg/zul-qarnain/blood-sea-query/)

A dynamic SQL query builder for Blood, ported from the Rust
crate [`sea-query`](https://crates.io/crates/sea-query)
1.0.2 (SeaQL). Build SELECT / INSERT / UPDATE / DELETE
queries with a fluent builder and render them for
**Postgres**, **MySQL** or **SQLite** — either as SQL plus
bound values (`build`) or as one inline string
(`to_string`). SQL output mirrors the Rust crate exactly
for the covered features, including its quirks.

This is pilot #8 of the Rust to Blood series: faithful
Blood ports of well-known Rust crates, one at a time.
Blood already ships database execution packages (`sql`,
`bsqlite`, `pg`); this package is the builder layer above
them. It is pure string building: `caps: []`, no database
connection, no I/O. Hand `Built.sql` and `Built.values` to
your driver of choice.

## Install

```sh
blood pkg add github:Zul-Qarnain/blood-sea-query@v0.1.1 --name sea_query
blood pkg lock
```

Or from the [blood.supply registry](https://blood.supply/registry/#/zul-qarnain/sea_query):

```sh
blood pkg add zul-qarnain/sea_query
blood pkg lock
```

No caps or grants lines are needed: this package asks for nothing.

## Usage

```blood
let q = sea_query.select()
    .columns(["id", "name", "price"])
    .from("products")
    .and_where(sea_query.col("category").eq(sea_query.text_value("fruit")))
    .and_where(sea_query.col("price").lte(sea_query.int_value(500)))
    .order_by("price", .Asc)
    .limit(20)

let built = q.build(.Postgres)?
// built.sql:
//   SELECT "id", "name", "price" FROM "products"
//   WHERE "category" = $1 AND "price" <= $2
//   ORDER BY "price" ASC LIMIT $3
// built.values: [Text("fruit"), Int(500), UInt(20)]

let inline = q.to_string(.Sqlite)?
// SELECT "id", "name", "price" FROM "products"
// WHERE "category" = 'fruit' AND "price" <= 500
// ORDER BY "price" ASC LIMIT 20
```

Prefer `build` for anything user-supplied: values travel
separately and can never break out of the SQL. `to_string`
inlines escaped literals (same escaping as the Rust crate)
and is meant for logging, debugging and DDL-style use.

Run the example (fake shop data, Postgres + SQLite):

```
blood run sea_query.examples.shop_queries.main
```

## API summary

Builders: `sea_query.select()`, `insert()`, `update()`,
`delete()`, each with `build(dialect)` and
`to_string(dialect)`, both `fails { sea_query.Error }`.

- **Select**: `column(s)`, `column2`, `asterisk`, `expr`,
  `expr_as`; `distinct`, `distinct_on`; `from`, `from_as`,
  `from_schema`, `from_subquery`; `join` / `join_as` /
  `inner_join` / `left_join` / `right_join` /
  `full_outer_join` / `cross_join`; `and_where`,
  `cond_where`; `group_by_col(s)`, `group_by_expr`;
  `and_having`, `cond_having`; `order_by`,
  `order_by_expr`, `order_by_with_nulls`; `limit`,
  `offset`; `union` (union/intersect/except, distinct/all);
  `with_cte`, `with_cte_cols`, `recursive`;
  `lock_exclusive`, `lock_shared`.
- **Insert**: `into_table`, `into_schema_table`,
  `column(s)`, `values(row)` (fails with
  `Error.ValuesMismatch` on a wrong-width row),
  `select_from`, `on_conflict`, `returning_col`,
  `returning_all`. `OnConflict`: `column(s)`,
  `do_nothing`, `update_column(s)`, `value`,
  `target_and_where`, `action_and_where`.
- **Update**: `table`, `value`, `values`, `from`,
  `and_where`, `cond_where`, `order_by`, `limit`,
  `returning_col`, `returning_all`.
- **Delete**: `from_table`, `and_where`, `cond_where`,
  `order_by`, `limit`, `returning_col`, `returning_all`.
- **Expressions**: `col`, `col2` (qualified), `asterisk`,
  `value`, `int`, `text`, `exists`, `subquery`, `case`;
  comparisons `eq`/`equals`, `ne`/`not_equals`, `gt`,
  `lt`, `gte`, `lte` (plus `_expr` forms), `like`,
  `not_like`, `between`, `not_between`, `between_expr`,
  `is_in`, `is_not_in`, `in_subquery`, `not_in_subquery`,
  `is_null`, `is_not_null`, `and`, `or`, `not`;
  arithmetic `add`, `sub`, `mul`, `div`, `modulo`
  (plus `_int` helpers); aggregates `max`, `min`, `sum`,
  `avg`; `count`, `count_distinct`, `lower`, `upper`,
  `char_length`, `coalesce`, `func` (custom name),
  `if_null`, `cast_as`, `case_when`, `case_else`.
- **Conditions**: `Cond.all()` / `Cond.any()` with `add`,
  `add_cond`, `not` — nested AND/OR groups. A negated
  multi-item group renders `NOT (a OR b)`; AND-ing another
  condition onto a negated or OR group wraps it instead of
  changing its meaning.
- **Values**: `Value` is `Null`, `Bool(bool)`, `Int(i64)`,
  `UInt(u64)`, `Float(f64)`, `Text(str)`, `Bytes(Vec<u8>)`,
  `Json(str)`, with helpers `null()`, `bool_value`,
  `int_value`, `uint_value`, `float_value`, `text_value`,
  `bytes_value`, `json_value`. This is a portable core set
  that maps directly onto driver parameter types; JSON is
  carried as text.

## Dialects

| | Postgres | MySQL | SQLite |
|---|---|---|---|
| Identifier quote | `"name"` | `` `name` `` | `"name"` |
| Placeholder | `$1`, `$2`, … | `?` | `?` |
| String literal | `'…'`, `E'…'` when needed | backslash escapes | `''` doubling |
| Bytes literal | `'\x0102FF'` | `x'0102FF'` | `x'0102FF'` |
| On conflict | `ON CONFLICT … DO …` | `ON DUPLICATE KEY …` | `ON CONFLICT … DO …` |
| RETURNING | yes | silently dropped | yes |

Values bind in exact rendering order — subqueries, CTEs,
CASE arms, insert rows, on-conflict values, LIMIT and
OFFSET included. LIMIT/OFFSET are bound as `UInt` in
`build` and inlined as numbers in `to_string`, like Rust.

Quirks mirrored from Rust sea-query 1.0.2: a dotted plain
column name is one identifier (`"orders.id"` — use `col2`
for qualified); empty `IN` renders `1 = 2` (empty
`NOT IN` renders `1 = 1`); `EXISTS(SELECT …)` has no space
after `EXISTS`; union arms are parenthesised on
Postgres/MySQL but not SQLite; `DISTINCT ON` and row locks
are dropped (leaving Rust's spacing) on dialects that lack
them; repeated `returning_col` keeps only the last column;
empty builders produce the same invalid SQL Rust produces
(`SELECT FROM "t"`). One deliberate difference: Rust
*panics* on MySQL `FULL OUTER JOIN`; here it fails with
`Error.Unsupported("Mysql does not support FULL OUTER JOIN")`.

## Not ported (honest limits)

- Schema/DDL builders (create/alter/drop table, indexes,
  foreign keys).
- Window functions; `EXPLAIN`; index hints; table sampling.
- Derive macros / `Iden` enums — identifiers are strings.
- Raw-SQL / custom-expression escape hatches.
- Locking specific tables, `NOWAIT` / `SKIP LOCKED`.
- Postgres-specific operators, arrays, ranges, intervals,
  vectors, enum types.
- Feature value types (chrono/time, uuid, decimal, IP/MAC);
  `Value` is the portable core plus JSON text and bytes.
- Returning arbitrary expressions (columns and `*` only).

Full Rust API parity is not claimed; this is a faithful
core port. Tests assert exact SQL strings and bound values
captured from the Rust crate 1.0.2 across all three
dialects.

## Development

```
blood check
blood lint
blood test
blood run sea_query.examples.shop_queries.main
```

Pinned to Blood 0.0.26, `caps: []`. See CONTRIBUTING.md —
contributions are welcome; starring the repository is
appreciated but not required.

## Attribution

Ported from Rust `sea-query` 1.0.2 by SeaQL
(MIT OR Apache-2.0); see NOTICE. This Blood implementation
is MIT licensed; see LICENSE.
