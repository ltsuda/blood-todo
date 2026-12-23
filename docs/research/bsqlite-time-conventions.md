# Research: Blood bsqlite/time/project conventions for todo app

- Date: 2026-12-23
- Scope: Blood v0.0.19 primary sources only (no app implementation).
- Sources (local, authoritative):
  - `~/.blood/toolchains/v0.0.19/share/skill/SKILL.md` (Blood skill; workflow, idioms, std cheat sheet)
  - `~/.blood/toolchains/v0.0.19/share/skill/pkg.sig` (generated index of public pkg APIs; includes `bsqlite`, `sql`, `sql.sqlite`/`sql.pg`, `time`)
  - `~/.blood/toolchains/v0.0.19/share/skill/std.sig` (std API index; includes `std.time`)
  - `blood --version` => `blood 0.0.19 (#5e13f0cd, store vintage #c0ae8ad1)`
  - `blood guide packages` (manifest/layout/caps/grants/`blood pkg` workflow)
  - `blood guide effects` (`needs`/`fails`/`provide`/`try`/`catch`/`defer`)
  - `blood guide ffi` (FFI/`allow_ffi` constraints)
  - `blood guide testing` (test layout/`blood test` flags)
  - `blood guide style` (naming/layout/doc/style idioms)
  - `blood guide list` (available guide topics)

## 1) `pkg/bsqlite` API shape (and when to prefer `pkg/sql`)

### What it is
`pkg.sig` header + package list (`blood guide packages`): `bsqlite`, `bsqlite.cabi` — "reads and writes SQLite 3 files, also from C and WebAssembly". It is a pure-Blood SQLite 3 engine (file-backed or in-memory), not a C SQLite binding in the high-level API.

### High-level types (from `pkg.sig`)
- `linear struct bsqlite.Database { ... }` (linear; must be closed/moved explicitly).
- `struct bsqlite.RowSet { pub columns: Vec<ColSpec>, pub rows: Vec<OutRow>, pub outcome: Outcome }`
  - `RowSet.len(r) -> u64`, `RowSet.is_empty(r) -> bool`
  - `RowSet.get(r, row) -> Option<view OutRow>`
  - `RowSet.cell(r, row, column) -> Option<view OwnedVal>`
- `struct bsqlite.OutRow { pub vals: Vec<OwnedVal>, pub keys: Vec<OwnedVal>, pub ord: u64, pub bytes: u64 }` (row values are `vals`).
- `struct bsqlite.Outcome { pub rows: u64, pub plan: Plan, pub peak_rows: u64, pub changes: i64 = 0, pub total_changes: i64 = 0, pub last_insert_rowid: i64 = 0, pub used_outer: bool = false, pub ran: bool = false }`
- `enum bsqlite.OwnedVal { Null, Int(i64), Real(f64), Text(Vec<u8>), Blob(Vec<u8>) }`
  - constructors/helpers: `OwnedVal.text(s: str) -> OwnedVal`, `OwnedVal.blob(data: [u8]) -> OwnedVal`, `OwnedVal.bool(v: bool) -> OwnedVal`
  - accessors: `is_null`, `as_i64() -> Option<i64>`, `as_f64() -> Option<f64>`, `as_str() -> Option<str>`, `as_blob() -> Option<[u8]>`, `as_bool() -> Option<bool>`
- `enum bsqlite.Error { Io, Truncated, Corrupt, InvalidHeader, Unsupported, Sql { at: u64 }, NotFound, Usage, Ambiguous, IntegerOverflow, ResourceLimit, Full, BrokenPipe, Busy, Constraint, Mismatch, Transaction }`
- `enum bsqlite.ConstraintKind { Check, ForeignKey, NotNull, PrimaryKey, Trigger, Unique, RowId, DataType }`
- `fn bsqlite.error_text(e: Error) -> str`

### Open / close
All file opens need `{ std.sys.Fs }` and fail `{ Error }` (per sig):
- `Database.open(path: str) -> Database needs { std.sys.Fs } fails { Error }` (read-oriented)
- `Database.open_rw(path: str) -> Database needs { std.sys.Fs } fails { Error }` (read/write)
- writer/scratch variants: `open_writer(path, scratch)`, `open_rw_trusted(path)`, `open_writer_trusted(path, scratch)` (+ `_with_key` variants taking `std.crypto.SipKey`)
- in-memory: `open_memory(image, access)`, `open_memory_rw()`, (+ `_with_key`) — also `needs { std.sys.Fs } fails { Error }` per sig
- close (consumes linear db): `Database.close(move db: Database) needs { std.sys.Fs }`

### Execute DDL / DML
- `Database.exec(mut db, sql: str) -> Outcome needs { std.sys.Fs } fails { Error }`
- `Database.exec_params(mut db, sql: str, params: [OwnedVal]) -> i64 needs { std.sys.Fs } fails { Error }` (returns affected-row count as `i64` per sig)
- `Database.returning(mut db, sql: str) -> RowSet needs { std.sys.Fs } fails { Error }`
- `Database.returning_params(mut db, sql: str, params: [OwnedVal]) -> RowSet needs { std.sys.Fs } fails { Error }`

### Prepared/bound params and query rows
- Parameter binding is expressed via `*_params` APIs taking `params: [OwnedVal]` (positional param values). No separate high-level prepare/bind/step object in the public high-level API shown; the low-level `cabi` exposes prepare/bind/step/finalize handles for C/FFI interop.
- Query: `Database.query(mut db, sql: str) -> RowSet needs { std.sys.Fs } fails { Error }`
- Query with params: `Database.query_params(mut db, sql: str, params: [OwnedVal]) -> RowSet needs { std.sys.Fs } fails { Error }`
- Row access pattern (from sig): iterate/index `0..rs.len()` then `rs.get(i)` -> `Option<view OutRow>` or `rs.cell(row, col)` -> `Option<view OwnedVal>`; read typed values with `OwnedVal.as_*()` / `is_null()`.
- RowSet also exposes `columns: Vec<ColSpec>` and `outcome`.

### Transactions
- `Database.transaction<T>(mut db, body: |mut Database| -> T from { body } fails E,) -> T needs { std.sys.Fs } fails { Error, E }`
- `Database.transaction_immediate<T>(...)` same signature.
- Body takes `mut Database` and may fail with app error `E`; transaction API also fails with `bsqlite.Error` (including `Transaction`).

### Metadata / state
- `changes(db) -> i64`, `total_changes(db) -> i64`, `last_insert_rowid(db) -> i64`
- `is_in_transaction(db) -> bool`, `is_poisoned(db) -> bool`, `last_constraint_kind(db) -> Option<ConstraintKind>`
- `set_busy_timeout(mut db, timeout: std.time.Duration)`

### Minimal CRUD shape (illustrative, based on sigs)
```blood
// package.blood: Dep { name: "bsqlite", source: .Blood } (and Fs cap available)
use bsqlite.{Database, OwnedVal};

fn run() -> () needs { std.sys.Fs } fails { bsqlite.Error } {
    let mut db = Database.open_rw("todo.db")?
    defer Database.close(move db)   // close needs { Fs }; see effects/linear notes

    db.exec("CREATE TABLE IF NOT EXISTS todos(id INTEGER PRIMARY KEY, title TEXT NOT NULL, done INTEGER NOT NULL)")?

    let n = db.exec_params(
        "INSERT INTO todos(title, done) VALUES(?1, ?2)",
        [OwnedVal.text("buy milk"), OwnedVal.Int(0)],
    )?
    let _id = db.last_insert_rowid()

    let rs = db.query_params(
        "SELECT id, title, done FROM todos WHERE done = ?1 ORDER BY id DESC",
        [OwnedVal.Int(0)],
    )?
    // rs.len(); rs.cell(row, col) -> Option<view OwnedVal>
    // or rs.get(row) -> Option<view OutRow> then row.vals[...]

    let _ = db.exec_params("DELETE FROM todos WHERE id = ?1", [OwnedVal.Int(_id)])?
    () // defer closes
}
```
Notes: this is a signature-derived sketch (not compiled here). Confirm exact `defer`/close error-handling shape against `blood guide effects` (`defer` cleanup on fallible paths) when implementing; `Database.close` requires `Fs` and returns `()` (no fail) per sig.

### `pkg/sql` and when to prefer it
`pkg/sql` (`pkg.sig`) provides a generic SQL layer:
- `service sql.Db` with `query_as/query_one/query_opt/scalar/exec/exec_script/returning_*` ops (needs `{ Db }`, fails `{ sql.Error }`).
- `Query`/`QueryBuilder`/`Template` builder, typed params (`ToVal`/`FromVal`), `Row`/`Table`/`Patch` derives, batch API (`sql.batch()`), migrations (`sql.migrate`), dialect caps (`Sqlite/Postgres/Mysql/Duckdb`), transaction helpers.
- Backends: `sql.pg.Open/Pooled` layers provide `sql.Db` for Postgres (`pkg.sig` shows `sql.pg.*`); `pkg` list also names `sql.sqlite` ("one interface for SQL databases, on `bsqlite` or `pg`").

**Prefer `bsqlite` directly** when: a single local SQLite file, small app, want direct/simple control over SQLite behavior, no need for dialect portability or Db-service abstraction. This matches the todo app's "SQLite adapter (`pkg/bsqlite`) + app/service layer" decision.
**Prefer `pkg/sql`** when: you want a dialect-generic/typed query layer, `Db` effect abstraction swappable across backends, derives/migrations/batch helpers, or Postgres support. (For this repo the map already chose bsqlite adapter; pkg/sql remains an option if a generic Db boundary is later desired.)

## 2) Time / timestamp support (`std.time` / `pkg/time`)

### `std.time` (from `std.sig`)
Core types:
- `struct std.time.Timestamp { ns: i64 }` (nanoseconds)
- `struct std.time.Date { year: i32, month: std.time.Month, day: std.time.Day }`
- `struct std.time.DateTime { date: std.time.Date, time: std.time.TimeOfDay }`
- `struct std.time.Duration { ns: i64 }`; `seconds(n:i64)`, `millis(n:i64)`, `nanos(ns:u64)`

Useful functions:
- `std.time.wall_ns() -> i64 needs { std.sys.Clock }`
- `std.time.utc(t: Timestamp) -> DateTime` (UTC conversion, pure)
- `std.time.at_offset(t: Timestamp, offset: i64) -> DateTime`
- `std.time.local(t: Timestamp) -> DateTime needs { std.sys.Clock } fails { std.sys.IoError }`
- `std.time.parse_rfc3339(s: str) -> Timestamp fails { std.Malformed }`
- `std.time.format_rfc3339(t: Timestamp) -> str`
- `std.time.date(year, month, day) -> Date fails { std.Malformed }`
- `std.time.days_from_civil(d: Date) -> i64` and `civil_from_days(n) -> Date` (civil day number; useful for day arithmetic/ranges)
- `std.time.add_days(d, n) -> Date`, `add_days_checked(...) -> Option<Date>`
- `std.time.parse_date/format_date/push_civil/format_civil` also available.

Clock service (`std.sig`): `std.sys.Clock` provides `wall() -> Timestamp`, `zone_offset(...)`, `sleep(...)`; test layers include `Clock.Fixed` / `Clock.Test` (`blood guide testing`).

### `pkg/time` (from `pkg.sig`)
Timezone package (IANA tz): `TimeZone.parse/load_from_dir/load_system`, `offset_at`, `date_time_at`, `resolve_civil`, etc. Depends on `std.time.DateTime/Timestamp`.

### Fit for todo `created_at` (Unix UTC timestamp integer)
- The map decision states: `created_at` is a Unix timestamp integer, UTC. Blood gives `Timestamp.ns: i64` and `wall_ns()`; there is no dedicated `unix_seconds()` helper in `std.time` sigs.
- Practical representation options (fact): store **Unix seconds as `i64`** (`wall_ns() / 1_000_000_000`) in SQLite INTEGER, or store ns. Seconds match the "Unix timestamp integer" wording; confirm unit when implementing.
- Reconstruct for display/filtering: build `Timestamp { ns: secs * 1_000_000_000 }` (mind integer type/overflow in Blood; i64 math) then `std.time.utc(ts)` for UTC `DateTime`.
- bsqlite binding for integer timestamps is natural: `OwnedVal.Int(i64)` / `as_i64()`.

### Fit for "created_on day (UTC)" filtering
- Pure UTC day comparison: `let dt = std.time.utc(ts); dt.date == target_date` (compare `Date` fields / construct target via `std.time.date(...)`).
- Range query form (SQLite-friendly): compute UTC day start/end as Unix-second bounds and filter `created_at >= start AND created_at < end`. Day math can use `days_from_civil`/`civil_from_days`/`add_days_checked` and then convert civil day to timestamp (or compare by date after selecting). Exact second-boundary construction should be done carefully (DateTime/TimeOfDay construction is explicit in std.time types).
- `pkg/time` is not required for UTC-only day filtering; it is relevant if local-timezone semantics are ever introduced.

## 3) Recommended package/module layout and workflow

### Layout / manifest (from `blood guide packages`, `blood guide style`, SKILL)
- Start: `blood new app` (or `--lib` / `--workspace`); minimal manifest is `Package { name: "app" }` (only `name` required).
- One `package.blood` per package; `workspace.blood` groups members (`members` required). For this repo: single package `todo` at root, lib-first (per map).
- Namespaces/folders: package name matches namespace/folder (`blood guide style`: "Package { name: \"ui.desktop\" } in pkg/ui/desktop matches namespace ui.desktop and the folder"). Internal subfolders keep parent namespace without a manifest.
- Source layout: `src/` modules (conventional; manifest can set `src`), tests as sibling `*_tests.blood` (`*_spec.blood`, `tests.blood`, inline `test` also work). `guide style`: "Tests use *_tests.blood in Batch \"tests\""; `guide packages`: "Put tests in a sibling foo_tests.blood..." and note batch behavior.
- App entry: `pub fn main() -> u8` is the exit status (SKILL). `entry` can be set in manifest for build targets.
- Visibility: bare items public today but mark exports/exported fields `pub`, hidden `priv` (guide style/SKILL). No stutter naming (SKILL "Naming").

### Docstring / comment conventions
- `///` doc comments for public items (map decision; SKILL says `//`/`///` only, `/* */` refused). SKILL also notes "no agent `//` comments (only `///` docstrings)" as a project rule in map context.
- `blood show --docs ...` surfaces docs (SKILL/guide packages).

### Workflow commands (from SKILL / guides)
- Inner loop: edit, then run `blood test` (SKILL: skip `check`/`lint` in inner loop; `test` checks selected tests & what they reach).
- Finish gate (once at end): `blood check` + `blood lint` (+ `blood build` for binaries). SKILL also shows `blood check && blood test && blood build app.main -o ./demo`.
- Useful commands: `blood new`, `blood test [-k ...] [--list] [--seed/--seeds]`, `blood check`, `blood lint [--fix]`, `blood build`, `blood map --sig ...`, `blood show --docs ...`, `blood pkg add/remove/...`.
- `blood guide std|packages|effects|ffi|testing|style|naming` for topic docs.

## 4) Constraints affecting a SQLite adapter (caps/grants/FFI/etc.)

- **Capabilities/effects:** bsqlite file APIs require `std.sys.Fs` (`needs { std.sys.Fs }` on open/exec/query/close/etc. in sig). Therefore the adapter/use cases that call bsqlite must have Fs available (propagate `needs { std.sys.Fs }` or be provided at root). `blood guide packages`: capabilities can be left out (defaults to what `needs` add up to) or restricted via `caps`; external deps get nothing by default and may need `Dep { caps }` / `Grant`.
- **Manifest deps:** add bsqlite as Blood package dep, e.g. `Dep { name: "bsqlite", source: .Blood }` (guide packages). `blood pkg add bsqlite` can emit manifest lines. Run `blood pkg lock` after dep changes as needed.
- **No FFI required for bsqlite:** bsqlite is a Blood package (`pkg/bsqlite`), pure Blood implementation; no `ffi:` manifest field / `allow_ffi` needed for normal use. (`bsqlite.cabi` exposes C ABI symbols, but that's for exporting/interop, not needed for an in-Blood adapter.)
- **Linear ownership:** `Database` is `linear struct`; it must be consumed (`Database.close(move db)`). Cleanup on failure paths should follow `defer`/`errdefer`/linear rules (`blood guide effects`: "Handle cleanup errors locally before returning a linear value..." / defer runs on structured exits, traps skip).
- **Error model:** bsqlite ops fail with `bsqlite.Error`; app/domain layer should map these to domain/storage errors (do not panic; map to typed errors per project rules).
- **Transactions:** use `transaction`/`transaction_immediate` with a closure taking `mut Database`; closure can fail with `E` and the API composes `Error, E`.
- **Time source capability:** getting current wall time uses `std.sys.Clock` (`std.time.wall_ns() needs { std.sys.Clock }`, `Clock.wall()` returns `Timestamp`). If adapter/service generates `created_at`, it needs Clock capability/plumbing (or accept timestamp as input for purity).

## Practical implications for the todo app (facts to carry forward)

- For `TodoId` backed by SQLite rowid/autoincrement: `last_insert_rowid() -> i64` and INTEGER PKs fit `i64` / `OwnedVal.Int`.
- For `created_at` as Unix UTC timestamp integer: prefer explicit unit (seconds) stored as `i64` via `OwnedVal.Int`; derive from `std.time.wall_ns()` / 1_000_000_000 under `Clock`.
- For `created_on` UTC-day filtering: compare UTC date (`std.time.utc`) or use integer day-range bounds; both derivable from `std.time` primitives.
- A small lib-first package can expose pure core/domain modules (no Fs/Clock/Db) and keep bsqlite + clock access in adapter/service layers, matching the map's layering decision. 

## Source pointers (for follow-up)

- bsqlite API index: `~/.blood/toolchains/v0.0.19/share/skill/pkg.sig` lines around `bsqlite.*` (Database/RowSet/OwnedVal/Error/Outcome/transaction/query/exec).
- sql abstraction index: same file, `sql.*`, `sql.sqlite.*`, `sql.pg.*`.
- std time index: `~/.blood/toolchains/v0.0.19/share/skill/std.sig` (`std.time.*`, `std.sys.Clock`).
- pkg time index: `pkg.sig` (`time.TimeZone*`).
- Guides: run `blood guide packages|effects|ffi|testing|style|naming|std` (toolchain v0.0.19).
