# 7. Workflow commands

This guide collects the commands used to develop, verify, and ship the core package.

## Prerequisites

- Blood `0.0.24` installed and available as `blood`.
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
```

With Blood `0.0.24`, default stores live in the user cache rather than a project-local `.blood/` directory, so the old project directory can safely be removed and is not committed.

## Inner loop

During development, run tests frequently:

```sh
blood test
blood test --engine vm domain_tests.blood
```

Use the VM command for fast iterations on pure domain rules and seeded property tests. The native `blood test` command runs all test modules, including real SQLite files and service tests.

## Finish gate

Before opening or updating a pull request, run:

```sh
blood check
blood lint
blood test
blood test --engine vm domain_tests.blood
```

- `blood check` verifies types and definitions.
- `blood lint` reports source findings; project source should report zero findings.
- `blood test` runs the full native suite.
- The VM domain run checks pure rules quickly and runs the seeded properties.

## GitHub Actions CI

[`.github/workflows/ci.yml`](../../.github/workflows/ci.yml) mirrors the finish gate on Ubuntu 24.04 for pull requests, pushes to `main`, and manual dispatch.

Workflow properties:

- Single `Core package checks` job on `ubuntu-24.04`.
- Read-only repository permission: `contents: read`.
- 15-minute timeout.
- Concurrency group per ref with `cancel-in-progress: true`, so superseded runs are cancelled.
- `actions/checkout@v7` for repository checkout.
- Installs Clang and `lld` with `apt-get`.
- Uses the official `anomalyco/blood/.github/actions/setup-blood@v0.0.24` action, which reads the `toolchain` pin from `package.blood` and caches the toolchain and locked packages.
- Runs `blood pkg fetch`, then separate `blood check`, `blood lint`, and `blood test` steps on the native engine.

The CI workflow does not add a separate VM lane, macOS/Windows matrix, release job, or deployment step.

## Upgrading the Blood toolchain

The toolchain version appears in a few coordinated places:

1. `package.blood` — set `toolchain: "X.Y.Z"`.
2. `package.lock` — regenerate with `blood pkg lock` using the new toolchain.
3. `.github/workflows/ci.yml` — update the `setup-blood` action tag to match.
4. `.agents/skills/blood/` — sync the project Blood skill snapshot from the installed toolchain if needed.

Some releases ship rewrite rules. For Blood v0.0.24, the upgrade sequence is:

```sh
export BLOOD_TOOLCHAIN=local
blood pkg update
blood rewrite --to 0.0.24 --from 0.0.23
blood rewrite --to 0.0.24 --from 0.0.23 --apply
```

Run the preview before `--apply`, and review the result. For this package, the v0.0.24 rewrite updated the `package.blood` toolchain pin; `blood pkg update` updated the locked dependencies to v0.0.24.

After an upgrade, run the finish gate again. Breaking standard-library changes can surface in Blood source during `blood check` and tests, as with the `Mutex.with` update in v0.0.23.

## Scope fence

The core increment stays lib-first. Do not add a CLI, TUI, HTTP server, executable entry point, in-memory store, or TLA+ model while working inside this scope. Interface layers are planned separately after the core package is complete.
