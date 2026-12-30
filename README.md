# blood-todo

A to-do app written in [Blood](https://blood-lang.org), built as a study project for learning software development and the Blood programming language.

> [!WARNING]
> This project is for learning and experimentation only. It is **not intended for real or production usage**. Blood is pre-alpha, and the project's code, interfaces, and behavior may change without notice or backward-compatibility guarantees.

## Purpose

- Learn and practice Blood through a small, real application.
- Explore domain modeling, storage boundaries, SQLite persistence, effects and services, testing, and documentation in Blood.
- Record the learning journey in settings such as [`GLOSSARY.md`](GLOSSARY.md) and the learning guides under [`docs/guides/`](docs/guides/).

## Current status

The `todo` package implements the core Todo library and the local `btd` CLI, pinned to Blood `0.0.27` with locked dependencies. The core covers the Todo domain, a `TodoStore` storage boundary, a SQLite adapter built on `pkg/bsqlite`, and service use cases for adding, fetching, editing, deleting, completing, undoing, and listing Todos. The CLI runs in-process over `todo.service` and `TodoStore.Sqlite` through the `todo.main` entry point and `todo.cli.run` seam.

The project does not include a TUI, HTTP API, server-backed client, in-memory store, or TLA+ model. Behavior-focused tests run against real temporary SQLite files and fixed clocks, pure domain tests include seeded property checks, and GitHub Actions runs the package verification gate.

## Architecture and module map

The package is layered so the domain and service depend on abstractions, not SQLite details:

```text
domain.blood        todo.domain   Todo types, inputs, filters, sorting, validation rules, TodoError
store.blood         todo.store    TodoStore service contract
sqlite.blood        todo.sqlite   open_file, open_initialized_file, and TodoStore.Sqlite adapter
service.blood       todo.service  add, get, edit, delete, complete, undo, list use cases
cli.blood           todo.cli      btd commands, parsing, database lifecycle, table and JSON output
main.blood          todo.main     executable entry delegating to todo.cli.run
domain_tests.blood  todo.domain   pure validation, sorting, and seeded property tests
sqlite_tests.blood  todo.sqlite   adapter initialization, persistence, sorting, malformed data, store edges
service_tests.blood todo.service  end-to-end use cases over real SQLite and fixed clocks
cli_tests.blood     todo.cli      in-process CLI behavior over captured stdio and real SQLite
```

Hexagonal architecture view:

```mermaid
graph TD
    Core{{"todo.domain<br/>Core model, validation,<br/>TodoError"}}
    Primary{{"todo.service<br/>Primary port:<br/>add, get, edit, delete,<br/>complete, undo, list"}}
    Secondary{{"todo.store.TodoStore<br/>Secondary port:<br/>create, get, save, delete, list"}}
    Adapter{{"todo.sqlite<br/>Adapter:<br/>open_file + open_initialized_file<br/>+ TodoStore.Sqlite"}}
    Bsqlite["pkg/bsqlite"]
    Db[("SQLite file")]
    Clock["std.sys.Clock"]
    Fs["std.sys.Fs"]
    Env["std.sys.Env"]
    Stdio["std.sys.Stdio"]
    Main["todo.main<br/>main.blood"]
    Cli{{"todo.cli<br/>cli.blood:<br/>commands, database lifecycle, output"}}
    Tests["blood test<br/>*_tests.blood"]

    Main --> Cli
    Cli --> Primary
    Cli --> Adapter
    Cli --> Clock
    Cli --> Fs
    Cli --> Env
    Cli --> Stdio
    Tests --> Primary
    Tests --> Cli
    Primary --> Core
    Primary --> Secondary
    Primary --> Clock
    Secondary --> Adapter
    Adapter --> Core
    Adapter --> Bsqlite
    Adapter --> Fs
    Bsqlite --> Db
```

- `todo.domain` has no SQLite, filesystem, HTTP, or UI dependencies. It defines `TodoId`, `Status`, `Category`, `Todo`, `NewTodo`, `EditTodo`, `DescriptionEdit`, `TodoSort`, `TodoFilter`, `TodoError`, and the pure validation and sorting helpers.
- `todo.store` defines the `TodoStore` service with `create`, `get`, `list`, `save`, and `delete`, all failing with `TodoError`.
- `todo.sqlite` implements `TodoStore.Sqlite` and the database open helpers, owns the linear `bsqlite.Database` through a `Mutex`, runs schema migrations through `PRAGMA user_version`, and maps storage failures to `TodoError.Storage`.
- `todo.service` is the primary use-case boundary. It gets time from `std.sys.Clock` and persists through `TodoStore`.
- `todo.main` is the executable entry point with Clock, Env, Fs, and Stdio capabilities; it forwards process arguments to `todo.cli.run`.
- `todo.cli` parses derived commands, validates input, resolves the database path, opens and closes the SQLite store layer per invocation, maps failures to locked exit codes, and renders human tables or compact JSON.

## Prerequisites

- **Blood `0.0.27`** installed and available as `blood` (the root `package.blood` pins the toolchain and `package.lock` records locked packages).
- **Clang 16+** for native builds and tests, plus **`lld`** on Linux. On Ubuntu 24.04:

  ```sh
  sudo apt-get update
  sudo apt-get install --yes clang lld
  ```

- No external database server is needed: `pkg/bsqlite` is a pure-Blood SQLite engine and tests use temporary SQLite files.

Generated Blood state such as `.blood/` is ignored by git, and the local `btd` build artifact at `/btd` is ignored as well. Current Blood stores default to the user cache rather than the project directory.

## Quickstart

```sh
blood pkg fetch
blood check
blood lint
blood test
blood test --engine vm domain_tests.blood
blood build todo.main -o btd
./btd --version
```

- `blood check` verifies resolution and types.
- `blood lint` reports source findings.
- `blood test` runs the full native suite, including file-backed SQLite, service, and CLI tests.
- `blood test --engine vm domain_tests.blood` runs the pure domain and property tests on the VM engine.
- `blood build todo.main -o btd` builds the CLI, and `./btd --version` prints `btd 0.1.0`.

## CLI

`btd` is built from the `todo.main` entry point and calls `todo.service` in-process over `TodoStore.Sqlite`. Initialize the database before using the other commands:

```sh
./btd init
./btd create "Buy milk" -d "Get 2%" -c health -c home
./btd list --sort title
./btd complete 1
```

Commands:

- `init` creates missing parent directories and initializes the SQLite schema. Running it again preserves existing Todos.
- `create <TITLE> [-d|--description <TEXT>] [-c|--category <CATEGORY>]...` adds a Todo.
- `get <ID>` shows one Todo.
- `list [--filter <SUBSTRING>] [--on <YYYY-MM-DD>] [--sort latest|oldest|title]` lists matching Todos.
- `delete <ID> [-y|--yes]` confirms and deletes a Todo.
- `edit <ID> [-t|--title <TITLE>] [-d|--description <TEXT>] [--clear-description] [-c|--category <CATEGORY>]... [--clear-categories]` updates a Todo.
- `complete <ID>` and `undo <ID>` change Status idempotently.

Global options `--db <PATH>` and `--json` are accepted before or after the subcommand. `-h`/`--help` prints root or subcommand help, and `-V`/`--version` prints `btd 0.1.0`. Non-init commands require an already initialized database and do not create directories or files; when it is missing they fail with `database not initialized; run btd init`.

Database path resolution uses `--db <PATH>` over non-empty `BTD_DB` over non-empty absolute `XDG_DATA_HOME/btd/todos.db` over `~/.local/share/btd/todos.db`. Paths are used verbatim. An empty `--db` value is a usage error, and an unresolved home directory is an `io_error`.

Exit codes are `0` for success, help, and version; `2` for CLI usage failures; and `1` for domain, storage, I/O, and delete cancellation failures. Human mode prints the shared Todo table or `No todos found.`. `--json` prints compact Todo objects, arrays, and delete or init responses, with JSON errors on stderr. Delete prompts on a terminal unless `-y` or `--yes` is given; non-interactive deletion requires `--yes`. See the [CLI and output guide](docs/guides/08-cli-and-output.md) for the full contract.

## Domain behavior

The project vocabulary is defined in [`GLOSSARY.md`](GLOSSARY.md). In short:

- **Add:** Title is trimmed and must be non-empty; Description is trimmed and blank text becomes absent; Categories must be unique and are canonicalized to Work, Personal, Home, Health, Finance order. A new Open Todo gets a new `TodoId` and UTC Unix-second creation time from `std.sys.Clock`.
- **Get / edit / delete:** `get` and `edit` fail with `NotFound` for a missing Todo. `edit` changes only Title, Description (Keep, Clear, or Set), and Categories (keep, replace, or clear) while preserving `TodoId`, creation time, Status, and allowing edits on Open or Completed Todos. `delete` removes the Todo and its Category rows permanently.
- **Complete / undo:** `complete` sets Status to Completed and `undo` sets it to Open. Both are idempotent, returning the existing Todo unchanged when it is already in the target Status, and fail with `NotFound` when absent.
- **List:** returns Todos ordered by `TodoFilter.sort`, which defaults to `Latest` (creation time descending, then `TodoId` descending). `Oldest` reverses that order by creation time and `TodoId` ascending; `Title` sorts case-insensitively by Unicode-lowercased Title ascending using Blood's bytewise comparison, breaking ties newest-first by creation time and then `TodoId`. Optional filters combine with AND semantics: a case-insensitive Title substring (empty matches all) and a UTC creation day (impossible dates fail with `InvalidDate`).
- **Failures:** invalid input fails with `EmptyTitle`, `DuplicateCategory`, or `InvalidDate`; missing Todos fail with `NotFound`; storage and malformed stored data fail with `Storage { message }`. Callers match error variants rather than parsing messages.

## Learning guides

The guides are grounded in the implemented package:

1. [Packages and modules](docs/guides/01-packages-and-modules.md) — package manifest, locked dependencies, namespaces, files, and visibility.
2. [Types and enums](docs/guides/02-types-and-enums.md) — opaque IDs, closed enums, structs with defaults, and ownership.
3. [Validation and errors](docs/guides/03-validation-and-errors.md) — domain rules, `TodoError`, `?`, `try`/`catch`, and error boundaries.
4. [Effects, services, and layers](docs/guides/04-effects-services-and-layers.md) — `needs`, `fails`, `provide`, `TodoStore`, and the SQLite layer.
5. [SQLite and bsqlite](docs/guides/05-sqlite-and-bsqlite.md) — schema, migrations, transactions, row mapping, filtering, and error mapping.
6. [Testing and verification](docs/guides/06-testing-and-verification.md) — behavior tests, VM vs native, fixed clocks, temp files, and seeded properties.
7. [Workflow commands](docs/guides/07-workflow-commands.md) — inner loop, finish gate, CLI build, generated state, and the GitHub Actions CI workflow.
8. [CLI and output](docs/guides/08-cli-and-output.md) — derived commands, validation, service dispatch, database lifecycle, table and JSON output, exit codes, delete confirmation, and in-process CLI testing.

## CI

GitHub Actions runs on pull requests, pushes to `main`, and manual dispatch. The `Package checks` job uses `ubuntu-24.04`, installs Clang and `lld`, sets up Blood via `anomalyco/blood/.github/actions/setup-blood@v0.0.27`, runs `blood pkg fetch`, and then runs `blood check`, `blood lint`, `blood test`, the VM domain tests, `blood build todo.main -o btd`, and a `./btd --version` smoke check expecting `btd 0.1.0`. The workflow has read-only `contents` permission, a 15-minute timeout, and concurrency cancellation. See the [workflow commands guide](docs/guides/07-workflow-commands.md) for details.

## License

MIT. See [`LICENSE`](LICENSE). Third-party skill notices are in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
