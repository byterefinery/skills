# DuckDB 2.0.1 Architecture

## Contents

- Query execution pipeline
- Core components
- Directory structure
- Data flow and key development patterns
- Coding guidelines

## Query execution pipeline

```
SQL String
    ↓
[PARSER] - PEG parser turns SQL into an AST
    ↓
SQLStatement tree (ParsedExpression, TableRef objects)
    ↓
[PLANNER/BINDER] - binds symbols to catalog, creates logical plan
    ↓
Logical Plan (LogicalOperator tree with bound Expressions)
    ↓
[OPTIMIZER] - rule-based and cost-based optimizations
    ↓
Optimized Logical Plan
    ↓
[PHYSICAL PLAN GENERATOR] - converts to physical operators
    ↓
Physical Plan (PhysicalOperator tree)
    ↓
[EXECUTOR] - vectorized, parallel pipeline execution
    ↓
Results
```

## Core components

- **Parser** (`src/parser/`) — SQL to AST via a PEG-based parser. Grammar in `*.gram` files, generated with `scripts/parser/build_grammar.sh`; see `src/parser/peg/README.md`. Each new grammar rule needs a matching transformer rule in `src/parser/peg/transformer`. Outputs `SQLStatement`, `ParsedExpression`, `TableRef`. Key subdirectories: `expression/`, `statement/`, `tableref/`, `peg/`.
- **Planner** (`src/planner/`) — binds symbols to catalog entries, resolves types, builds the logical plan. Key classes: `Binder`, `LogicalOperator`, bound `Expression` types. Subdirectories: `binder/`, `expression/`, `subquery/`.
- **Optimizer** (`src/optimizer/`) — transforms logical plans without changing semantics: predicate pushdown, join ordering, expression rewriting. Subdirectories: `join_order/`, `statistics/`, `rule/`, `pushdown/`.
- **Execution engine** (`src/execution/`) — logical to physical plan, push-based vectorized execution in batches (typically 2048 rows). Subdirectories: `operator/` (scan, join, filter, aggregate), `expression_executor/`.
- **Storage** (`src/storage/`) — persistent data and buffer management; block-based with compression, WAL for durability. Subdirectories: `buffer/`, `compression/`, `checkpoint/`, `table/`.
- **Catalog** (`src/catalog/`) — metadata for tables, schemas, functions, types; single source of truth. Key classes: `Catalog`, `CatalogEntry`, `SchemaCatalogEntry`.
- **Transaction manager** (`src/transaction/`) — ACID with MVCC. Key files: `transaction_manager.cpp`, `undo_buffer.cpp`, `wal_write_state.cpp`.
- **Parallel execution** (`src/parallel/`) — task scheduling, pipeline parallelism. Key files: `executor.cpp`, `pipeline_executor.cpp`, `task_scheduler.cpp`.
- **Functions** (`src/function/`) — built-ins under `scalar/`, `aggregate/`, `table/`, `window/`, `pragma/`.

## Directory structure

```
/duckdb
├── src/                   # Core C++ source code
│   ├── include/duckdb/   # Public headers
│   ├── parser/           # SQL parsing
│   ├── planner/          # Logical planning
│   ├── optimizer/        # Query optimization
│   ├── execution/        # Physical execution
│   ├── storage/          # Data storage
│   ├── catalog/          # Metadata management
│   ├── transaction/      # Transaction management
│   ├── parallel/         # Parallelization
│   ├── function/         # Built-in functions
│   ├── common/           # Shared utilities and types
│   └── main/             # Database/connection management
├── extension/            # In-tree extensions (parquet, json, icu, etc.)
├── test/                 # Test framework and test cases
│   ├── sql/             # SQL regression tests (.test files)
│   └── api/             # C/C++ API tests
├── tools/                # Shell, sqllogictest, Swift
├── benchmark/            # Benchmark suites (TPC-H, TPC-DS, etc.)
├── scripts/              # Build and utility scripts
└── third_party/          # Third-party dependencies
```

## Data flow and key development patterns

- **Vectorized processing** — data moves in columnar batches, not row-by-row; typically 2048 rows per batch. The `Vector` class represents one columnar batch.
- **ColumnBinding** — the unique `(table_index, column_index)` identifier for columns throughout planning/execution.
- **Expression types** — `ParsedExpression` (from parser, unbound), `Expression` (bound with type info), `ExpressionExecutor` (vectorized execution).
- **Memory management** — `unique_ptr<T>` for ownership, `shared_ptr<T>` only when necessary, `optional_ptr<T>` for nullable references, `reference<T>` for non-nullable references, never raw pointers.
- **Type system** — `LogicalType` is the abstract data type; cast/promotion rules in `src/function/cast_rules.cpp`; custom types via extensions.
- **Common patterns** — visitor pattern for tree traversal (`LogicalOperatorVisitor`, `ExpressionIterator`); factory pattern via `Deserialize()` methods; class hierarchies with typed subclasses of `*Operator`, `*Entry`, `*Expression`.

## Coding guidelines

- **C++ style** — tabs for indentation, spaces for alignment; lines under 120 columns; `[u]int(8|16|32|64)_t` instead of `int`/`long`; `idx_t` instead of `size_t`; const references for non-trivial objects; range-based for loops; braces on all if/loop bodies; never `const_cast`.
- **Comments** — one short line in general; avoid comments tied to a specific issue fix (that belongs in the PR/commit message).
- **Naming** — files `snake_case`, types `PascalCase`, variables `snake_case`, functions `PascalCase`.
- **Class layout** — public members first, then public methods, then private methods, then private members.
- **Error handling** — exceptions for query-terminating errors (parser error, missing table, OOM); return values for recoverable mid-query errors; `D_ASSERT` for programmer errors (never triggered by user input); assert liberally with clear comments.
- **Testing** — sqllogictest `.test` files preferred over C++ tests; cover multiple types (numeric, string, nested); test incorrect usage, not just happy paths; slow tests use `.test_slow`; all tests must pass (`make allunit`).

## Extensions

- **In-tree** — live in `extension/`, edited directly; full list in `.github/config/in_tree_extensions.cmake`. Build with `BUILD_ALL_EXT=1 make`.
- **Out-of-tree** — live in separate repos, pinned and adapted through patch files in `.github/patches`; full list in `.github/config/out_of_tree_extensions.cmake`. Read `.github/patches/extensions/AGENTS.md` before changing them or their pinned revisions.
- Build a subset: `DUCKDB_EXTENSIONS='json;icu' make`.
