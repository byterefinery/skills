# Automation: SDK, JSON, RPC, Codemode

Source: `packages/coding-agent/docs/sdk.md`, `json.md`, `rpc.md`, `rpc-commands.md`, `codemode.md` in the pi v1.7.0 repo.

## Table of Contents

- [Choosing an interface](#choosing-an-interface)
- [TypeScript SDK](#typescript-sdk)
- [JSON event stream](#json-event-stream)
- [RPC mode](#rpc-mode)
- [Codemode](#codemode)

## Choosing an interface

| Interface | Process boundary | Control model | Best fit |
|---|---|---|---|
| SDK | In process | Direct TypeScript methods and events | Node.js/Bun hosts wanting complete API access |
| RPC | Child process | JSONL commands, responses, events | Other languages, isolated processes, IDEs, custom clients |
| Print/JSON | One-shot | Final text or JSONL events on stdout | Scripts |

All CLI modes use the same agent, sessions, resources, and tools; the mode determines how input enters and output is exposed.

## TypeScript SDK

`@earendil-works/pi-coding-agent` embeds pi in a Node.js or Bun process:

```typescript
import { createAgentSession } from "@earendil-works/pi-coding-agent";

const { session } = await createAgentSession();
try {
  await session.prompt("What files are in the current directory?");
  console.log(session.getLastAssistantText());
} finally {
  session.dispose();
}
```

- **Session lifecycle** — `createAgentSession()` returns an `AgentSession` owning one conversation, its model/tools, queues, compaction state, and extension runtime. Read state via `session.messages`, `session.model`, `session.thinkingLevel`, `session.systemPrompt`, `session.getActiveToolNames()`. `session.dispose()` aborts active work and removes listeners — always call it.
- **Sessions** — persistent by default; `SessionManager` owns the entry tree and active leaf. `SessionManager.inMemory()` for hosts that do not want session files. `SessionManager` is authoritative for finalized model context — assigning `session.agent.state.messages` does not replace persisted context. `AgentSessionRuntime` adds `newSession()`, `switchSession()`, `fork()`, `importFromJsonl()`; after a runtime replacement, event subscriptions belong to the old session and must be rebound.
- **Prompting** — `prompt()` handles extension commands and expands prompt templates; resolves after the run finishes, including automatic retries. A prompt sent while streaming must specify steering vs follow-up, or it rejects: `steer()` enters after the current assistant turn and its tool calls; `followUp()` after the run finishes pending work. `abort()` stops the active operation and waits for idle; `waitForIdle()` waits without aborting.
- **Events** — `session.subscribe(cb)` before prompting for streamed output. Streaming is delta-based; `message_end` carries the authoritative completed message; `agent_end` ends one low-level run (retries and queued work can follow); `agent_settled` means pi will not continue automatically.
- **Configuration** — each boundary can be supplied explicitly: `modelRuntime`/`model`/`thinkingLevel`/`scopedModels`, `settingsManager`, `sessionManager`, `resourceLoader`, `tools`/`noTools`/`excludeTools`/`customTools`. `DefaultResourceLoader` gives standard discovery with selected overrides. `cwd` selects the workspace for discovery and built-in tool paths.
- **SDK sessions do not load built-in extensions** — add `createCodemodeExtension()`, `createToolSearchExtension()`, and `createMcpExtension()` to the resource loader's `extensionFactories` (and call `session.bindExtensions()` so the MCP extension connects its servers).
- Checked examples in the repo cover minimal, custom model, system prompt, skills, tools, extensions, context files, prompt templates, credentials, settings, sessions, full control, session runtime, and codemode+MCP (`packages/coding-agent/examples/sdk/`).

## JSON event stream

`pi --mode json "..."` writes a session header followed by session events as strict JSONL, then exits after the supplied prompts finish.

Framing rules: one JSON object per record terminated by LF; split only on LF (strip an optional preceding CR); do not use Node.js `readline` (it also splits on U+2028/U+2029, valid inside JSON strings). Read stdout continuously — a reader that stops consuming can stall pi. Stdout is reserved for JSONL; diagnostics go to stderr.

Event sequence for a basic run: `agent_start` → `turn_start` → `message_start`/`message_update`/`message_end` (user, then assistant) → `turn_end` → `agent_end` → `agent_settled`.

- **Agent/turn**: `agent_start`; `agent_end` (`messages`, `willRetry`); `agent_settled` (`aborted`); `turn_start`; `turn_end` (`message`, `toolResults`).
- **Messages**: `message_start`/`message_update`/`message_end` (authoritative). Wire `message_update` records are delta-only: `text_delta`/`thinking_delta`/`toolcall_delta` carry deltas, `text_end`/`thinking_end`/`toolcall_end` carry authoritative content, keyed by `contentIndex`. Top-level `usage` is the latest cumulative provider usage.
- **Tool execution**: `tool_execution_start` / `tool_execution_update` (`partialResult`) / `tool_execution_end` (`result`, `isError`, `durationMs`), correlated by `toolCallId`.
- **Queue and state**: `queue_update` (`steering`, `followUp`), `entry_appended` (extension custom entries), `session_info_changed`, `thinking_level_changed`.
- **Compaction**: `compaction_start` (`reason`: `manual`/`threshold`/`overflow`), `compaction_end` (result on success; `aborted`; `errorMessage` on failure; `willRetry` on successful overflow recovery).
- **Retry**: `auto_retry_start`/`auto_retry_end` for assistant turns; `summarization_retry_scheduled`/`_attempt_start`/`_finished` for compaction and branch summaries.

Use the exported `JsonAgentSessionEvent` type. Quick filter: `pi --mode json "List files" 2>/dev/null | jq -c 'select(.type == "message_end")'`.

## RPC mode

`pi --mode rpc --no-session` keeps pi running as a long-lived subprocess controlled through JSONL records on stdin (commands) and stdout (responses and events). For TypeScript, prefer the exported `RpcClient` (starts pi, correlates responses, typed command methods, event listeners). RPC rejects `@file` prompt arguments; it adds `bash_execution_update` (per-chunk output for `bash` commands) and `extension_error` events beyond the JSON event set.

Protocol: every command accepts an optional string `id`; the matching response repeats it — correlate by ID, not response order, since handling is asynchronous. A failed command returns one response with `success: false` and `error`. The run lifecycle matters: a successful `prompt` response (`data.disposition`: started/queued/handled) means the prompt was accepted, not that work completed; `agent_end` ends one low-level run; wait for `agent_settled` to know pi will not continue. Subscribe before prompting to avoid missing a fast completion.

Commands by category (full reference in the repo's `rpc-commands.md`):

- **Prompting**: `prompt`, `steer`, `follow_up`, `abort`, `clear_queue`, `new_session`
- **State**: `get_state` (current session ID and file), `get_messages`
- **Model**: `set_model`, `cycle_model`, `get_available_models`
- **Thinking**: `set_thinking_level`, `cycle_thinking_level`, `get_available_thinking_levels`
- **Queue modes**: `set_steering_mode`, `set_follow_up_mode`
- **Compaction**: `compact`, `set_auto_compaction`
- **Retry**: `set_auto_retry`, `abort_retry`
- **Bash**: `bash`, `abort_bash`
- **Session**: `get_session_stats`, `export_html`, `switch_session`, `fork`, `clone`, `get_fork_messages`, `get_entries`, `get_tree`, `get_last_assistant_text`, `set_session_name`
- **Discovery**: `get_commands`

Extension UI records are a separate RPC subprotocol (`rpc-extension-ui.md`).

## Codemode

The `codemode` tool lets the model write a JavaScript script that calls pi's other tools and runs non-LLM models. Only the script's output reaches the model, so scripts can run calls in parallel and filter large results. Enable with `"defaultTools": ["+codemode"]` in settings, `--tools +codemode`, or let an MCP server activate it.

The input is raw JavaScript (not JSON, no code fence) running as the body of an async function in a QuickJS sandbox — top-level `await` and `return` work; there are no Node APIs, file system, network, or timers. An optional first line sets options: `// @options: {"max_output_tokens": 10000, "timeout_ms": 60000}`.

Globals: `tools.<name>(args)` (call any session tool; identifiers map non-word characters to `_`), `text(value)`, `image(value)` (base64 data URL, `{ image_url }`, or an image block; each image is also saved to a temp file), `console.log(...)`, `return`, `exit()`, `store(key, value)`/`load(key)` (small JSON state across codemode calls, per-branch), `ALL_TOOLS` (every callable tool as `{name, description}`), `searchTools(query, {limit?, namespace?})`, `describeTool(name)`, `describeNamespace(name)` (MCP server instructions and tool names), and `models` (`getModelsOfType`/`getAvailableOfType`/`getModelOfType`, `classify()`, `generateImages()`).

Tool call resolution: schema-having tools resolve to structured values (`bash` returns `{ output, truncated, full_output_path?, exit_code, wall_time_seconds }` with up to 1 MiB of output); MCP tools resolve to their full `CallToolResult`; `read` resolves to text or an image block; failures reject with an `Error` — use `Promise.allSettled()` to keep partial results.

Limits: 256 MB of VM memory per script; at most two codemode workers per pi process (`PI_CODEMODE_MAX_WORKERS`); default `max_output_tokens` 10000 with overflow kept at start/end plus a temp-file path; no timers, so a script waiting on a never-settling promise fails immediately; scripts cannot start other codemode scripts. At most four classify/image calls run at once per script; their usage counts toward session cost.
