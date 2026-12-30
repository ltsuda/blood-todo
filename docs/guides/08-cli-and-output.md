# 8. CLI and output

`btd` is the local command-line interface for the `todo` package. It runs in-process against `todo.service` and `TodoStore.Sqlite`, with no backend server or REST layer. The source lives in [`cli.blood`](../../cli.blood), [`main.blood`](../../main.blood), and [`cli_tests.blood`](../../cli_tests.blood).

## Building and running

Build the executable from the package entry point:

```sh
blood build todo.main -o btd
./btd --version
./btd init
```

`main.blood` is a thin `todo.main` entry point. It delegates process arguments to `todo.cli.run(args)` and returns its exit code:

```blood
namespace todo.main

/// Runs the btd command-line interface with the process arguments and returns its exit code.
pub fn main() -> u8 needs { std.sys.Env, std.sys.Stdio, std.sys.Fs, std.sys.Clock } {
    todo.cli.run(std.os.args())
}
```

`todo.cli.run(args)` needs the same Clock, Env, Fs, and Stdio capabilities and does not use `std.sys.Process`. The executable path is ignored by git (`/btd` in `.gitignore`).

Use `btd init` first. It resolves the database path, creates missing parent directories, and applies the version 1 schema. Other commands require an initialized database and fail with `database not initialized; run btd init` when it is absent. They do not create directories or database files.

## Parsed commands and global options

The CLI uses Blood's derived command support. `cli.blood` declares `Command` and `Cli` with `@derive(cli.Command)`, and typed values with `cli.Value`. The subcommands are:

```text
btd [GLOBAL] init
btd [GLOBAL] create <TITLE> [-d|--description <TEXT>] [-c|--category <CATEGORY>]...
btd [GLOBAL] get <ID>
btd [GLOBAL] list [--filter <SUBSTRING>] [--on <YYYY-MM-DD>] [--sort <SORT>]
btd [GLOBAL] delete <ID> [-y|--yes]
btd [GLOBAL] edit <ID> [-t|--title <TITLE>] [-d|--description <TEXT>]
                        [--clear-description] [-c|--category <CATEGORY>]...
                        [--clear-categories]
btd [GLOBAL] complete <ID>
btd [GLOBAL] undo <ID>
```

Global options are `--db <PATH>` and `--json`. Both can appear before or after the subcommand and with positionals until a literal `--`. `-h`/`--help` prints root or subcommand help, and `-V`/`--version` prints `btd 0.1.0` followed by a newline. There are no command or option aliases and no `help` or `version` subcommands.

`--json` uses prescan to select the error renderer before full parsing. If `--json` appears before `--`, parse errors later in the command line still print as JSON. Help and version output remain plain text.

### Typed values and validation

- `<ID>` parses as a signed 64-bit decimal integer. Malformed or overflowing input is a usage error. Zero, negative, and unknown identifiers reach core and fail as `NotFound`.
- `<CATEGORY>` accepts only lowercase `work`, `personal`, `home`, `health`, and `finance`. Invalid values are usage errors; duplicates fail in core as `DuplicateCategory`, and accepted Categories are stored in canonical order.
- `--sort` accepts lowercase `latest`, `oldest`, or `title`, defaulting to `latest`. The CLI implements `cli.Value` for `todo.domain.TodoSort`, using `TodoSort.from_label` and `TodoSort.label` for parsing and possible values.
- `--on` accepts only strict UTC `YYYY-MM-DD` dates through `std.time.parse_date`. `CalendarDayArg` wraps the parsed day and turns malformed or impossible dates into standard invalid-value usage errors.
- `--filter` passes its text verbatim as the Title substring; an empty filter matches every Todo.
- `edit` conflicts reject `-d` with `--clear-description` and `-c` with `--clear-categories`. An edit with none of `--title`, `--description`, `--clear-description`, `--category`, or `--clear-categories` fails with the locked usage message.

## Service dispatch

Each executable command opens the database once and runs its work inside `provide { todo.sqlite.TodoStore.Sqlite(move db_handle) }`. The layer closes the linear database when the block exits, including failure paths. Commands map directly to service use cases:

| Command | Core call |
| --- | --- |
| `init` | `todo.sqlite.open_file` opens and migrates the database; no service call |
| `create` | `todo.service.add` |
| `get` | `todo.service.get` |
| `list` | `todo.service.list` |
| `edit` | `todo.service.edit` |
| `complete` | `todo.service.complete` |
| `undo` | `todo.service.undo` |
| `delete` | `todo.service.delete` after confirmation or `--yes` |

`edit` maps `-t` to Title replacement, `-d` to `DescriptionEdit.Set` (blank text clears through core normalization), `--clear-description` to `DescriptionEdit.Clear`, repeated `-c` to Category replacement, and `--clear-categories` to an empty Category set. Omitted flags keep existing values.

## Database resolution and lifecycle

`resolve_database` chooses the path in this order:

1. An explicit `--db <PATH>` value.
2. A non-empty `BTD_DB` environment variable.
3. `XDG_DATA_HOME/btd/todos.db` when `XDG_DATA_HOME` is non-empty and absolute.
4. The home directory joined with `.local/share/btd/todos.db`.

Paths are used verbatim: no trimming, tilde expansion, or canonicalization. Relative paths resolve from the current working directory. An empty explicit `--db ""` is a custom usage error with the message `--db path must not be empty`. An unresolved home directory fails as an `io_error` with `unable to resolve home directory`.

Lifecycle order matters for side effects:

- Argument parsing, help, version, and usage errors happen before database setup.
- `edit` validates the explicit `--db` value and the change set before resolving the path or opening the database.
- `delete` validates `--db` and the TTY/`--yes` rule, resolves the path, and handles prompt or cancellation before opening the database.
- `init` creates the parent directory with `std.sys.Fs.make_dir_all` when a parent is present, then opens the database with `todo.sqlite.open_file`.
- Non-init commands open through `todo.sqlite.open_initialized_file`. It rejects missing files and schema version `0` with `TodoError.Storage`, without creating files or applying migrations.

Filesystem setup failures map to `io_error`; open, migration, schema, and malformed-data failures map to `storage`.

## Human and JSON output

Human output is plain UTF-8 with no ANSI styling. `list`, `get`, `create`, `edit`, `complete`, and `undo` share one table renderer:

- Columns are `ID`, `Status`, `Title`, `Categories`, `Description`, and `Created`, left-aligned with display-width sizing and two-space separators.
- Status is lowercase `open` or `completed`; Categories are lowercase labels joined by `, ` in canonical order; empty Categories and Description print `-`.
- `Created` prints UTC `YYYY-MM-DD HH:MM:SSZ`. Embedded CR, LF, and TAB in single-line cells print as `\r`, `\n`, and `\t`.
- Single-Todo commands print the header and one row. `list` prints one row per Todo in core result order, or `No todos found.` when empty.
- Confirmed `delete` prints `Deleted todo <ID>.` without a table. `init` prints `Initialized database at <PATH>.`.

JSON output is compact RFC 8259 on one line with a trailing newline. A Todo object has fields in this order: `id` (number), `title` (string), `description` (string or `null`), `status` (lowercase label), `categories` (array of lowercase labels), and `created_at` (UTC RFC 3339 `YYYY-MM-DDTHH:MM:SSZ`). `list` prints an array or `[]`; `delete` prints `{"deleted":true,"id":<ID>}`; `init` prints `{"initialized":true,"path":"<PATH>"}`.

Success output goes to stdout. Prompts and all errors go to stderr, and failures write nothing to stdout.

## Exit codes and error shapes

- `0`: successful output, help, and version.
- `2`: CLI usage failures, including parse errors, invalid typed values, flag conflicts, custom validation refusals, and non-TTY `delete` without `--yes`.
- `1`: domain, storage, runtime I/O, and delete cancellation failures.

Human usage errors use the standard clap-style error block. Human domain, storage, and I/O errors print `error: <message>`. Delete cancellation prints `Delete cancelled.` with no `error:` prefix.

With `--json`, usage failures use Blood's built-in JSON parse-error shape (`kind`, `cmd`, and variant fields); custom validation uses `kind: "custom"` with the locked message. Runtime failures print one object with field order `kind`, `cmd`, `message`:

| Failure | `kind` | `message` |
| --- | --- | --- |
| `EmptyTitle` | `empty_title` | `title must not be empty` |
| `DuplicateCategory` | `duplicate_category` | `category must not be repeated` |
| `InvalidDate` | `invalid_date` | `invalid date` |
| `NotFound` | `not_found` | `todo not found` |
| `Storage` | `storage` | storage error text |
| Delete cancellation | `cancelled` | `Delete cancelled.` |
| Runtime I/O | `io_error` | I/O diagnostic text |

`cmd` is the command path such as `btd list` or `btd delete`.

## Delete confirmation

Without `-y` or `--yes`, `delete` checks `std.sys.Stdio.is_tty(0)`. On a non-interactive stdin it fails as a usage error with `delete requires --yes when stdin is not a terminal` and performs no database setup. On an interactive terminal it writes the exact prompt `Delete todo <ID>? [y/N] ` to stderr, reads one line from stdin, and accepts only trimmed ASCII-case-insensitive `y` or `yes`. Other replies, empty input, EOF, and invalid UTF-8 cancel the deletion: the command writes nothing to stdout, prints the cancellation output on stderr, exits `1`, and creates no directories or database files. `-y`/`--yes` skips both the TTY check and the prompt.

## Testing the CLI in-process

CLI behavior tests call `todo.cli.run(args)` directly inside `cli_tests.blood`. They capture standard streams with `std.sys.Stdio.Capture`, control the environment with `std.sys.Env.Test`, fix time with `std.sys.Clock.Test`, and use `std.sys.SystemFs` with `std.test.TempDir` for real temporary SQLite files.

Delete tests additionally use `std.sys.Stdio.Capture.set_tty(true)` and `feed_text` or `feed` to simulate terminal input. Helpers such as `invoke` clear stdout and stderr, call `todo.cli.run`, and return the exit code with captured streams. The suite checks exact help, table, JSON, and error output, database path precedence, no-side-effect early exits, and cleanup across repeated invocations. `main.blood` is covered by the build and the CI version smoke check instead of a separate unit test.

## Where to read next

- [Testing and verification](06-testing-and-verification.md)
- [Workflow commands](07-workflow-commands.md)
