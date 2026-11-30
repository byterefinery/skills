---
name: duckdb-2-0-1
description: Work with the DuckDB 2.0.1 C++ codebase. Build with make (debug, reldebug, relassert), run and write sqllogictest unit tests, navigate the query pipeline (parser, planner, optimizer, execution, storage), and follow DuckDB coding conventions including the new Vector API. Use when contributing to DuckDB itself, building DuckDB from source, running or fixing DuckDB tests and CI, or modifying DuckDB internals.
license: MIT
compatibility: Requires CMake, Python 3, and a C++17 compliant compiler. Ninja and ccache optional for faster builds.
metadata:
  tags:
    - database
    - c-plus-plus
    - development
---

# duckdb 2.0.1

## Overview

DuckDB is a high-performance analytical database management system with a rich SQL dialect, vectorized execution engine, and columnar storage format. This skill covers working with the DuckDB 2.0.1 C++ codebase — building, testing, navigating internals, and following project conventions. Upstream docs live at https://duckdb.org/docs/ (usage) and https://duckdb.org/dev/ (development).

## Usage

### Building

```bash
make debug                   # debug build with sanitizers and assertions
make reldebug                # optimized release build with debug symbols (recommended for dev)
FORCE_DEBUG=1 make relassert # optimized build with sanitizers and assertions
make                         # plain optimized build
```

- `reldebug` is the recommended build for development — the debug build is much slower.
- Faster builds: `GEN=ninja make` (optionally cap parallelism with `CMAKE_BUILD_PARALLEL_LEVEL=4`); ccache is auto-detected when installed.
- Extensions: `BUILD_ALL_EXT=1 make` for all in-tree extensions, or `DUCKDB_EXTENSIONS='json;icu' make` for a subset.

### Testing

Tests use the sqllogictest framework (`.test` files under `test/sql/`); C++ tests exist but sqllogictest is strongly preferred.

```bash
build/reldebug/test/unittest                       # run all unit tests
build/reldebug/test/unittest test/sql/order/test_limit.test   # one test file
build/reldebug/test/unittest "*"                   # all tests including slow ones
```

Test file anatomy:

```
statement ok
CREATE TABLE test (a INTEGER, b INTEGER);

query I
SELECT a FROM test LIMIT 1
----
11

statement error
SELECT a FROM test LIMIT a
----
<REGEX>:Binder Error:.*not found.*
```

Directives: `statement ok` (must succeed), `statement error` (must fail), `query I`/`query II` (result shape), `----` separates query from expected results, `<REGEX>:` matches the expected error message, `require-env VAR` skips the test when the env var is absent. Slow tests must use the `.test_slow` extension. Test runner environment variables (`TEMP_DIR`, `DATA_DIR`, `TEST_ID`, …) are documented in `test/README.md` of the source tree.

To bound a runaway query, `SET max_execution_time=5000;` (milliseconds; `0` = no limit) aborts it. The setting is `LOCAL` by default — use `SET GLOBAL max_execution_time=...` to apply it across connections. The deadline only fires at interrupt-check sites, so planning time and long non-interruptible stretches are not bounded by it.

### Formatting and generated files

```bash
make format-fix        # format all code (clang-format + black)
make generate-files    # regenerate C API bindings, function registration, settings,
                       # serialization code, storage info, metric enums, enum utilities
```

Run `make generate-files` after modifying the sources of any auto-generated file; run `make format-fix` before committing.

### Making CI pass

The extensive test sequence CI expects:

```bash
make allunit
FORCE_DEBUG=1 FORCE_ASSERT=1 make reldebug && build/reldebug/test/unittest
make test_configs
make test_vector
```

### Navigating the codebase

Key entry points:

| What | Where |
|---|---|
| Database instance | `src/main/database.cpp` |
| Query execution coordination | `src/main/client_context.cpp` |
| SQL parsing | `src/parser/parser.cpp` (PEG grammar in `*.gram`, generated via `scripts/parser/build_grammar.sh`) |
| Logical planning | `src/planner/planner.cpp` |
| Optimization | `src/optimizer/optimizer.cpp` |
| Physical plan generation | `src/execution/physical_plan_generator.cpp` |
| Parallel execution | `src/parallel/executor.cpp` |

To understand a feature: find test cases in `test/sql/` first, then trace parser → planner → optimizer → execution, following the matching `*Statement`, `*Operator`, and `*Expression` classes. Function registration lives in the catalog.

## Gotchas

- **Use the reldebug build, not debug, for development** — the debug build is much slower; only use it when a bug specifically needs it.
- **Old-style vector loops are deprecated and must not appear in new code** — no `ToUnifiedFormat` plus manual `sel`/validity indexing. Use `vec.Values<T>()` iterators to read and `FlatVector::Writer<T>(result, count)` to write. Exceptions: element-wise scalar functions still use the executors (`UnaryExecutor`, `BinaryExecutor`, …), and type-erased code (hash tables, sorting, storage) still uses `ToUnifiedFormat`. Full patterns in [01-vector-api](references/01-vector-api.md).
- **Do not add `PRAGMA enable_verification` to tests** — it is no longer used in new tests.
- **Run `make format-fix` before committing** and `make generate-files` after touching sources of generated files; both are enforced by CI.
- **Never use raw pointers** — `unique_ptr<T>` for ownership, `shared_ptr<T>` only when necessary, `optional_ptr<T>` for nullable references, `reference<T>` for non-nullable references.
- **Style rules that fail review** — tabs for indentation (spaces only for alignment), lines under 120 columns, `[u]int(8|16|32|64)_t` instead of `int`/`long`, `idx_t` instead of `size_t`, always-braced control flow, no `const_cast`.
- **Write sqllogictest `.test` files, not C++ tests** — C++ tests only for what SQL cannot express (concurrent connections, exotic behavior). Test unexpected usage, not just the happy path; slow tests get the `.test_slow` extension.
- **Out-of-tree extensions are patched, not edited** — their code lives in separate repos pinned via patch files in `.github/patches`; read `.github/patches/extensions/AGENTS.md` before touching them or their pinned revisions.
- **Out-of-tree vs in-tree extension lists** — full in-tree list in `.github/config/in_tree_extensions.cmake`, out-of-tree list in `.github/config/out_of_tree_extensions.cmake`.

## References

- [01-vector-api](references/01-vector-api.md) — reading with `Values<T>()`, writing with `FlatVector::Writer<T>`, nested struct/list/variant handling, deprecated patterns
- [02-architecture](references/02-architecture.md) — query execution pipeline, core components, directory layout, memory/type/expression conventions, coding guidelines
