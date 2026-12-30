# 7. Workflow commands

This guide collects the commands used to develop, verify, and ship the core package.

## Prerequisites

- Blood `0.0.27` installed and available as `blood`.
- Clang 16+ and `lld` for native tests and builds. On Ubuntu 24.04:

  ```sh
  sudo apt-get update
  sudo apt-get install --yes clang lld
  ```

The package manifest pins the toolchain version and dependency capabilities. `package.lock` records locked packages.

## Fetching locked packages

```sh
blood pkg fetch
```

Run this after cloning or when dependencies change. `blood pkg lock` regenerates `package.lock` after manifest changes; commit the updated lockfile.

Generated Blood state is ignored by `.gitignore`:

```text
.blood/
/btd
```

With Blood `0.0.27`, default stores live in the user cache rather than a project-local `.blood/` directory, so the old project directory can safely be removed and is not committed.

## Inner loop

During development, run tests frequently:

```sh
blood test
blood test --engine vm domain_tests.blood
```

Use the VM command for fast iterations on pure domain rules and seeded property tests. The native `blood test` command runs all test modules, including real SQLite files, service tests, and CLI tests.

### CLI build and run

Build the executable and run it locally:

```sh
blood build todo.main -o btd
./btd --version
./btd init
./btd --help
```

`btd init` is the first-setup command. It creates missing parent directories and initializes the SQLite schema. Other commands require an already initialized database. The `/btd` build artifact is ignored by git.

## Finish gate

Before opening or updating a pull request, run:

```sh
blood check
blood lint
blood test
blood test --engine vm domain_tests.blood
blood build todo.main -o btd
test "$(./btd --version)" = "btd 0.1.0"
```

- `blood check` verifies types and definitions.
- `blood lint` reports source findings; project source should report zero findings.
- `blood test` runs the full native suite.
- The VM domain run checks pure rules quickly and runs the seeded properties.
- `blood build todo.main -o btd` builds the CLI executable from the package entry point.
- The version smoke check confirms `btd` reports the current package version.

Local `hk` hooks run the same check, lint, native test, VM domain test, and CLI build steps in both the pre-commit and check hooks.

## GitHub Actions CI

[`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) mirrors the finish gate on Ubuntu 24.04 for pull requests, pushes to `main`, and manual dispatch.

Workflow properties:

- Single `Package checks` job on `ubuntu-24.04`.
- Read-only repository permission: `contents: read`.
- 15-minute timeout.
- Concurrency group per ref with `cancel-in-progress: true`, so superseded runs are cancelled.
- `actions/checkout@v7` for repository checkout.
- Installs Clang and `lld` with `apt-get`.
- Uses the official `anomalyco/blood/.github/actions/setup-blood@v0.0.27` action, which reads the `toolchain` pin from `package.blood` and caches the toolchain and locked packages.
- Runs `blood pkg fetch`, `blood check`, `blood lint`, `blood test`, `blood test --engine vm domain_tests.blood`, and `blood build todo.main -o btd`, then smoke-checks `./btd --version` against `btd 0.1.0`.

The CI workflow does not add a macOS/Windows matrix, release job, or deployment step.

## Upgrading the Blood toolchain

The toolchain version appears in coordinated places:

1. `package.blood` — set `toolchain: "X.Y.Z"` and update dependency capabilities when a release changes them.
2. `package.lock` — update with `blood pkg update` or `blood pkg lock` using the new toolchain.
3. `.github/workflows/ci.yml` — update the `setup-blood` action tag to match.
4. `README.md` and `docs/guides/` — update version references.
5. `.agents/skills/blood/` — sync the project Blood skill snapshot from the installed toolchain when needed.

Some releases ship rewrite rules. The v0.0.27 upgrade sequence from v0.0.25 is:

```sh
export BLOOD_TOOLCHAIN=local
blood pkg update
blood rewrite --to 0.0.27 --from 0.0.25
blood rewrite --to 0.0.27 --from 0.0.25 --apply
```

Run the preview before `--apply`, and review the result. Blood `0.0.27` adds `.Random` to the `bsqlite` dependency capabilities, so `package.blood` and `package.lock` both list it.

After an upgrade, run the finish gate again. Breaking standard-library changes can surface in Blood source during `blood check` and tests, as with the `Mutex.with` update in v0.0.23.

## Scope fence

The CLI increment ships the local `btd` executable in-process over `todo.service` and `TodoStore.Sqlite`, along with the core list sorting extension. Keep TUI, HTTP API server or client, web and native apps, server-backed architecture, authentication or sync, release packaging, in-memory or fake stores, new dependencies, and core changes beyond list sorting out of scope.

## Where to read next

- [CLI and output](08-cli-and-output.md)
- [Testing and verification](06-testing-and-verification.md)
