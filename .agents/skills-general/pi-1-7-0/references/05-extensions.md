# Extensions

Source: `packages/coding-agent/docs/extensions.md` in the pi v1.7.0 repo.

## Table of Contents

- [What extensions are](#what-extensions-are)
- [Quick start](#quick-start)
- [Locations and loading](#locations-and-loading)
- [Available imports](#available-imports)
- [Extension styles](#extension-styles)
- [Events](#events)
- [ExtensionContext](#extensioncontext)
- [ExtensionAPI methods](#extensionapi-methods)
- [Custom tools and UI](#custom-tools-and-ui)

## What extensions are

Extensions are TypeScript modules that extend pi's behavior: subscribe to lifecycle events, register custom tools callable by the LLM, add commands, shortcuts, and CLI flags, register providers and virtual models, add MCP servers, customize compaction and rendering, and persist session state.

An extension runs inside the Pi process with the same operating-system permissions and can inspect prompts, tool calls, files, credentials, and session history — load extensions only from sources you trust. Typical use cases include permission gates (confirm before `rm -rf`), git checkpointing, path protection, custom compaction, interactive tools, stateful tools, and external integrations. Working examples live in `packages/coding-agent/examples/extensions/` in the repo.

## Quick start

Create `~/.pi/agent/extensions/my-extension.ts`:

```typescript
import { type ExtensionAPI, isToolCallEventType } from "@earendil-works/pi-coding-agent";
import { Type } from "typebox";

export default function (pi: ExtensionAPI) {
  pi.on("session_start", async (_event, ctx) => {
    ctx.ui.notify("Extension loaded!", "info");
  });

  pi.on("tool_call", async (event, ctx) => {
    if (isToolCallEventType("bash", event) && event.input.command.includes("rm -rf")) {
      const ok = await ctx.ui.confirm("Dangerous!", "Allow rm -rf?");
      if (!ok) return { block: true, reason: "Blocked by user" };
    }
  });

  pi.registerTool({
    name: "greet",
    label: "Greet",
    description: "Greet someone by name",
    parameters: Type.Object({ name: Type.String({ description: "Name to greet" }) }),
    async execute(toolCallId, params, signal, onUpdate, ctx) {
      return { content: [{ type: "text", text: `Hello, ${params.name}!` }], details: {} };
    },
  });

  pi.registerCommand("hello", {
    description: "Say hello",
    handler: async (args, ctx) => { ctx.ui.notify(`Hello ${args || "world"}!`, "info"); },
  });
}
```

Test with `pi -e ./my-extension.ts` (repeatable flag; use it only for quick tests). Extensions are loaded via jiti, so TypeScript works without compilation. An async factory is awaited before startup continues — initialization completes before `session_start` and before queued provider registrations flush. Do not start background resources (processes, sockets, watchers, timers) from the factory; defer to `session_start` or the command/tool that needs them, and register an idempotent `session_shutdown` handler to close them.

## Locations and loading

Auto-discovered from trusted locations (discovery goes one level deep; larger packages declare entry points in a `package.json` manifest):

| Location | Scope |
|---|---|
| `~/.pi/agent/extensions/*.ts` or `*.js` | Global (all projects) |
| `~/.pi/agent/extensions/*/index.ts` or `index.js` | Global (subdirectory) |
| `~/.pi/agent/extensions/*/package.json` with a `pi.extensions` field | Global (subdirectory with manifest) |
| `.pi/extensions/...` (same layouts) | Project-local, loaded only after the project is trusted |

Additional paths come from `settings.json` `extensions` arrays; built-in extensions appear as `builtin:<name>` entries (`builtin:mcp`, `builtin:llama.cpp`, `builtin:codemode`, `builtin:tool-search`) and are disabled with `-builtin:<name>`. Extensions in auto-discovered locations hot-reload with `/reload`. Share extensions via Pi packages (npm or git).

## Available imports

| Package | Purpose |
|---|---|
| `@earendil-works/pi-coding-agent` | Extension types (`ExtensionAPI`, `ExtensionContext`, events) and helpers |
| `@earendil-works/pi-agent-core` | Agent message and tool types |
| `typebox`, `typebox/compile`, `typebox/value` | Schema definitions for tool parameters |
| `@earendil-works/pi-ai` | AI utilities (`StringEnum`, transcript helpers, model types); also `pi-ai/compat`, `/models`, `/oauth`, `/providers/all` for provider construction and OAuth |
| `@earendil-works/pi-tui` | TUI components for custom rendering |

Pi maps these imports to its own copies, so extensions share pi's classes and registries. Node.js built-ins (`node:fs`, `node:path`, ...) are available. npm dependencies work too: add a `package.json` next to the extension (or in a parent), run `npm install`, and `node_modules/` imports resolve automatically. For distributed packages, runtime deps must be in `dependencies` (not `devDependencies`), and host-provided packages go in `peerDependencies` with a `"*"` range, never `dependencies`.

Tool parameters are validated as JSON Schema (pi-schema) whatever built the schema; TypeBox schemas work unchanged. Loosely typed arguments are coerced (numeric strings to numbers, `"true"` to `true`, a single value to a one-item array). TypeBox refinements (`Type.Refine()`) are not run — check such constraints in `execute()`; `Type.BigInt()`, `Type.Undefined()`, `Type.Void()` reject every argument.

## Extension styles

- **Single file** — `~/.pi/agent/extensions/my-extension.ts`
- **Directory with `index.ts`** — multi-file extensions; `index.ts` is the entry point
- **Package with dependencies** — subdirectory with its own `package.json` (declare deps and a `pi.extensions` entry list), `node_modules/` after `npm install`

## Events

Lifecycle: a prompt starts a run. First, extension commands (`/name`) run their handler (the `input` event does not fire for them). Then `input` handlers can intercept or transform the text, skill commands and prompt templates expand, and `before_agent_start` runs before the agent loop. The run repeats turns (turn start → assistant response → tool calls → results), then checks whether queued work starts another low-level run; `agent_settled` fires when pi will not continue automatically.

Event names by category:

- **Startup**: `project_trust`
- **Resources**: `resources_discover`, `mcp_servers_change`
- **Session**: `session_start`, `session_info_changed`, `session_before_switch`, `session_before_fork`, `session_before_compact` / `session_compact` / `session_compact_failed`, `session_before_tree` / `session_tree`, `session_shutdown`
- **Agent**: `before_agent_start`, `agent_start` / `agent_end`, `agent_before_settle` / `agent_settled`, `ui_prompt_start` / `ui_prompt_end`, `turn_start` / `turn_end`, `message_start` / `message_update` / `message_end`, `tool_execution_start` / `tool_execution_update` / `tool_execution_end`, `context`, `context_with_system`, `before_provider_headers`, `before_provider_request`, `after_provider_response`, `provider_stream_event`, `cache_warming_decision`
- **Model**: `model_select`, `thinking_level_select`
- **Tool**: `tool_call` (may return `{ block: true, reason }`), `tool_result`
- **User bash**: `user_bash`
- **Input**: `input`

`before_agent_start`'s `event.messageType` distinguishes `"user"` (prompt or `sendUserMessage()`, with `prompt` and `images`) from `"custom"` (`sendMessage(..., { triggerTurn: true })` while idle).

## ExtensionContext

`ctx` in event handlers: `ctx.ui` (user interaction), `ctx.mode`, `ctx.hasUI`, `ctx.cwd`, `ctx.isProjectTrusted()`, `ctx.sessionManager`, `ctx.modelRegistry` / `ctx.model` / `ctx.thinkingLevel` / `ctx.scopedModels`, and `ctx.signal` (abort signal). `ctx.ui` offers `notify`, `select`, `confirm`, `input`, `setStatus` (footer status), `setWidget` (widget above the editor), and `custom()` for full TUI components with keyboard input. Extensions can also stream model calls through `ctx.modelRegistry`.

## ExtensionAPI methods

- `pi.on(event, handler)` — subscribe to events
- `pi.registerTool(...)` — register a custom tool callable by the LLM
- `pi.registerCommand(name, { description, handler })` — register `/name` commands
- `pi.registerShortcut(key, ...)` / `pi.registerFlag(name, ...)` — keybindings and CLI flags
- `pi.sendMessage(...)` / `pi.sendUserMessage(text | blocks, opts)` — inject messages; `deliverAs` is required while streaming (`"steer"`, `"followUp"`, or `"nextTurn"`); `triggerTurn` starts an LLM response when idle; `expandPromptTemplates` dispatches commands and templates
- `pi.appendEntry(customType, data)` — persist extension state that survives restarts (custom entry, not part of LLM context)
- `pi.setSessionName(name)` / `pi.setLabel(entryId, label)` — session metadata
- `pi.setActiveTools(names)` / `pi.getAllTools()` — control and inspect the active tool set
- `pi.setThinkingLevel(level)` — change the thinking level
- `pi.events.on(name, cb)` / `pi.events.emit(name, data)` — extension-to-extension events
- `pi.registerProvider(name, config)` — register a model provider (async factories can fetch model lists at startup; `refreshModels` for lists that change at runtime)
- `pi.registerVirtualModel(...)` — register a virtual model that routes each request to a physical model
- `pi.registerMcpServer(name, config)` — add an MCP server for the current session
- `pi.registerMarkdownTransformer(fn, opts)` / `pi.registerEntryRenderer(customType, renderer)` — customize rendering

## Custom tools and UI

`registerTool` takes `name`, `label`, `description`, `parameters` (TypeBox/JSON Schema), and `execute(toolCallId, params, signal, onUpdate, ctx)` returning `{ content, details }`. Tools can be exposed directly or deferred (loaded on demand by `tool_search`); extensions can declare `reachesTools` so pi knows when their calls need MCP servers. Use `ctx.ui.custom()` for complex interactive UIs and `pi.registerEntryRenderer` to render your `appendEntry` state in the TUI.
