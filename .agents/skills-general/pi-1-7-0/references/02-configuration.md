# Configuration

Source: `packages/coding-agent/docs/configuration.md`, `settings.md`, `environment-variables.md` in the pi v1.7.0 repo.

## Table of Contents

- [Where configuration lives](#where-configuration-lives)
- [Agent directory layout](#agent-directory-layout)
- [Project `.pi` directory](#project-pi-directory)
- [Context files](#context-files)
- [Settings](#settings)
- [Environment variables](#environment-variables)

## Where configuration lives

User-level configuration lives in the agent directory, default `~/.pi/agent` (override with `PI_CODING_AGENT_DIR` or `--agent-dir`). Project configuration lives in `.pi` under the working directory and loads only after project trust is granted — the single exception is `sessionDir`, which pi reads before trust resolution so it can locate sessions. In interactive mode, `/settings` changes common preferences; `/reload` re-reads settings, keybindings, instructions, and resources.

## Agent directory layout

| Path | Responsibility |
|---|---|
| `settings.json` | User settings, preferences, defaults, resource paths, Pi package declarations |
| `keybindings.json` | Custom TUI and application keybindings |
| `mcp.json` | MCP servers available in every project |
| `models.json` | Compatible endpoints, models, and model overrides |
| `auth.json` | Saved API keys and OAuth credentials |
| `AGENTS.override.md`, `AGENTS.md`, `AGENTS.MD`, `CLAUDE.md`, `CLAUDE.MD` | User instructions applied across working directories |
| `SYSTEM.md` | Replaces pi's default system prompt |
| `APPEND_SYSTEM.md` | Adds instructions to the system prompt |
| `extensions/`, `skills/`, `prompts/`, `themes/` | User extensions, skills, prompt templates, themes |
| `sessions/` | Session storage grouped by working directory |
| `trust.json` | Saved project-trust decisions |

## Project `.pi` directory

| Path | Responsibility |
|---|---|
| `settings.json` | Project settings, resource paths, Pi package declarations |
| `mcp.json` | Project MCP servers |
| `SYSTEM.md` / `APPEND_SYSTEM.md` | Replace / extend the system prompt for the project |
| `extensions/`, `skills/`, `prompts/`, `themes/` | Project resources |

For `SYSTEM.md` and `APPEND_SYSTEM.md`, the trusted project file takes precedence over the agent-directory file; files with the same name are not combined. Project settings override agent-directory settings; resource lists are combined.

## Context files

Context files are separate from project `.pi` configuration. Pi loads them from the agent directory, the working directory, and its parent directories; a context file applies whenever pi runs in its directory or anywhere below it. `AGENTS.override.md` replaces `AGENTS.md`/`CLAUDE.md` only in the same directory. Context-file discovery does not require project trust. Disable discovery entirely with `--no-context-files` / `-nc`.

## Settings

Add `"$schema": "https://pi.dev/schemas/settings.schema.json"` to `settings.json` for editor validation. Selected settings (type, default) — the docs list many more:

Model and thinking:

| Setting | Type | Default | Notes |
|---|---|---|---|
| `defaultProvider` / `defaultModel` | string | Automatic | Startup provider / model ID |
| `defaultThinkingLevel` | string | `"medium"` | One of `off`..`max` |
| `modelThinkingLevels` | object | None | Per-model startup levels keyed by exact `provider/modelId` |
| `enabledModels` | string[] | all | Model patterns for startup and cycling, same format as `--models` |
| `hideThinkingBlock` | boolean | `false` | Hide thinking blocks in the transcript |
| `notices.*` | boolean | `false` | Notices for cache misses, cache warming, compaction costs, reasoning drops |
| `cacheWarming` | string | `"idle"` | `off` / `streaming` / `idle`; only models that declare a cache lifetime qualify, and only when pi estimates at least $0.05 in avoided cache-miss cost |

Interaction: `steeringMode` / `followUpMode` (`"all"` or `"one-at-a-time"`, default one-at-a-time), `externalEditor` (`$VISUAL`, `$EDITOR`, then platform default), `doubleEscapeAction` (`"tree"` default), `treeFilterMode`, and `defaultProjectTrust` (`"ask"` default; **agent-directory settings only**).

Tools:

| Setting | Type | Default | Notes |
|---|---|---|---|
| `defaultTools` | string[] | `read`, `bash`, `edit`, `write` | Plain names replace the defaults; `+name`/`-name` adjust the inherited selection; empty array disables all built-in tools but not extension/SDK tools |
| `codemode.mode` | string | `"on"` | `"only"` hides declared built-in/extension tools from the model so they are reached through codemode |
| `codemode.inlineBudget` | number | `3000` | Estimated tokens the codemode description may spend on tool declarations |

Project settings apply on top of user settings: a project list of only `+`/`-` entries changes the user's selection, while a project list with plain names replaces it. `/reload` enables tools newly added to `defaultTools` but does not re-enable tools removed with `-name`.

Sessions and context: `sessionDir` (relative paths resolve from cwd; `PI_CODING_AGENT_SESSION_DIR` and `--session-dir` override it), `sessionShareDestination` (`"auto"` / `"gist"` / `"radius"`). Compaction: `compaction.enabled` (true), `compaction.reserveTokens` (16384), `compaction.keepRecentTokens` (20000), `compaction.modelOverrides` (per `provider/modelId`). Branch summaries: `branchSummary.reserveTokens` (16384), `branchSummary.skipPrompt` (false).

Terminal and display: `theme` (`"system"`), `quietStartup` (false; `"header"` keeps the header but hides the resource listing), `tuiMode` (`"fullscreen"`), `fullscreenExitOutput`, `fullscreenScrollbar`, `fullscreenCopyOnSelect` (true), `fullscreenWheelScrollLines` (`"auto"`), `editorPaddingX` (0), `outputPad` (1), `autocompleteMaxVisible` (5), `showHardwareCursor` (false), `terminal.showImages` (true), `terminal.imageWidthCells` (60), `terminal.clearOnShrink`, `terminal.hyperlinks` / `terminal.images` / `terminal.trueColor` (all `"auto"`, overridable), `images.autoResize` (true; resizes to at most 2000x2000 before sending), `images.blockImages` (false), `markdown.codeBlockIndent`, `markdown.mermaid` (`"streaming"`).

Network and retries: `transport` (`"auto"`), `httpProxy` (**agent-directory only**), `httpIdleTimeoutMs` (300000), `websocketConnectTimeoutMs` (15000), `retry.enabled` (true), `retry.maxRetries` (3), `retry.baseDelayMs` (2000), `retry.maxAgentDelayMs` (60000), `retry.provider.timeoutMs`, `retry.provider.maxRetries` (0 — keep it 0 unless provider-level retries are required), `retry.provider.maxRetryDelayMs` (60000).

Shell: `shellPath`, `shellCommandPrefix`, `npmCommand` (`npm`), `selfUpdateCommand` (argv array with `{packageName}`, `{version}`, `{installSpec}` placeholders; **agent-directory only**).

Resources: `packages` (array), `extensions`, `skills`, `prompts`, `themes` (string arrays), `enableSkillCommands` (true). Resource arrays support glob exclusions with `!pattern`, exact inclusion with `+path`, and exact exclusion with `-path`. Built-in extensions are named `builtin:mcp`, `builtin:llama.cpp`, `builtin:codemode`, `builtin:tool-search` in `extensions`; disable one with `-builtin:<name>`.

Updates and warnings: `collapseChangelog` (false), `enableAnalytics` (false), `warnings.anthropicExtraUsage` (true).

## Environment variables

Process markers set by the CLI/RPC entry points: `AI_AGENT=pi` (generic) and `PI_CODING_AGENT=true` (pi-specific); inherited by child processes, not session-specific, not set when pi is embedded through the SDK.

Variables injected into commands run by the `bash` and `powershell` tools (not into user `!`/`!!` commands):

| Variable | Description |
|---|---|
| `PI_SESSION_ID` | Current session ID |
| `PI_SESSION_FILE` | Absolute path to the session JSONL; unset for ephemeral sessions |
| `PI_PROVIDER` / `PI_MODEL` | Currently selected provider and model ID |
| `PI_REASONING_LEVEL` | Effective level: `off`..`max` |

When asked which model is running, inspect these variables instead of inferring from the system prompt.

Process configuration: `PI_CODING_AGENT_DIR` (config dir), `PI_CODING_AGENT_SESSION_DIR` (session storage), `PI_PACKAGE_DIR` (package dir, for Nix/Guix store paths), `PI_OFFLINE` (disable pi.dev network activity), `PI_SKIP_VERSION_CHECK`, `PI_SELF_UPDATE_COMMAND`, `PI_CODEMODE_MAX_WORKERS` (default 2; each worker up to 256 MB), `PI_CACHE_RETENTION` (`long`), `PI_SHARE_VIEWER_URL`, `PI_RADIUS_GATEWAY`, `PI_CLEAR_ON_SHRINK` (1), `PI_HARDWARE_CURSOR` (1), `PI_CLIPBOARD_OSC52` (1), `PI_HYPERLINKS` (`1`/`0`/`auto`), `PI_PROGRAM_STATUS`, `PI_IMAGE_PROTOCOL` (`kitty`/`iterm2`/`none`/`auto`), `PI_TRUE_COLOR` (`1`/`0`/`auto`), `PI_TUI_ESC_TIMEOUT` (ms; default 100 over SSH, 10 otherwise), `HTTP_PROXY`/`HTTPS_PROXY`. Provider API-key variables are listed in the models-and-providers reference.
