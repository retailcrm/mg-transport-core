# Repository Guidelines

## Project Structure & Module Organization

Go library (`github.com/retailcrm/mg-transport-core/v2`, Go 1.27) that provides shared building blocks for Message Gateway transports: error reporting, logging, localization, queues, caches, and more.

- `core/` — main package: engine, config, localizer, validator, templates, job manager.
- `core/queue/` — typed queue with `memory`, `beanstalk`, and `nats` backends.
- `core/cache/` — typed cache with in-memory and NATS JetStream KV backends.
- `core/logger/`, `core/middleware/`, `core/db/`, `core/nats/`, `core/healthcheck/`, `core/util/`, `core/stacktrace/` — supporting packages.
- `cmd/transport-core-tool/` — CLI helper that generates transport migrations.

Tests live next to the code as `*_test.go` (e.g. `core/engine_test.go`).

## Build, Test, and Development Commands

```sh
go build ./...          # compile all packages
go test ./...           # run tests
go test -race ./core/... # run tests with race detector
go vet ./...            # static analysis (used in CI)
golangci-lint config verify # validate lint configuration
golangci-lint run ./... # full lint without modifying source files
golangci-lint run --new-from-rev=<base-commit> ./... # lint changed lines
go install ./cmd/transport-core-tool  # build the migration generator
```

Install the pinned linter with the Go toolchain from `go.mod`:

```sh
go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@v2.13.1
```

Replace `<base-commit>` with the commit before your changes. For PR checks, CI compares against the merge base with the target branch SHA.

CI (`.github/workflows/`) runs `go vet` and golangci-lint on PRs, uploads the Code Climate JSON report even when lint fails, and runs `gotestsum` with `-race -cover` on Go 1.27 and stable.

## Coding Style & Naming Conventions

- Standard Go formatting (`gofmt`); tabs for indentation.
- Linting via golangci-lint v2 with strict linters: `funlen` (65 lines / 40 statements), `gocyclo` (10), `gocognit` (15), `nestif` (3), `dupl` (150), `lll`, `gosec`, `revive`, `testifylint`, `godot` (end comments with a period).
- Exported identifiers use PascalCase; error messages and comments in English.

## Code Quality and Responsibility

- Study the affected package and its callers before changing it. Preserve existing library conventions and public API compatibility.
- Give functions and components one clear responsibility. Use meaningful names and a short, direct control flow; reduce unnecessary nesting and duplication in code you touch.
- Pass dependencies explicitly. Add interfaces at the consumer only when needed to isolate or substitute a dependency; avoid speculative abstractions, helpers, fallbacks, and defensive checks.
- Keep reads free of unexpected side effects and make state changes explicit. Prefer clarity over micro-optimizations.
- Check errors. When adding context, preserve the cause with `%w`; inspect wrapped errors with `errors.Is` and `errors.As`. Explain any intentional ignored error.
- Close owned resources, including HTTP response bodies, SQL rows, and statements; check iteration errors. Keep ownership and cleanup clear on error paths.
- Propagate `context.Context` through supported I/O operations and respect cancellation and deadlines. Do not replace an available caller context with a background context.
- For background work, define who starts it, cancels it, waits for completion, and handles errors. Work that outlives a request must use an appropriate lifecycle context.
- Apply lint rules to tests too. Do not suppress new findings to make a check pass; any necessary exception must be narrowly scoped and explain its reason.

## Required Verification

- Before finishing any Go change, run `golangci-lint run --new-from-rev=<base-commit> ./...` and fix findings on changed lines and problems caused by the change.
- When changing lint configuration, run `golangci-lint config verify` and `golangci-lint run ./...` as well. Report existing findings separately rather than presenting a failing full run as successful.
- After fixes, repeat the relevant linter and checks. Run build, vet, and tests appropriate to the change; use race detection for affected concurrent code.
- Review the final diff for readability, responsibility boundaries, error handling, resource ownership, and unintended changes even when automated checks pass.
- In the final report, list commands and results, existing violations, and anything that could not be verified.

## Testing Guidelines

- Framework: `stretchr/testify` (use `require`/`assert`); HTTP mocks via `gock`, SQL via `go-sqlmock`.
- Place tests in the same package as the code under test; name them `TestXxx` in `xxx_test.go`.
- Use table-driven tests where practical; keep race-safe patterns since CI runs with `-race`.
- NATS-backed tests embed `nats-server/v2` for in-process servers.

## Commit & Pull Request Guidelines

History uses Conventional Commits-style prefixes: `feat:`, `fix:`, `chore:` (e.g. `feat: nats queues`, `chore: bump deps & Go version`). Keep subjects short and imperative.

Pull requests must pass CI (vet + tests on two Go versions), include a clear description of the change, and reference related issues when applicable.
