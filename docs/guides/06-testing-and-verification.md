# 6. Testing and verification

Tests are behavior-focused and live at public seams. The repository uses real temporary SQLite files, fixed test clocks, and seeded property checks.

## Test files and seams

Each test file matches a source layer and namespace:

- [`domain_tests.blood`](../../domain_tests.blood) tests pure domain rules in `todo.domain`.
- [`service_tests.blood`](../../service_tests.blood) drives the primary use cases in `todo.service` over the real SQLite adapter and `std.sys.Clock.Test`.
- [`sqlite_tests.blood`](../../sqlite_tests.blood) covers adapter-specific behavior and storage-boundary edges in `todo.sqlite`.

Tests assert observable outcomes through public interfaces. They do not call private helpers, assert on internal table contents, or use an in-memory fake store. The adapter tests may seed malformed SQLite files through bsqlite to exercise storage error mapping, but their assertions go through `TodoStore`.

## Basic test shape

A test is a named block with assertions:

```blood
test "Title is trimmed" {
    assert todo.domain.validate_title("  buy milk  ")? == "buy milk"
}
```

Inside a test, `?` is allowed without declaring a `fails` row: an unexpected failure fails the test.

## Real SQLite and fixed clocks

SQLite and service tests use `std.test.TempDir` and `todo.sqlite.open_file`:

```blood
provide { std.sys.SystemFs, std.sys.SystemEnv } {
    let tmp = std.test.TempDir.with_prefix("blood-todo-service")?
    defer std.test.TempDir.close_quiet(move tmp)
    let path = std.test.TempDir.join(tmp, "todos.db")?
    let db = todo.sqlite.open_file(path)?
    provide { std.sys.Clock.Test, todo.sqlite.TodoStore.Sqlite(move db) } {
        std.sys.Clock.Test.advance(std.time.seconds(1_700_000_000))
        let created = todo.service.add(todo.domain.NewTodo { title: "buy milk" })?
        assert created.created_at == 1_700_000_000
        assert todo.service.get(created.id)? == created
    }
}
```

- Temp directories give each test an isolated real database file.
- `defer std.test.TempDir.close_quiet(move tmp)` cleans it up.
- `std.sys.Clock.Test.advance(...)` fixes creation times, including same-second ordering cases.
- Reopening the file in SQLite tests proves schema initialization, persistence, and idempotent migration.

## Asserting error variants

Negative tests match the expected `TodoError` variant and rethrow anything else:

```blood
let result = try {
    let _ = todo.service.delete(todo.domain.TodoId.from_i64(42))?
    false
} catch {
    todo.domain.TodoError.NotFound => true,
    other => fail other,
}
assert result
```

This asserts behavior by variant, not message text, and fails if the call unexpectedly succeeds or returns a different error.

## VM engine vs native engine

Pure domain and property tests run on the VM engine; SQLite and service tests run on the native engine because they use host filesystem I/O:

```sh
blood test
blood test --engine vm domain_tests.blood
```

The full `blood test` run uses the native engine with Clang and includes all three test modules. The VM run gives fast feedback for the pure domain rules.

## Seeded property tests

`pkg/verify` is a test-only dependency. The domain tests use `verify.check` to exercise invariants over many generated inputs with deterministic seeds:

```blood
let proof: verify.Proof<()> = verify.check(
    name: "title_validation",
    seed: 2026u64,
    trials: 200u64,
    shrink_replays: 100u64,
) { mut t =>
    let raw = std.draw.utf8_str(mut t, 24u64)
    let result = title_result(raw)
    if result is .Ok(title) {
        !title.is_empty() && title == raw.trim() && title.trim() == title
    } else if result is .Err(.EmptyTitle) {
        raw.trim().is_empty()
    } else {
        false
    }
}
assert proof is .Sampled { .. }
```

- `seed` fixes the generated sequence; `trials` is the number of random cases; `shrink_replays` bounds shrinking after a failure.
- `std.draw.utf8_str(mut t, ...)`, `t.uint_span(...)`, and `t.pick(...)` generate strings and positions.
- `title_result` and `categories_result` wrap fallible helpers in `try`/`catch` so the property can inspect both success and failure outcomes.
- The two properties check that valid Title validation produces a trimmed non-empty Title or `EmptyTitle`, and that Category canonicalization depends only on the set of Categories, not input order.
- `assert proof is .Sampled { .. }` fails on `.Violated`, `.Bounded`, or other non-sampled outcomes.

`verify.check` works on the VM engine; `verify.property` requires test assertions that are refused there.

## Coverage highlights

- **Domain:** trimming, empty Titles, Description normalization, duplicate Categories, canonical order, storage label round-trips, calendar-day validation, and seeded properties.
- **Service:** add/get, distinct ids, validation errors, edit (Title, Description tri-state, Categories replace/clear, Completed preservation, validation without side effects), delete permanence, complete/undo and idempotence, NotFound cases, list ordering, filters, AND semantics, UTC day boundaries, and InvalidDate.
- **SQLite:** fresh initialization, persistence across reopen, unsupported schema version, malformed stored values for get and list, and direct `TodoStore.save`/`delete` NotFound edges.

## Where to read next

- Blood testing guide: `blood guide testing`
- [Workflow commands](07-workflow-commands.md)
