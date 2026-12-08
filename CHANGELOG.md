# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.1] — 2026-12-08

No API or behaviour changes.

### Fixed
- README: the `to.Int` example now compiles (`At` returns two values),
  the `DigOr` timeout example uses a `float64` fallback so it returns
  the configured value instead of always the fallback, and the
  before/after snippets no longer redeclare `addr` in one block.
- README: the `map[any]any` key table now matches the code, which
  accepts `int8`, `int16`, `uint8` and `uint16` keys.
- README: removed the hard-coded coverage figure and the broken
  `PRINCIPLES.md` link; regenerated the benchmark table.
- Changelog: the 0.1.0 changes were listed under Unreleased after
  v0.1.0 was tagged; they are now under 0.1.0.

### Changed
- CI: the shared bold-minds workflow (lint, tests on Linux, macOS and
  Windows at the `go.mod` version and latest stable, race detector,
  benchmark smoke run, coverage floor, coverage badge, govulncheck) and
  CodeQL, with every action pinned to a commit SHA. Shared
  `.golangci.yml` and Dependabot config.
- `fuzz_test.go` is gofmt-clean.
- `scripts/validate.sh`, `CONTRIBUTING.md` and `SECURITY.md` synced
  with the template.

### Removed
- Editor and template leftovers (`.windsurf/`, `.vscode/`,
  `.golangci.reference.v2.yml`) and the admin-only repository setup
  script and checklist.

## [0.1.0] — 2026-12-08

### Added
- `Dig[T any](data any, path ...any) (T, bool)` — extract a typed value from nested data
- `DigOr[T any](data any, fallback T, path ...any) T` — extract with fallback on failure
- `Has(data any, path ...any) bool` — existence check regardless of leaf type
- `At(data any, path ...any) (any, bool)` — extract raw value without type matching
- Navigation through `map[string]any`, `map[any]any`, and `[]any`.
  `map[any]any` keys are limited to a whitelist of hashable primitive
  types: `string`, `bool`, every signed and unsigned integer width
  except `uintptr`, `float32` and `float64`. Other key types return
  `(zero, false)` instead of risking a panic on an unhashable key.
- Strict leaf type matching (no automatic conversion; chain with `bold-minds/to` for coercion)
- A literal nil leaf is a success for interface `T` (`Dig[any]`
  returns `(nil, true)`). Nil data with an empty path is treated the
  same way; nil data with a non-empty path fails.
- Nil-safe, zero-panic guarantees across all functions, and safe for
  concurrent use on data nobody is mutating.
- `FuzzWalk`, which drives `Dig`, `DigOr`, `Has` and `At` with
  fuzzer-generated paths (including unhashable, non-whitelisted and nil
  elements) to protect the never-panic guarantee.
- Table-driven tests locking the `map[any]any` key whitelist in place
  from both sides, typed-nil-pointer leaf tests, and runnable examples,
  including `ExampleDig_mapAnyAny`.
- Benchmarks for every function and for the `map[any]any` path, using
  `b.Loop()` and reporting allocations; the walk does not allocate.
- Zero external dependencies — pure stdlib

### Requires
- Go 1.26 or later
