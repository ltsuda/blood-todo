# 5. SQLite and bsqlite

The adapter in [`sqlite.blood`](../../sqlite.blood) uses `pkg/bsqlite`, a pure-Blood SQLite implementation declared in `package.blood` with capabilities `[.Clock, .Fs, .Random, .Stdio]`. Tests use real temporary SQLite files.

## Schema

Version 1 of the schema has normalized Todo and Category tables:

```sql
CREATE TABLE todos (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    title TEXT NOT NULL,
    description TEXT,
    status TEXT NOT NULL CHECK (status IN ('open', 'completed')),
    created_at INTEGER NOT NULL
);

CREATE TABLE todo_categories (
    todo_id INTEGER NOT NULL REFERENCES todos(id) ON DELETE CASCADE,
    category TEXT NOT NULL CHECK (category IN ('work', 'personal', 'home', 'health', 'finance')),
    PRIMARY KEY (todo_id, category)
);

CREATE INDEX idx_todos_created ON todos(created_at DESC, id DESC);
CREATE INDEX idx_todo_categories_todo ON todo_categories(todo_id);
```

- `AUTOINCREMENT` ensures deleted `TodoId` values are not reused.
- Absent Description is stored as `NULL`.
- Status and Category labels are lowercase strings mapped through domain helpers.
- The composite primary key prevents duplicate Categories per Todo.
- `ON DELETE CASCADE` supports removing Category rows when a Todo is deleted, and the delete helper also removes them explicitly inside its transaction.

## Opening and migrating

`open_file(path)` initializes or opens a database for `btd init` and tests. `open_initialized_file(path)` opens a database for the other CLI commands and requires an existing version 1 schema. The caller supplies the path; the adapter does not choose a default location or create parent directories.

```blood
pub fn open_file(path: str) -> bsqlite.Database
    needs { std.sys.Fs }
    fails { todo.domain.TodoError }

pub fn open_initialized_file(path: str) -> bsqlite.Database
    needs { std.sys.Fs }
    fails { todo.domain.TodoError }
```

Both share `open_database_at(path, initialize)`. `open_initialized_file` first checks that the file exists, then calls `open_database_at` with migrations disabled. Flow:

1. `bsqlite.Database.open_rw(path)` opens or creates the file. Failures map to `TodoError.Storage`.
2. `errdefer bsqlite.Database.close(move db)` closes the linear database if a later step fails.
3. `PRAGMA foreign_keys = ON` enables foreign keys for the connection.
4. `read_user_version` prepares `PRAGMA user_version`, reads it, finishes the linear statement, and checks the value.
5. Version `0` runs `apply_v1` inside `transaction_immediate` when migrations are enabled, creating tables and indexes and setting `PRAGMA user_version = 1`. With migrations disabled it fails with `TodoError.Storage` (`database not initialized; run btd init`).
6. Version `1` is a no-op, so reopening is idempotent.
7. Negative versions or versions above `1` fail with `TodoError.Storage`.

A missing file or version 0 passed to `open_initialized_file` also fails with `TodoError.Storage` without creating a file or applying migrations. The returned `bsqlite.Database` is linear and owned by the caller, which passes it into `TodoStore.Sqlite(move db)`.

## Reading rows

Private helpers decode bsqlite values:

- `required_i64`, `required_text`, and `optional_text` extract typed cells or fail with `bsqlite.Error.Mismatch`.
- `load_categories` reads a Todo's Category rows, parses labels through `Category.from_label`, and canonicalizes them. Unknown labels or duplicates become `Mismatch`.
- `decode_todo` maps one row into a domain `Todo`; unknown Status or Category labels and malformed cells become `Mismatch`.
- `load_todo` returns `.Some(todo)` or `.None`; the layer maps `.None` to `TodoError.NotFound`.
- The layer's `storage_error` maps any `bsqlite.Error` to `TodoError.Storage { message }`, including malformed data.

No `bsqlite` value or error escapes the adapter.

## Writes and transactions

`create`, `save`, and `delete` use immediate transactions:

- **Create:** inserts `todos` with Status `"open"`, reads `last_insert_rowid()` as the `TodoId`, inserts canonical Category rows, and returns the complete Todo.
- **Save:** updates Title, Description, and Status by id. It never updates `created_at`. If the update changes no row, it returns `NotFound`; otherwise it deletes and reinserts the Category rows.
- **Delete:** deletes the Todo's Category rows and then deletes the Todo row. If no Todo row changed, it returns `NotFound`.

Each transaction commits all changes together or rolls back on failure. `save` and `delete` return a boolean found flag from their helper, and the layer turns `false` into `TodoError.NotFound`.

## Listing and filtering

`list_todos` uses a hybrid execution strategy without changing the schema or `idx_todos_created`:

- **Latest and Oldest ordering:** `Latest` uses SQL `ORDER BY created_at DESC, id DESC`, and `Oldest` uses SQL `ORDER BY created_at ASC, id ASC`. Both can use the creation index, and the SQL order is preserved after rows are decoded and filtered in Blood.
- **Title ordering:** `Title` selects rows with no SQL `ORDER BY`, decodes them and applies the Blood-side Title filter, then orders the matches with the canonical `todo.domain.sort_todos(..., .Title)`. That uses `std.text.lower` and `std.text.cmp` instead of SQLite's ASCII-only case folding.
- **Creation day:** `TodoFilter.created_on` is converted to a UTC second range using `std.time.days_from_civil(day) * seconds_per_day` and `start + seconds_per_day`. SQL applies `created_at >= ?1 AND created_at < ?2` with `bsqlite.OwnedVal.Int` bindings.
- **Title substring:** matching runs in Blood after rows are read. A missing or empty substring matches all Todos; otherwise the check short-circuits `raw.is_empty()` and then uses `std.text.lower(todo.title).contains(std.text.lower(raw))`. This avoids SQLite `LIKE` case-folding and escaping differences.
- **AND semantics:** SQL narrows by day, then Blood skips rows that fail the title filter, so both criteria must match. Title ordering runs only after both filters have selected the matching Todos.

## Resource safety

The layer holds `Mutex<bsqlite.Database>` and runs each operation through `guarded.with`. `defer close_guarded(move guarded)` releases the mutex and closes the linear database when the provide scope exits. `errdefer` in `open_file` covers failures before the database is handed to a layer.

## Where to read next

- [Testing and verification](06-testing-and-verification.md)
- [CLI and output](08-cli-and-output.md)
- bsqlite package README in the locked package cache (`~/.cache/blood/pkgs/`)
