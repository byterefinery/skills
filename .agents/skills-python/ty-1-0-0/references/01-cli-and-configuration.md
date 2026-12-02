# CLI and Configuration

## Contents

- [`ty check`](#ty-check)
- [Other commands](#other-commands)
- [Configuration files](#configuration-files)
- [Settings reference](#settings-reference)
- [Environment variables](#environment-variables)
- [Exit codes](#exit-codes)

## `ty check`

```
ty check [OPTIONS] [PATH]...
```

`PATHS` (files or directories) default to the project root.

| Flag | Description |
|---|---|
| `PATH`... | Files or directories to check [default: the project root] |
| `--add-ignore` | Adds `ty: ignore` comments to suppress all rule diagnostics |
| `--baseline <path>` | Path to a JSON diagnostic baseline (preview) |
| `--color <when>` | `auto` (default, terminal), `always`, `never` |
| `--config`, `-c <KEY=VALUE>` | A TOML `<KEY> = <VALUE>` pair (as in `ty.toml`) overriding one option; always takes precedence over all configuration files |
| `--config-file <path>` | Path to a `ty.toml` file (`pyproject.toml` not allowed here); env `TY_CONFIG_FILE` |
| `--error <rule>` | Treat the given rule as `error`; repeatable; `all` applies to all rules |
| `--error-on-warning` | Exit 1 on any warning-level diagnostic. Incompatible with `--exit-zero`/`--exit-zero-on-warning` |
| `--exclude <glob>` | Gitignore-style globs to exclude (`tests/`, `*.tmp`, `**/__pycache__/**`) |
| `--exclude-scripts` | Exclude files with PEP 723 inline metadata unless passed explicitly (`--include-scripts` disables) |
| `--exit-zero` | Always exit 0, even with error-level diagnostics. Incompatible with `--error-on-warning` |
| `--exit-zero-on-warning` | Exit 0 unless there are error-level diagnostics. Incompatible with `--error-on-warning` |
| `--extra-search-path <path>` | Extra module-resolution source, repeatable. Advanced; prefer `--python` for unusual environments |
| `--fix` | Apply fixes to resolve errors |
| `--force-exclude` | Enforce exclusions even for paths passed directly on the command line |
| `--help`, `-h` | Help (`-h` summary) |
| `--ignore <rule>` | Disable the rule; repeatable; `all` applies to all rules |
| `--no-progress` | Hide spinners and progress bars |
| `--output-format <fmt>` | `full` (default), `concise`, `gitlab`, `github`, `junit`, `sarif`; env `TY_OUTPUT_FORMAT` |
| `--project <dir>` | Run within the given project directory; config discovered by walking up from it, `.venv` at the found root may be selected; other args resolve relative to the CWD |
| `--python`, `--venv <path>` | Python interpreter, venv directory, or `sys.prefix` dir (e.g. `/usr`). Usual uv/conda activation makes this unnecessary |
| `--python-platform`, `--platform <p>` | `win32`, `darwin`, `android`, `ios`, `linux`, or `all`; defaults to the current platform |
| `--python-version`, `--target-version <v>` | `3.7` ... `3.15`. Affects syntax, stdlib types, and version-conditional definitions. Otherwise: `requires-python` lower bound, then the detected environment, then the default (3.15) |
| `--quiet`, `-q` | Quiet output (`-qq` for silent) |
| `--respect-ignore-files` | Respect `.gitignore` and other standard ignore files (default on; `--no-respect-ignore-files` disables) |
| `--typeshed`, `--custom-typeshed-dir <path>` | Custom stdlib typeshed stubs directory |
| `--update-baseline` | Create or update the configured diagnostic baseline (preview) |
| `--verbose`, `-v` | Verbose output (`-vv`, `-vvv` for more) |
| `--warn <rule>` | Treat the given rule as `warn`; repeatable; `all` applies to all rules |
| `--watch`, `-W` | Watch files and recheck changed files plus dependents |

## Other commands

| Command | Description |
|---|---|
| `ty server` | Start the language server (LSP over stdio) |
| `ty version [--output-format text\|json]` | Display ty's version |
| `ty explain rule [RULE] [--output-format text\|json]` | Explain one rule, or all rules if omitted |
| `ty generate-shell-completion <SHELL>` | Shell completion for `bash`, `zsh`, `fish`, `elvish`, `powershell` |
| `ty help [COMMAND]` | Print help |

## Configuration files

- ty searches for `pyproject.toml` (reading the `[tool.ty]` table) or `ty.toml` (same structure, no `[tool.ty]` prefix) in the current directory, then the nearest parent directories.
- `ty.toml` takes precedence over `pyproject.toml` in the same directory — the `[tool.ty]` table is ignored entirely if both exist.
- User-level configuration lives at `~/.config/ty/ty.toml` (or `$XDG_CONFIG_HOME/ty/ty.toml`) on macOS/Linux and `%APPDATA%\ty\ty.toml` on Windows, and must use the `ty.toml` format. Project-level settings win over user-level; scalars use the project value, arrays are merged with the project entries appearing later.
- CLI options and `--config` pairs take precedence over all files.
- A `pyproject.toml` without a `[tool.ty]` table can still supply `project.name` and `project.requires-python`; ty then keeps searching up the directory tree for ty-specific configuration.

## Settings reference

### Rules and terminal

| Setting | Type / default | Notes |
|---|---|---|
| `rules` | `dict[RuleName \| "all", "ignore" \| "warn" \| "error"]` | Set rule severity. `all` sets a default for every rule. Current name wins over an alias if both are set |
| `baseline` | `str`, `null` | JSON diagnostic baseline path (preview; format may change). Create/update with `ty check --update-baseline` |
| `terminal.error-on-warning` | `bool`, `true` | Exit 1 even when all diagnostics are `warning` severity |
| `terminal.output-format` | `full \| concise \| github \| gitlab \| junit \| sarif`, `full` | Diagnostic output format |

### `analysis`

| Setting | Type / default | Notes |
|---|---|---|
| `analysis.allowed-unresolved-imports` | `list[str]`, `[]` | Module globs whose `import-not-found`/`missing-module-member` diagnostics are suppressed. `*` = chars except `.`, `**` = any components, `!` prefix excludes. Later matches win |
| `analysis.replace-imports-with-any` | `list[str]`, `[]` | Module globs whose imports become `typing.Any` even when resolvable; import diagnostics always suppressed |
| `analysis.respect-type-ignore-comments` | `bool`, `true` | `false` treats `type: ignore` as a plain comment (use `ty: ignore`) |
| `analysis.return-type-inference` | `"never" \| "always"`, `"never"` | Infer return types of unannotated functions. Never overrides explicit annotations; lambdas always inferred; generators/async not yet inferred; stubs and `TYPE_CHECKING` blocks excluded |
| `analysis.strict-equality-semantics` | `bool`, `false` | Stop inferring `Literal[True]`/`Literal[False]` and `Literal["a"]`-style equality narrowing; fewer narrowing opportunities |
| `analysis.strict-generic-narrowing` | `bool`, `false` | Narrow `isinstance(x, list)` to the top materialization instead of preserving type arguments |

### `environment`

| Setting | Type / default | Notes |
|---|---|---|
| `environment.extra-paths` | `list[str]`, `[]` | First-priority module search paths (like mypy's `MYPYPATH` / pyright's `stubPath`) |
| `environment.python` | `str`, `null` | Python environment or interpreter path (interpreter, venv dir, or `sys.prefix` dir) |
| `environment.python-platform` | `str`, current platform | `win32`, `darwin`, `android`, `ios`, `linux`, or `all` |
| `environment.python-version` | `str`, `"3.15"` | `3.7`-`3.15`. Officially supported targets are 3.10+; 3.7-3.9 may false-positive/negative on stdlib APIs |
| `environment.root` | `list[str]`, `null` | First-party roots in priority order. Auto-detected: `./src`, `./<project-name>/<project-name>`, `./python` (each if present and not a package), then the project root. Scripts get no first-party roots by default |
| `environment.typeshed` | `str`, `null` | Custom stdlib typeshed stubs directory; otherwise the bundled stubs are used |

### `overrides` (array of tables)

Each `[[tool.ty.overrides]]` applies settings to files matching globs; later overrides win, and override rules win over global rules for matching files. Supports `include` (default `["**"]`), `exclude` (default `[]`, wins over include within the same override), `rules`, and the full `analysis.*` settings.

```toml
[[tool.ty.overrides]]
include = ["tests/**", "**/test_*.py"]

[tool.ty.overrides.rules]
missing-attribute = "warn"
```

### `project-manager` (preview)

| Setting | Type / default | Notes |
|---|---|---|
| `project-manager.project` | `"none" \| "uv"`, `"none"` | With `"uv"`, uv discovers the workspace root, environment, and dependency metadata (env must already be synchronized; ty does not install). Requires uv 0.12.3+. `TY_UV` takes precedence |
| `project-manager.script` | `"none" \| "uv"`, `"none"` | With `"uv"`, each PEP 723 script gets its own uv-managed environment. A script's inline `[tool.ty]` table takes precedence over the project value. `uv check` sets `TY_UV=1` |

### `src`

| Setting | Type / default | Notes |
|---|---|---|
| `src.include` | `list[str]`, `null` | Files/directories to check (gitignore-like, reversed semantics). Anchored to the project root. `exclude` takes precedence |
| `src.exclude` | `list[str]`, `null` | Patterns to exclude; may negate defaults with `!`. Same anchoring. Default-excluded dirs (negate with `!` to re-include): `**/.bzr/`, `**/.direnv/`, `**/.eggs/`, `**/.git/`, `**/.git-rewrite/`, `**/.hg/`, `**/.mypy_cache/`, `**/.nox/`, `**/.pants.d/`, `**/.pytype/`, `**/.ruff_cache/`, `**/.svn/`, `**/.tox/`, `**/.venv/`, `**/__pypackages__/`, `**/_build/`, `**/buck-out/`, `**/dist/`, `**/node_modules/`, `**/venv/` |
| `src.exclude-scripts` | `bool`, `false` | Exclude PEP 723 inline-metadata files unless passed explicitly |
| `src.respect-ignore-files` | `bool`, `true` | Also honor `.ignore`, `.gitignore`, `.git/info/exclude`, and global gitignore files |

Glob syntax: `src/` matches a directory only, `src` matches file or directory, `*` excludes `/`, whole-component `**` spans components (mid-component only at the end; `**a` invalid), `?` one byte except `/`, `[abc]`/`[0-9]` byte classes, backslash escaping. A leading `**/src` prefix include can notably slow file discovery.

## Environment variables

| Variable | Effect |
|---|---|
| `TY_CONFIG_FILE` | Path to a `ty.toml` to use instead of discovering config (equivalent to `--config-file`) |
| `TY_LOG` | Log level for `--verbose` output (tracing-subscriber filter; `ty=debug` ≈ `-vv`) |
| `TY_LOG_PROFILE` | `1`/`true` enables flamegraph profiling, writes `tracing.folded` |
| `TY_MAX_PARALLELISM` | Upper limit on parallel tasks (files checked concurrently) |
| `TY_OUTPUT_FORMAT` | Diagnostic output format (same values as `--output-format`) |
| `TY_UV` | `scripts` = uv manages PEP 723 script environments; `1`/`true` = also uv workspace discovery; `off` = disable all uv integration. Takes precedence over `project-manager` settings |

Externally defined: `CLICOLOR`, `CLICOLOR_FORCE`, `CONDA_DEFAULT_ENV`, `CONDA_PREFIX`, `FORCE_COLOR`, `NO_COLOR`, `PYTHONPATH` (added to the module search path after `extra-paths`, before `site-packages`), `RAYON_NUM_THREADS`, `TERM`, `VIRTUAL_ENV`, `XDG_CONFIG_HOME`, `_CONDA_ROOT`.

## Exit codes

| Code | Meaning |
|---|---|
| `0` | No violations with severity `warning` or higher |
| `1` | Violations with severity `warning` or higher found |
| `2` | Invalid CLI options, invalid configuration, or IO errors |
| `101` | Internal error |

Modifying flags: `--exit-zero` (always 0), `--error-on-warning` (1 on warnings; default behavior via `terminal.error-on-warning = true`), `--exit-zero-on-warning` (1 only on errors). `--error-on-warning` cannot combine with the other two.
