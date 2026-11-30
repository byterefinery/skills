# Sessions and Context

Source: `packages/coding-agent/docs/sessions.md`, `session-format.md`, `compaction.md` in the pi v1.7.0 repo.

## Table of Contents

- [Continue or switch sessions](#continue-or-switch-sessions)
- [Branching](#branching)
- [Compaction](#compaction)
- [Session file format](#session-file-format)
- [Storage, export, and cleanup](#storage-export-and-cleanup)

## Continue or switch sessions

Pi saves sessions automatically unless started with `--no-session` (ephemeral; cannot be resumed after exit). Each session records the working directory it was created in and never changes it — tools, `@path` references, project configuration, and context files resolve from there.

| Entry point | Working directory |
|---|---|
| `--continue` | The current directory |
| `--resume`, `/resume`, `--session`, `/import` | The session's working directory, which can differ from the current one |
| `--fork`, or a `--session` ID from another directory chosen as fork | The current directory, in a new session |

If a session's working directory no longer exists, interactive mode asks: **Continue** runs the session in the current directory (not remembered; asked again next time), **Fork** copies it into the current directory as a new session with a new ID, **Cancel** leaves the current session open or exits at startup. Other modes exit with an error.

`/name` (or `--name`) assigns a display name; `/session` shows file, ID, message count, token usage, and cost. The session picker can search, rename, and delete sessions (Ctrl+D to delete), show paths, change sorting, and limit to named sessions. `/import <path>` imports a JSONL session, preserving its ID and working directory.

## Branching

Pi stores entries as a tree, so returning to an earlier point does not erase the branch you leave.

| Action | Result | Use it when |
|---|---|---|
| `/tree` | Moves within the current session file | Related alternatives should stay together |
| `/fork` | Creates a new session from an earlier user message | The alternative should become separate work |
| `/clone` | Copies the active branch into a new session | You want a separate copy of the current state |

In `/tree`, selecting a user message puts its text back in the editor; edit and submit to create another branch. Selecting an assistant response or another entry continues after that entry with an empty editor. When you leave a branch, pi can summarize it and attach that summary to the branch you enter, preserving relevant work from the abandoned path without every message from it.

The model receives the active branch, not every branch in the session file.

## Compaction

Two summarization mechanisms exist: compaction (context exceeds a threshold, or `/compact`) and branch summarization (`/tree` navigation). Both use related structured formats and track file operations.

- **Trigger** — automatic compaction starts when `contextTokens > contextWindow - reserveTokens` (default `reserveTokens` 16384). Checks run between turns after tool results are appended, before a new user prompt, and as final-attempt overflow recovery after the run ends. A provider context-overflow error or an early `stopReason: "length"` can select one compact-and-retry recovery attempt.
- **Mechanics** — pi walks backwards through the session projection accumulating token estimates until `keepRecentTokens` (default 20000) is reached, summarizes the older messages with the LLM (structured format, previous summary passed as iterative context), and appends a `CompactionEntry` with `firstKeptEntryId` identifying the first retained entry. The rebuilt context is: system prompt, the compaction summary, then messages from `firstKeptEntryId` onwards.
- **Original entries are never deleted** — they remain in the session tree, in exports, and in accounting.
- `/compact [instructions]` triggers manually, with optional focus instructions. Disabling automatic compaction does not disable the manual command. Compaction can fail if the provider is unavailable or cannot accept the summarization request; fix the provider and retry.
- If one user-message span exceeds `keepRecentTokens`, the cut lands inside that span at an assistant message (split user-message span).
- Settings: `compaction.enabled`, `compaction.reserveTokens`, `compaction.keepRecentTokens`, `compaction.modelOverrides`; branch summaries via `branchSummary.reserveTokens` and `branchSummary.skipPrompt`.

## Session file format

Sessions are JSONL files; each line is a JSON object with a `type` field. Entries form a tree via `id`/`parentId` (8-char hex IDs, UUID fallback), so branching happens in place. First line is a `SessionHeader` (not part of the tree): `{"type":"session","version":3,"id":"uuid","timestamp":"...","cwd":"..."}`, optionally with `parentSession` for forked/cloned sessions. Version 1 (linear, legacy) and 2 (tree) auto-migrate to 3 on load.

Every entry extends `{ type, id, parentId, timestamp (ISO 8601) }`. Entry types:

| Type | Purpose |
|---|---|
| `message` | An `AgentMessage` (system, user, assistant, toolResult). The leading system message carries the full prompt sections and tool declarations; later system messages patch `sections` by name and list `toolsAdded`/`toolsRemoved`. Assistant messages name the model that produced them and may record `thinkingLevel` |
| `model_change` | Mid-session model switch (latest entry is the selected model) |
| `thinking_level_change` | Thinking/reasoning level change |
| `usage` | Model-attributed usage that is not an assistant message (for example cache warming, `kind: "cache_warm"`); counts toward totals, hidden from the conversation tree |
| `compaction` | Summary of earlier messages plus a complete system-prompt/tool checkpoint; `firstKeptEntryId` is required |
| `context_edit` | Append-only edit of one earlier entry affecting only future model context; `replacement: null` omits the target; latest edit on the active branch wins; branch-relative |
| `branch_summary` | LLM summary of the abandoned path when switching branches via `/tree` |
| `custom` | Extension state persistence (`customType` + `data`); does NOT participate in LLM context |
| `custom_message` | Extension-injected messages that DO participate in LLM context (`content`, `display`, optional `details`) |
| `label` | User bookmark on an entry (`targetId`, `label`; `undefined` clears) |
| `session_info` | Session metadata such as the display name |

Context building walks from the current leaf to the root, applies the latest compaction (summary replaces entries before `firstKeptEntryId`), then applies the latest `context_edit` per target. `usage` and `custom` entries produce no context message.

Nested message timestamps are Unix milliseconds; session entry timestamps are ISO 8601.

## Storage, export, and cleanup

Default location: `~/.pi/agent/sessions/--<path>--/<timestamp>_<session-id>.jsonl`, where `<path>` is the working directory with `/`, `\\`, `:` replaced by `-` and the leading separator removed. Override with `--session-dir` (highest precedence), `PI_CODING_AGENT_SESSION_DIR`, or the `sessionDir` setting. Session IDs start and end alphanumeric.

Delete by removing the `.jsonl` files, or interactively from `/resume` (select, Ctrl+D, confirm) — pi uses the `trash` CLI when available to avoid permanent deletion.

`/export` writes the current session as HTML or JSONL; `/share` uploads it and returns a viewer link (Radius artifact when Radius authentication is configured, otherwise a private GitHub gist; force with `sessionShareDestination`). `/debug` writes the rendered terminal lines and current session messages to `pi-debug.log` in the agent directory for terminal/conversation troubleshooting. Review any of these before sharing — they can contain prompts, tool arguments, command output, file contents, and credentials.

`/bug [description]` prepares a private report for the pi developers (environment and provider configuration without credential values, plus error diagnostics), with optional transcript; uploads go through `radius.pi.dev` or export the same report as a zip.
