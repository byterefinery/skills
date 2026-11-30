# Installation and CLI

Source: `packages/coding-agent/docs/quickstart.md`, `cli.md`, `cli-integration.md` in the pi v1.7.0 repo.

## Table of Contents

- [Install and update](#install-and-update)
- [Modes](#modes)
- [Invocation basics](#invocation-basics)
- [Model options](#model-options)
- [Session options](#session-options)
- [Tool options](#tool-options)
- [Resource options](#resource-options)
- [Prompt and process options](#prompt-and-process-options)
- [Package, credential, and MCP subcommands](#package-credential-and-mcp-subcommands)

## Install and update

| Method | Command | Notes |
|---|---|---|
| Installer (macOS/Linux) | `curl -fsSL https://pi.dev/install.sh \| sh` | Pins all dependencies; update with `pi update` |
| Installer (Windows) | `powershell -c "irm https://pi.dev/install.ps1 \| iex"` | Same |
| npm | `npm install -g --ignore-scripts @earendil-works/pi-coding-agent` | Requires Node.js 22.19+; does not pin transitive deps; no lifecycle scripts needed |
| Nix | `nix profile add github:earendil-works/pi/stable` | Builds from source; pin with a tag such as `github:earendil-works/pi/v1.0.0` |

Verify with `pi --version`. Uninstalling removes the binary only — configuration, credentials, sessions, and installed packages in `~/.pi/agent/` remain.

Update targets (`pi update`):

| Task | Command |
|---|---|
| Update Pi | `pi update` |
| Update all installed packages | `pi update --extensions` |
| Update one package | `pi update <source>` |
| Refresh model catalogs | `pi update --models` |
| Pi plus all packages | `pi update --all` |

Add `--force` to reinstall Pi when the selected update includes it. `pi update` cannot update pi when another package manager provides it (for example Nix); set `PI_SELF_UPDATE_COMMAND` (or the `selfUpdateCommand` setting, an argv array) so it runs your package manager's update command.

## Modes

| Mode | Interface | Lifetime | Use it when |
|---|---|---|---|
| Interactive | Terminal UI | Until the user exits | A person works with pi directly |
| Print | Final text on stdout | One invocation | A script needs the final assistant response |
| JSON | JSONL events on stdout | One invocation | A process needs structured progress |
| RPC | JSONL commands, responses, events | Long-lived | A process needs bidirectional control |

Mode selection: with both stdin and stdout attached to a terminal, pi opens the TUI unless `--print`, `--mode json`, or `--mode rpc` is given. When either stream is redirected and neither JSON nor RPC mode is selected, pi uses print mode — piped input and output work without flags. `--mode text` does not force one-shot execution; `--print` does. RPC mode rejects `@file` arguments, and JSON/RPC modes reserve stdout for protocol records.

Print mode writes errors to stderr; a final response with `error` or `aborted` stop reason exits nonzero, and a response cut off at the output limit (`length`) prints partial text plus a warning and also exits nonzero. JSON mode does not change exit status for a failed assistant response — inspect the events.

## Invocation basics

```sh
pi [options] [--] [@files...] [messages...]
```

| Input | Behavior |
|---|---|
| `message` | Provide an initial prompt |
| `@path` | Include a text file or image in the first prompt (resolved from cwd) |
| Piped stdin | Prepend its contents to the first prompt |
| `--` | Stop option parsing so a prompt can begin with `-` |

The working directory controls project configuration, resource discovery, and session grouping.

## Model options

- `--provider <name>` — restricts `--model` lookup to one provider; requires `--model`
- `--model <pattern>` — exact ID or fuzzy ID/name match; accepts `provider/id` and an optional `:<thinking>` suffix; if several providers match, pi prefers the one with credentials, otherwise it asks for `--provider`
- `--api-key <key>` — non-persistent API-key override; requires a model selected via `--model`/`--models`
- `--thinking <level>` — `off`, `minimal`, `low`, `medium`, `high`, `xhigh`, `max`; overrides a `--model` suffix, clamped to the model's capabilities
- `--models <patterns>` — comma-separated scope for startup and cycling; exact IDs, fuzzy matches, case-insensitive globs, optional `:<thinking>` suffixes
- `--list-models [search]` — list available models, optionally filtered, then exit

## Session options

- `-c`, `--continue` — continue the most recent session for the current directory
- `-r`, `--resume` — session picker; Tab includes sessions from other directories
- `--session <path|id>` — open a session by file path or full/partial ID in its working directory; an ID matching only another directory's sessions offers to fork into the current one
- `--session-id <id>` — open or create the current directory's session with the ID (letters, numbers, `.`, `_`, `-`; must start and end alphanumeric)
- `--fork <path|id>` — fork a session into a new one in the current directory
- `--session-dir <dir>` — override storage and lookup (beats `PI_CODING_AGENT_SESSION_DIR` and the `sessionDir` setting)
- `--agent-dir <dir>` — use `<dir>` as the config directory instead of `~/.pi/agent`; works with subcommands
- `--no-session` — in-memory session that is not persisted
- `-n`, `--name <name>` — set the session display name

Constraints: `--fork` cannot combine with `--session`, `--continue`, `--resume`, or `--no-session`; `--session-id` cannot combine with `--session`, `--continue`, or `--resume` (combine it with `--fork` to choose the new ID).

## Tool options

- `-t`, `--tools <list>` — replace the default selection with a comma-separated allowlist of built-in, extension, or custom tools (names or `*` patterns). A list of only `+name`/`-name` entries changes the default selection instead. Plain names and `+`/`-` entries cannot be mixed.
- `-xt`, `--exclude-tools <list>` — disable names or patterns after all other selection, MCP tools included
- `-nbt`, `--no-builtin-tools` — disable default built-ins, keep extension/custom tools
- `-nt`, `--no-tools` — start with everything disabled

Default enabled tools are `read`, `bash`, `edit`, `write` (unless `defaultTools` changes them). Built-in tools: `read`, `bash`, `powershell` (Windows), `edit`, `write`, `grep`, `find`, `ls`. Built-in extension tools (off by default): `codemode` (run JavaScript that calls other tools, in parallel) and `tool_search` (search and declare tools not yet declared to the model).

`--tools` selects tools declared to the model but does not remove MCP tools, whose reach is set by server exposure. To filter MCP tools, include entries starting with `mcp__` (for example `pi --tools read,bash,codemode,'mcp__radius__*'` keeps only the `radius` server's tools). Remove all MCP tools with `--exclude-tools 'mcp__*'` or `--no-mcp`.

## Resource options

- `-e`, `--extension <path>` — load an extension file or directory, or a built-in such as `builtin:mcp`; repeatable
- `-ne`, `--no-extensions` — disable discovered, configured, and built-in extensions (explicit `-e` paths still load)
- `--no-mcp` — disable built-in MCP support for this run
- `--skill <path>` — load a skill file or directory; repeatable
- `-ns`, `--no-skills` — disable discovered/configured skills (explicit `--skill` still loads)
- `--prompt-template <path>` — load a prompt-template file or directory; repeatable
- `-np`, `--no-prompt-templates` — disable discovered/configured templates
- `--theme <path>` — load a theme file or directory; repeatable
- `--use-theme <name[/name]>` — select the initial interactive theme
- `--no-themes` — disable discovered/configured themes
- `-nc`, `--no-context-files` — disable `AGENTS.md` and `CLAUDE.md` discovery

Resource paths apply only to the current process; relative paths resolve from cwd.

## Prompt and process options

- `--system-prompt <text|path>` — replace the default system prompt
- `--append-system-prompt <text|path>` — append to the system prompt; repeatable
- `--tui-mode <mode>` — `fullscreen` (default) or `regular` terminal mode
- `--verbose` — verbose interactive startup, overriding `quietStartup`
- `-a`, `--approve` — trust project-local configuration and resources for this process
- `-na`, `--no-approve` — ignore trust-gated project-local configuration and resources
- `--offline` — disable automatic network activity (equivalent to `PI_OFFLINE=1`)
- `-h`, `--help` / `-v`, `--version` — help includes flags registered by loaded extensions; extensions may register additional long-form options, and unknown short options are rejected

## Package, credential, and MCP subcommands

Package commands (`--local`/`-l` switches from global to project settings):

| Task | Command |
|---|---|
| Install a package | `pi install <source>` |
| List configured packages | `pi list` |
| Remove a package and its settings entry | `pi remove <source>` (`pi uninstall` is an alias) |
| Configure which package resources load | `pi config` |

Aliases: `pi update --self`/`pi update self`/`pi update pi` update pi; `pi update --extension <source>` updates one package.

Credential commands (require an interactive terminal for `login`):

- `pi auth login <provider> [--api-key] [--no-browser]` — sign in or store an API key without starting a session; Radius login also adds the Radius MCP server to `~/.pi/agent/mcp.json` when no global server uses that login yet
- `pi auth logout <provider>` — remove stored credentials (exit 0 when nothing was stored)
- `pi auth check --provider <p> [--model <m>] [--json] [--credentials] [--no-refresh]` — print `ready`/`not_ready`/`invalid` with exit status 0/1/2
- `pi auth print-api-key`, `pi auth print-bearer-token [--min-expiry <duration>]` — print resolved secrets to stdout; require `--provider` or `--model`

MCP commands (work outside a session): `pi mcp add <server> [options] -- <command> [args...]` (stdio) or `--url <url>` (streamable HTTP, with `--header`, `--bearer-token-env-var`, and OAuth options), `pi mcp remove`, `pi mcp list [--json]` (exit 1 on invalid entry or unconnected enabled server), `pi mcp login|logout <server> [-l]`. `add`/`remove` change `~/.pi/agent/mcp.json`, or `.pi/mcp.json` with `--local`; `add` accepts `--exposure` and `--description` and does not connect. See the MCP reference for exposure modes.
