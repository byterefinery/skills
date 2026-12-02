# Migration and FAQ

## Contents

- [Migrating from mypy or pyright](#migrating-from-mypy-or-pyright)
- [Stricter checking with ty](#stricter-checking-with-ty)
- [Common mypy/pyright to ty rule mappings](#common-mypy-pyright-to-ty-rule-mappings)
- [FAQ](#faq)

## Migrating from mypy or pyright

- Suppressions: mypy `# type: ignore[code]` / pyright `# pyright: ignore[reportXyz]` become `# ty: ignore[<rule>]`.
- Disabling rules: mypy `disable_error_code` and pyright `reportXyz = "none"` become `<rule> = "ignore"` under `[tool.ty.rules]`.
- Severities are `ignore`, `warn`, `error`. Pyright's `"information"` and basedpyright's `"hint"` have no direct equivalent — use `warn`.
- There is no `--check-untyped-defs` equivalent: ty checks unannotated function bodies unconditionally (pyright's `analyzeUnannotatedFunctions = true` is the closest setting).
- There is no mypy plugin system; ty has built-in support for attrs, Django, Pydantic (type checking) and pytest (language server).

## Stricter checking with ty

ty has no `--strict` flag and is already stricter than mypy/pyright defaults in many ways. `--error=all` enables every rule but is not recommended. An approximate strict mode:

```toml
[tool.ty.rules]
dynamic-function-decorator-return = "error"
missing-type-argument = "error"
possibly-unresolved-reference = "warn"
unsound-return = "error"

[tool.ruff.lint]
extend-select = ["ANN", "PYI"]
preview = true
```

A stricter variant (beyond mypy/pyright strict in several respects):

```toml
[tool.ty.rules]
blanket-ignore-comment = "error"
dynamic-function-decorator-return = "error"
missing-type-argument = "error"
possibly-unresolved-reference = "warn"
unsound-assignment = "error"
unsound-return = "error"
unsound-yield = "error"
unsupported-dynamic-base = "warn"
# Known to have many false positives; enable at your own risk:
division-by-zero = "warn"
possibly-missing-attribute = "warn"
possibly-missing-import = "warn"

[tool.ty.analysis]
strict-equality-semantics = true
strict-generic-narrowing = true

[tool.ruff.lint]
extend-select = ["ANN", "PYI", "PGH003"]
preview = true
```

## Common mypy/pyright to ty rule mappings

Frequent mappings (the official table covers all 163 rules at https://docs.astral.sh/ty/coming-from-mypy-or-pyright/):

| Mypy code | Pyright diagnostic | ty rule |
|---|---|---|
| `arg-type`, `index` | `reportArgumentType` | `invalid-argument-type` |
| `assignment`, `list-item`, `dict-item` | `reportAssignmentType` | `invalid-assignment` |
| `return` | `reportReturnType` | `invalid-implicit-return` |
| `return-value` | `reportReturnType` | `invalid-explicit-return` |
| `override` | `reportIncompatibleMethodOverride` | `incompatible-method-override` |
| `mutable-override` | `reportIncompatibleVariableOverride` | `incompatible-mutable-override` |
| `attr-defined` | `reportAttributeAccessIssue` | `missing-attribute` |
| `union-attr` (some members lack it) | — | `missing-union-attribute` |
| `union-attr` (all members lack it) | — | `missing-attribute` |
| `import-not-found` | `reportMissingImports` | `import-not-found` |
| `no-redef` | `reportRedeclaration` | `conflicting-declarations` |
| `valid-type` | `reportInvalidTypeForm` | `invalid-type-form` |
| `abstract` (classes) | `reportAbstractUsage` | `abstract-class-instantiation` |
| `untyped-decorator` | `reportUntypedFunctionDecorator` | `dynamic-function-decorator-return` |
| `ignore-without-code` | `reportIgnoreCommentWithoutRule` | `blanket-ignore-comment` |
| `typeddict-item` (several cases) | `reportArgumentType` et al. | `invalid-argument-type`, `invalid-assignment`, `invalid-typed-dict-key` |
| `metaclass` | — | `conflicting-metaclass` |
| `name-match` | — | `mismatched-namedtuple-name` |
| `misc` (very broad catch-all) | `reportGeneralTypeIssues` (very broad) | varies per situation |

## FAQ

### Why can't ty resolve my imports?

Check, in order: (1) the virtual environment is discoverable (`VIRTUAL_ENV` or project-root `.venv`; see the search order in the SKILL.md); (2) non-standard source layout — set `environment.root` (e.g. `root = ["./app"]`); (3) dependencies actually installed in the environment — run with `-v` to see the search paths; (4) PEP 723 standalone scripts — enable the uv script integration; (5) compiled extensions (`.so`/`.pyd`) need `.pyi` stubs.

### Does ty support monorepos?

Yes, but automatic nested-project discovery is limited. Run per package with `ty check --project packages/package-a` (each package needs its own ty configuration), or set `environment.root` to multiple package directories — the latter treats all packages as one project, which can make imports resolvable that wouldn't be at runtime.

### Is there a pre-commit hook?

Yes, at https://github.com/astral-sh/ty-pre-commit.

### Does ty support mypy plugins?

No; use the built-in support for attrs, Django, Pydantic, and pytest instead.

### Does ty have a strict mode?

No `--strict` flag; ty is reasonably strict by default. See Stricter checking with ty above.

### Why doesn't ty warn about missing type annotations?

ty does not flag unannotated parameters, return types, or variables; it infers where it can and uses `Unknown` where it cannot. For mypy's `disallow_untyped_defs` behavior, use Ruff's `ANN` rule group (e.g. `ANN001`, `ANN002`, `ANN003`, `ANN201`, `ANN202`) plus `PYI` in preview.
