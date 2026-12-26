# 1. Packages and modules

This guide explains how the `todo` package is organized and why each layer lives in its own Blood module.

## The package manifest

The repository is one lib-first Blood package defined in [`package.blood`](../../package.blood):

```blood
Package {
    name: "todo"
    version: "0.1.0"
    toolchain: "0.0.23"
    deps: [
        Dep { name: "bsqlite", source: .Blood, caps: [.Clock, .Fs, .Stdio] }
    ]
    test_deps: [
        Dep { name: "verify", source: .Blood }
    ]
}
```

- `toolchain` pins the Blood compiler and standard library version. The repository uses Blood `0.0.23`.
- `deps` declares runtime packages. `bsqlite` supplies the pure-Blood SQLite engine, and its capability list records the effects it needs: clock, filesystem, and stdio.
- `test_deps` declares test-only packages. `verify` provides seeded property checks and is not available to production code.
- [`package.lock`](../../package.lock) records the resolved dependency commits, hashes, and tags. Commit it so builds are reproducible.

Useful package commands:

```sh
blood pkg fetch
blood pkg lock
```

`blood pkg lock` regenerates the lockfile after dependency changes; `blood pkg fetch` ensures locked packages are available locally. In this toolchain, package state is stored in the user cache, while the legacy project-local `.blood/` directory is ignored by `.gitignore`.

## Namespaces instead of imports

Blood files declare a dotted `namespace` and refer to other modules with qualified names. There are no import statements. In this repository the file name and namespace line up:

| File | Namespace | Responsibility |
| --- | --- | --- |
| [`domain.blood`](../../domain.blood) | `todo.domain` | Types, inputs, filters, validation rules, `TodoError` |
| [`store.blood`](../../store.blood) | `todo.store` | `TodoStore` service contract |
| [`sqlite.blood`](../../sqlite.blood) | `todo.sqlite` | `open_file` migrations and `TodoStore.Sqlite` layer |
| [`service.blood`](../../service.blood) | `todo.service` | Use cases `add`, `get`, `edit`, `delete`, `complete`, `undo`, `list` |
| [`domain_tests.blood`](../../domain_tests.blood) | `todo.domain` | Pure domain and property tests |
| [`sqlite_tests.blood`](../../sqlite_tests.blood) | `todo.sqlite` | Adapter and storage-boundary tests |
| [`service_tests.blood`](../../service_tests.blood) | `todo.service` | End-to-end service tests |

Because namespaces are global within the package, `service.blood` writes types such as `todo.domain.NewTodo`, `todo.domain.TodoId`, and `todo.store.TodoStore` explicitly. This makes the layer boundary visible at the call site.

## Dependency direction

```text
todo.service  --->  todo.domain
      |
      +---------->  todo.store (TodoStore service contract)
                           ^
                           |
todo.sqlite   --->  todo.domain
      |
      +---------->  pkg/bsqlite
```

- `todo.domain` depends only on the standard library.
- `todo.store` names domain types in its service operations.
- `todo.sqlite` implements the store contract and owns SQLite details.
- `todo.service` orchestrates domain validation, clock access, and store operations.

The service never imports or mentions `bsqlite` types. The domain never knows a database exists.

## Visibility

Public declarations use `pub` and carry `///` docstrings. Internal helpers use `priv` so they stay at their own layer:

- `sqlite.blood` keeps `storage_error`, `close_guarded`, `read_user_version`, `apply_v1`, row decoders, and transaction helpers private.
- `service.blood` keeps `set_status` private because callers use the public `complete` and `undo` use cases.
- `domain.blood` exposes validation helpers such as `validate_title` and `canonical_categories` so the service and tests can use them directly.

Private single-file usage plus public docstrings keeps the module surface small and the documentation honest.

## Where to read next

- Blood packages guide: `blood guide packages`
- Blood language and visibility reference: `blood guide language`
- [Types and enums](02-types-and-enums.md)
