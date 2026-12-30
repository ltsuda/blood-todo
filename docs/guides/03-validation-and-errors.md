# 3. Validation and errors

Invalid input and missing data are reported as domain failures, not panics. This layer lives in [`domain.blood`](../../domain.blood), with propagation through [`service.blood`](../../service.blood) and mapping in [`sqlite.blood`](../../sqlite.blood).

## One error enum

```blood
@derive(Eq, Show)
pub enum TodoError {
    EmptyTitle
    DuplicateCategory
    InvalidDate
    NotFound
    Storage {
        message: str
    }
}
```

Each variant describes a condition callers can handle:

- `EmptyTitle` — the Title is empty or whitespace-only after trimming.
- `DuplicateCategory` — a Category was supplied more than once.
- `InvalidDate` — a creation-day filter is not a real calendar date.
- `NotFound` — no Todo exists for the requested `TodoId`.
- `Storage { message }` — SQLite failed or stored data could not be decoded.

Tests and callers match variants, not message text. `Storage` keeps a human-readable `message` for diagnostics, but behavior is keyed on the `Storage` variant itself.

## Pure validation helpers

### Title

```blood
pub fn validate_title(raw: str) -> str fails { TodoError } {
    let title = raw.trim()
    if title.is_empty() {
        fail .EmptyTitle
    }
    title
}
```

The returned Title is always trimmed and non-empty.

### Description

```blood
pub fn normalize_description(raw: Option<str>) -> Option<str>
```

Present text is trimmed; blank text collapses to `.None`; absent input stays `.None`.

### Categories

```blood
pub fn canonical_categories(categories: [Category]) -> Vec<Category> fails { TodoError }
```

The helper first rejects any duplicate with `fail .DuplicateCategory`. It then walks the declaration order `Work`, `Personal`, `Home`, `Health`, `Finance`, keeping only Categories present in the input. Equivalent sets therefore compare identically regardless of input order.

### Calendar days

```blood
pub fn validate_date(day: std.time.Date) -> std.time.Date fails { TodoError }
```

This checks the day against `std.time.days_in_month(day.year, day.month)`. Leap days are accepted only in leap years; dates such as February 30 fail with `InvalidDate`.

## Where validation runs

- `todo.service.add` validates the Title, normalizes the Description, and validates/canonicalizes Categories before calling `TodoStore.create`.
- `todo.service.edit` validates only supplied replacements. Omitted Title/Categories keep the stored values, and `DescriptionEdit` chooses between keep, clear, or normalized set. Validation happens before `TodoStore.save`, so a failed edit does not change stored data.
- `todo.service.list` validates `created_on` before calling `TodoStore.list`.
- `todo.service.complete` and `undo` need no extra validation; the store reports `NotFound` for missing Todos.
- `todo.service.get` and `delete` propagate `NotFound` from the store.

## Failure propagation with `?`

Blood functions declare their failure set with `fails { ... }`. Inside a function, `?` unwraps a success or returns the failure to the caller:

```blood
let title = todo.domain.validate_title(input.title)?
let description = todo.domain.normalize_description(input.description)
let categories = todo.domain.canonical_categories(input.categories)?
```

The service functions declare `fails { todo.domain.TodoError }`. The `?` operator lets `EmptyTitle`, `DuplicateCategory`, `InvalidDate`, `NotFound`, and `Storage` flow through without boilerplate.

The SQLite adapter declares lower-level failures such as `fails { bsqlite.Error }` in private helpers. Near the layer boundary, errors are translated:

```blood
priv fn storage_error(error: bsqlite.Error) -> todo.domain.TodoError {
    todo.domain.TodoError.Storage { message: bsqlite.error_text(error) }
}
```

Malformed rows or unknown stored labels fail with `bsqlite.Error.Mismatch`; the layer maps that to `TodoError.Storage` as well. No `bsqlite` error type escapes the adapter.

## Testing failures with `try`/`catch`

`try`/`catch` is an expression in Blood. Tests use it to assert that an operation fails with a specific variant and fail loudly on anything unexpected:

```blood
let result = try {
    let _ = todo.service.get(todo.domain.TodoId.from_i64(42))?
    false
} catch {
    todo.domain.TodoError.NotFound => true,
    other => fail other,
}
assert result
```

- If the call unexpectedly succeeds, the `try` block evaluates to `false` and the assertion fails.
- If it fails with `NotFound`, the matching `catch` arm returns `true`.
- Any other error is rethrown by `other => fail other`.

The same pattern covers `EmptyTitle`, `DuplicateCategory`, `InvalidDate`, and `Storage` in the test suites. Unexpected failures are never swallowed.

## CLI error boundaries

`todo.cli` keeps core failures as `TodoError` and maps them to locked exit codes and messages. CLI usage refusals, such as invalid identifiers, invalid Categories, invalid dates, flag conflicts, and non-TTY delete without `--yes`, exit `2`. Domain failures (`EmptyTitle`, `DuplicateCategory`, `InvalidDate`, `NotFound`), storage failures, runtime I/O failures, and delete cancellation exit `1`. Human errors write to stderr; `--json` writes one compact error object to stderr. See [CLI and output](08-cli-and-output.md).

## Where to read next

- Blood effects and failures guide: `blood guide effects`
- [Effects, services, and layers](04-effects-services-and-layers.md)
- [CLI and output](08-cli-and-output.md)
