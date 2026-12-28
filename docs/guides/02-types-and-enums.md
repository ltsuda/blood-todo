# 2. Types and enums

The domain lives in [`domain.blood`](../../domain.blood). It models the to-do application with small, named Blood types rather than loose primitives.

## Opaque identifiers

```blood
@derive(Copy, Eq, Ord, Hash, Show)
pub struct TodoId {
    priv value: i64
}

pub fn TodoId.from_i64(value: i64) -> TodoId {
    TodoId { value }
}

pub fn TodoId.to_i64(id: TodoId) -> i64 {
    id.value
}
```

- `TodoId` wraps the SQLite integer identifier but keeps the field `priv`.
- Other modules construct or read the raw integer only through `from_i64` and `to_i64`.
- `@derive(Copy)` makes passing a `TodoId` cheap and non-consuming.
- `Eq` supports equality checks, while `Ord`, `Hash`, and `Show` are available for tests, maps, and formatting.

## Closed enums

`Status`, `Category`, and `TodoSort` represent finite domain sets:

```blood
@derive(Copy, Eq, Show)
pub enum Status {
    Open
    Completed
}

@derive(Copy, Eq, Ord, Hash, Show)
pub enum Category {
    Work
    Personal
    Home
    Health
    Finance
}

@derive(Copy, Eq, Show)
pub enum TodoSort {
    Latest
    Oldest
    Title
}
```

These enums have helper functions that convert between domain values and lowercase labels:

```blood
pub fn Status.label(status: Status) -> str
pub fn Status.from_label(label: str) -> Option<Status>
pub fn Category.label(category: Category) -> str
pub fn Category.from_label(label: str) -> Option<Category>
pub fn TodoSort.label(sort: TodoSort) -> str
pub fn TodoSort.from_label(label: str) -> Option<TodoSort>
```

`label` returns lowercase spellings such as `"open"`, `"work"`, and `"latest"`. `from_label` returns `.Some(...)` for a known label and `.None` for anything else, including case-mismatched labels. The SQLite adapter treats an unknown stored `Status` or `Category` label as malformed data instead of inventing a value; `TodoSort` selects list ordering rather than stored data.

## The Todo value

```blood
@derive(Eq, Show)
pub struct Todo {
    pub id: TodoId
    pub title: str
    pub description: Option<str>
    pub status: Status
    pub categories: Vec<Category>
    pub created_at: i64
}
```

- `description` uses `Option<str>` because a Description may be absent, present with text, or cleared.
- `categories` uses `Vec<Category>` with set semantics: duplicates are rejected during validation and the result is ordered in declaration order.
- `created_at` is UTC Unix seconds, provided by the service from `std.sys.Clock`.

`@derive(Eq, Show)` supports behavior tests that compare complete Todos and useful failure output.

## Inputs with defaults

The service takes purpose-built input structs. Defaults make partial input concise:

```blood
pub struct NewTodo {
    pub title: str
    pub description: Option<str> = .None
    pub categories: Vec<Category> = []
}

pub struct EditTodo {
    pub title: Option<str> = .None
    pub description: DescriptionEdit = .Keep
    pub categories: Option<Vec<Category>> = .None
}
```

- In `NewTodo`, `description` defaults to `.None` and `categories` to an empty list.
- In `EditTodo`, `title: Option<str>` means "replace it when `.Some`" while `.None` keeps the current Title. `categories: Option<Vec<Category>>` keeps when `.None` and replaces when `.Some`; `.Some([])` clears all Categories.

A tri-state enum distinguishes "leave unchanged" from "clear":

```blood
@derive(Eq, Show)
pub enum DescriptionEdit {
    Keep
    Clear
    Set(str)
}
```

`Keep` preserves the existing Description, `Clear` sets it to `.None`, and `Set(text)` trims and normalizes `text` the same way `NewTodo` does.

## List filters and ordering

```blood
pub struct TodoFilter {
    pub title_contains: Option<str> = .None
    pub created_on: Option<std.time.Date> = .None
    pub sort: TodoSort = .Latest
}
```

Both narrowing fields default to `.None`, and `sort` defaults to `.Latest`, so `TodoFilter {}` means "return all Todos, newest first". `created_on` uses `std.time.Date` from the standard library. `todo.domain.sort_todos(todos, sort)` applies the canonical ordering: `Latest` is creation time descending then `TodoId` descending, `Oldest` is ascending on both, and `Title` is case-insensitive Unicode Title ascending with latest-first tie-breaking.

## Ownership notes

Blood types without `@derive(Copy)` are affine: they move unless cloned. When constructing a Todo to return after inserting or saving, the adapter clones owned fields it still needs, for example:

```blood
todo.domain.Todo {
    id,
    title: title.clone(),
    description: description.clone(),
    status: todo.domain.Status.Open,
    categories: categories.clone(),
    created_at,
}
```

The `.clone()` calls are deliberate ownership duplication, not hidden reference counting. See `blood guide ownership` for the full rules.

## Where to read next

- Blood language guide: `blood guide language`
- Blood ownership guide: `blood guide ownership`
- [Validation and errors](03-validation-and-errors.md)
