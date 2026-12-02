---
name: ty-1-0-0
description: Fast Python type checker and language server by Astral (ty 1.0.0). Use when type checking Python code with ty, configuring ty rules and settings, suppressing diagnostics, migrating mypy or pyright projects, or debugging ty import and environment issues.
license: MIT
compatibility: Requires the ty 1.0.0 binary via uvx, uv tool, pip, pipx, or the standalone installer. Optional uv 0.12.3+ for PEP 723 script environments.
---

# ty 1.0.0

## Overview

ty is an extremely fast Python type checker and language server written in Rust by Astral, the creators of uv and Ruff. It runs 10x-100x faster than mypy or Pyright, reports rich contextual diagnostics with fix suggestions, and bundles a language server with navigation, completions, inlay hints, and quick fixes. ty's default mode is stricter than mypy or pyright defaults in many ways, and it checks unannotated function bodies unconditionally. It ships 163 rules; 110 default to `error`, 33 to `warn`, 20 to `ignore`.

## Usage

### Run

```shell
uvx ty check                      # no installation needed
uv tool install ty                # or install globally (pip, pipx, or standalone installer also work)
uv add --dev ty && uv run ty check  # pin the version per project
```

### Basic checks

```shell
ty check                          # check the project (PATHS default to the project root)
ty check example.py src/          # check specific files or directories
ty check --watch                  # recheck affected files on change
ty check --fix                    # apply fixes to resolve errors
ty check --add-ignore             # insert ty ignore comments for all diagnostics
ty check --output-format concise  # full, concise, github, gitlab, junit, or sarif
```

Exit codes: 0 = no warning-or-higher violations, 1 = violations found, 2 = invalid CLI/config or IO error, 101 = internal error.

### Discover rules

```shell
ty explain rule                      # list all rules
ty explain rule invalid-assignment   # explain one rule
```

### Configuration

ty reads configuration from `pyproject.toml` (the `[tool.ty]` table) or `ty.toml` in the current directory or the nearest parent, plus user-level `~/.config/ty/ty.toml` (project settings win; in a directory where both exist, `ty.toml` wins and the `[tool.ty]` table is ignored). CLI flags and `--config` pairs override all files.

```toml
[tool.ty.rules]
index-out-of-bounds = "ignore"          # ignore | warn | error
possibly-unresolved-reference = "warn"

[tool.ty.environment]
python-version = "3.12"                 # otherwise the requires-python lower bound is used

[tool.ty.src]
include = ["src", "tests"]
exclude = ["**/generated/"]

[[tool.ty.overrides]]
include = ["tests/**"]

[tool.ty.overrides.rules]
missing-attribute = "warn"
```

The full CLI reference, all settings with defaults, and environment variables are in [01-cli-and-configuration](references/01-cli-and-configuration.md).

### Environment and import resolution

ty resolves third-party imports from a Python environment, discovered in order: active `VIRTUAL_ENV`, active Conda/Pixi environment containing Python, `.venv` in the project root, active base Conda environment, then `python3`/`python` on `PATH`. Pass `--python <path>` (or set `environment.python`) when the environment lives in an unusual place. `PYTHONPATH` entries are added to the module search path. First-party roots are auto-detected (`./src`, `./<project-name>`, `./python`, then the project root); override with `environment.root`.

## Gotchas

- **Run with the venv active or via `uv run`** — bare `ty check` without a discoverable environment reports `import-not-found` for installed dependencies. Diagnose with `-v` to print the search paths.
- **Minor releases can add new errors** — ty's versioning policy: minor releases include typeshed updates and behavior changes that may report new type errors; patch releases are bug fixes only.
- **No `--check-untyped-defs` equivalent** — ty checks unannotated function bodies unconditionally; that behavior is not configurable.
- **`ty.toml` silently shadows `[tool.ty]`** — if both files exist in the same directory, only `ty.toml` is read and the `[tool.ty]` table in `pyproject.toml` is ignored.
- **Suppression syntax is `ty: ignore[<rule>]`** — ty also honors `# type: ignore`, and `type: ignore[arg-type, ty:invalid-argument-type]` can mix mypy codes with ty rules. Unused `ty: ignore` comments warn via `unused-ignore-comment`.
- **20 rules are off by default** — notably `missing-type-argument`, `possibly-unresolved-reference`, `unsound-return`, `unsound-assignment`, `blanket-ignore-comment`; enable them explicitly in `[tool.ty.rules]` if you want them.
- **PEP 723 inline-metadata scripts** — `--exclude-scripts`/`src.exclude-scripts = true` excludes them unless passed explicitly; per-script dependency environments need uv (`project-manager.script = "uv"`, preview, uv 0.12.3+).
- **The python-version default is not 3.10** — with no `requires-python`, detected environment, or setting, ty assumes 3.15 (latest stable). Targets 3.7-3.9 are selectable but may yield false positives/negatives because bundled stdlib stubs focus on 3.10+.
- **ty does not format** — formatting is Ruff's job; the LSP defers `textDocument/formatting` to Ruff.
- **Compiled-only packages need stubs** — ty reads `.py`/`.pyi` files for type information; extension-only packages (`.so`/`.pyd`, no stubs) do not resolve.
- **No mypy plugins** — built-in support instead covers attrs, Django, and Pydantic (type checking) and pytest (language server behavior).
- **Monorepos are per-package** — run `ty check --project packages/<pkg>` per package (each needs its own ty config), or set `environment.root` to multiple directories (treats them as one project).

## References

- [01-cli-and-configuration](references/01-cli-and-configuration.md) — full CLI options, all configuration settings with defaults, environment variables, exit codes
- [02-rules](references/02-rules.md) — all 163 rules with default severity levels
- [03-suppression-and-baselines](references/03-suppression-and-baselines.md) — inline suppression comments, `@no_type_check`, diagnostic baselines
- [04-migration-and-faq](references/04-migration-and-faq.md) — migrating from mypy/pyright, stricter configurations, import and monorepo troubleshooting
