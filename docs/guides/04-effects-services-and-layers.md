# 4. Effects, services, and layers

Blood makes external dependencies explicit through `needs` and plugs implementations in through `provide`. This project uses a service boundary for storage and a layer for SQLite.

## Declaring effects

A function lists services it needs and failures it can raise:

```blood
pub fn add(input: todo.domain.NewTodo) -> todo.domain.Todo
    needs { todo.store.TodoStore, std.sys.Clock }
    fails { todo.domain.TodoError }
```

- `add` needs `TodoStore` to persist the Todo and `std.sys.Clock` to obtain the current UTC time.
- `get`, `edit`, `delete`, `complete`, `undo`, and `list` need only `TodoStore`; they declare `fails { todo.domain.TodoError }`.
- `todo.sqlite.open_file` declares `needs { std.sys.Fs }` because reading and writing the database file uses the filesystem.

No service function opens files, reads environment globals, or constructs a database directly.

## The `TodoStore` service contract

[`store.blood`](../../store.blood) defines the storage boundary:

```blood
pub service TodoStore {
    fn create(title: str, description: Option<str>, categories: Vec<Category>, created_at: i64) -> Todo fails { TodoError }
    fn get(id: TodoId) -> Todo fails { TodoError }
    fn save(todo: Todo) -> () fails { TodoError }
    fn delete(id: TodoId) -> () fails { TodoError }
    fn list(filter: TodoFilter) -> Vec<Todo> fails { TodoError }
}
```

- `create` stores already validated values and returns the Todo with its assigned `TodoId` and `Open` Status.
- `get` fails with `NotFound` when the id is absent.
- `save` fully replaces mutable fields, preserves stored creation time, and fails with `NotFound` when the id is absent.
- `delete` permanently removes the Todo and fails with `NotFound` when the id is absent.
- `list` returns filtered Todos ordered by `TodoFilter.sort` (`Latest`, `Oldest`, or `Title`), applies Title substring and UTC creation-day filters with AND semantics, and maps storage problems to `Storage`.

The service depends on this contract, never on `bsqlite` or SQL. `todo.service.list` validates `created_on` as a real date and forwards `filter.sort` unchanged to `TodoStore.list`.

## Implementing the service with a layer

[`sqlite.blood`](../../sqlite.blood) provides `TodoStore.Sqlite`:

```blood
pub layer TodoStore.Sqlite(move db: bsqlite.Database): todo.store.TodoStore
    needs { std.sys.Fs } {
    let guarded: Mutex<bsqlite.Database> = Mutex.new(move db)
    defer close_guarded(move guarded)

    fn create(...) -> todo.domain.Todo fails { todo.domain.TodoError } { ... }
    fn get(...) -> todo.domain.Todo fails { todo.domain.TodoError } { ... }
    fn save(...) -> () fails { todo.domain.TodoError } { ... }
    fn delete(...) -> () fails { todo.domain.TodoError } { ... }
    fn list(...) -> Vec<todo.domain.Todo> fails { todo.domain.TodoError } { ... }
}
```

Key Blood constructs:

- **Layer state:** `guarded` binds when the layer is provided and is visible to every operation.
- **Linear resource:** `bsqlite.Database` is linear and must be consumed exactly once. `move db` transfers ownership into the layer.
- **Mutex guarding:** `Mutex.new(move db)` protects the database handle. Operations use `guarded.with(|mut d: bsqlite.Database| -> T { ... })`.
- **Cleanup:** `defer close_guarded(move guarded)` runs when the `provide` scope exits. `close_guarded` calls `Mutex.into_inner` and `bsqlite.Database.close`.
- **Capabilities:** the layer needs `std.sys.Fs` for bsqlite operations. The public service does not expose filesystem authority.

Each operation wraps helper failures into the domain error:

```blood
fn get(id: todo.domain.TodoId) -> todo.domain.Todo fails { todo.domain.TodoError } {
    guarded.with(|mut d: bsqlite.Database| -> todo.domain.Todo {
        let found = try {
            load_todo(mut d, id)?
        } catch {
            error => fail storage_error(error)
        }
        if found is .Some(todo) {
            todo
        } else {
            fail .NotFound
        }
    })
}
```

## Wiring layers with `provide`

Tests supply concrete layers around use-case calls:

```blood
let db = todo.sqlite.open_file(path)?
provide { std.sys.Clock.Test, todo.sqlite.TodoStore.Sqlite(move db) } {
    std.sys.Clock.Test.advance(std.time.seconds(1_700_000_000))
    let created = todo.service.add(todo.domain.NewTodo { title: "buy milk" })?
    let fetched = todo.service.get(created.id)?
    assert fetched == created
}
```

- `std.sys.Clock.Test` provides a controllable clock.
- `todo.sqlite.TodoStore.Sqlite(move db)` provides the storage layer.
- When the block ends, the layer's `defer` closes the database, even on failure paths.

`todo.service.complete` and `undo` reuse `TodoStore.get` and `TodoStore.save` through a private `set_status` helper. They do not add special storage operations, keeping the contract minimal.

## Wiring the CLI

`todo.main` declares Clock, Env, Fs, and Stdio and calls `todo.cli.run(std.os.args())`. Inside `todo.cli`, executable commands resolve the database path through the Env layer, open an existing initialized database through `todo.sqlite.open_initialized_file`, and run the service call inside a `TodoStore.Sqlite` layer:

```blood
let result: Result<todo.domain.Todo, Failure> = provide {
    todo.sqlite.TodoStore.Sqlite(move db_handle)
} {
    try {
        .Ok(todo.service.get(todo_id)?)
    } catch {
        error => .Err(map_todo_error(error, cmd_path))
    }
}
```

The CLI closes the linear database through the layer's cleanup on success and failure. `btd init` is the only command that creates parent directories and calls `todo.sqlite.open_file` to apply the schema. The CLI keeps output formatting and exit-code mapping at this boundary so `todo.service` and `todo.domain` never depend on CLI concepts.

## Why this design helps

- Service code reads like application behavior rather than SQL.
- Storage can change behind `TodoStore` without touching service or domain code.
- Effects (`Fs`, `Clock`, `TodoStore`) are visible in signatures and supplied at the root or in tests.
- Linear resources are closed deterministically through layer cleanup and `errdefer`.

See `blood guide effects` and `blood guide concurrency` for more on Blood services, layers, and mutexes.

## Where to read next

- [SQLite and bsqlite](05-sqlite-and-bsqlite.md)
- [Testing and verification](06-testing-and-verification.md)
- [CLI and output](08-cli-and-output.md)
