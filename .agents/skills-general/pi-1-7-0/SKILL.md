---
name: pi-1-7-0
description: Work with the pi (Earendil Works) minimal, extensible coding-agent harness, version 1.7.0. Covers installing and running the interactive terminal agent, print, JSON, and RPC modes, model and provider selection, branching sessions and compaction, TypeScript extensions, Pi packages, skills, prompt templates, themes, MCP servers, the TypeScript SDK, codemode scripts, virtual models, and security or platform guidance. Use when working with the pi coding agent CLI, the @earendil-works/pi-coding-agent package, or building on its SDK, RPC, or extension APIs.
license: MIT
compatibility: Pi requires Node.js 22.19+ for npm installs; the pi.dev installers can provide Node.
metadata:
  tags:
    - agent
    - cli
    - typescript
---

# pi 1.7.0

## Overview

pi is a minimal, extensible agent harness that runs in your terminal. Give it a goal and a working folder, and it inspects files, runs commands, edits content, and works through multi-step tasks using a model you choose. It ships with built-in tools (`read`, `bash`, `edit`, `write` enabled by default; `grep`, `find`, `ls`, and `powershell` available) and deliberately skips features like sub-agents and plan mode — you customize pi, or ask it to build what you want.

v1.7.0 is a monorepo (`earendil-works/pi`) whose main artifact is `@earendil-works/pi-coding-agent`. Four interfaces share the same agent and session machinery: the interactive terminal UI, one-shot print and JSON modes, a long-lived RPC mode, and the in-process TypeScript SDK.

Customization is layered, from least to most powerful:

| Need | Mechanism |
|---|---|
| Persistent instructions for a folder | `AGENTS.md` / `CLAUDE.md` context files |
| Reuse a prompt from the `/` menu | Prompt templates (Markdown files) |
| Task-specific instructions plus files | Skills (`SKILL.md` directories) |
| Executable tools, commands, event handlers | Extensions (TypeScript modules) |
| Custom terminal components | TUI library (`@earendil-works/pi-tui`) |
| Unsupported model services | `models.json` endpoints or provider extensions |
| Distribute several resources | Pi packages (npm or git) |

## Usage

Install and start:

```bash
curl -fsSL https://pi.dev/install.sh | sh   # pins dependencies; update later with `pi update`
# or: npm install -g --ignore-scripts @earendil-works/pi-coding-agent   # needs Node 22.19+
cd /path/to/project && pi
```

Inside pi, run `/login` to connect a provider, `/model` to pick a model, and `/thinking` to set the reasoning level. Type `@` to search for files to attach, paste or drag images in, prefix a line with `!` to run a shell command and feed its output to the model, or `!!` to run without feeding output.

Common entry points:

```bash
pi --print "Summarize this repo"                    # one-shot; final assistant text on stdout
git diff | pi --print "Review this change"          # piped stdin is prepended to the first prompt
pi --mode json "Inspect this repo" > events.jsonl   # JSONL event stream
pi --mode rpc --no-session                          # JSONL commands on stdin, long-lived
pi --continue                                       # resume the most recent session for this directory
pi -t read,bash --extension ./review.ts             # override tools and resources for one run
pi install npm:@scope/pkg && pi list && pi config   # manage Pi packages
pi mcp add fs -- npx -y @modelcontextprotocol/server-filesystem .
pi auth login <provider> / pi auth check --provider <p>
```

Workflow guidance:

- Work interactively, then resume later with `pi --continue` or the `/resume` picker.
- Explore alternative approaches with `/tree`, `/fork`, or `/clone`; reduce sent history with `/compact`.
- Run `/reload` after manually changing settings, keybindings, extensions, skills, templates, themes, or context files in a running session.
- Automate with print/JSON/RPC modes or the SDK; use the `codemode` tool for parallel tool calls, decision models, and image models.
- Containerize pi (Docker, OpenShell, Gondolin) for untrusted or unattended work — pi has no built-in permission system.

## Gotchas

- **No sandbox by default** — pi's tools and extensions run with the operating-system permissions of the pi process, and pi does not ask approval before every tool call. Project trust only gates which project resources load at startup, not what tool calls can reach. Read [08-security-and-platforms](references/08-security-and-platforms.md) before untrusted or unattended use.
- **Context files load even when trust is declined** — `AGENTS.md` and `CLAUDE.md` discovery does not require project trust. Treat instructions in a folder as untrusted input.
- **`--tools` with plain names replaces the whole selection** — name every tool you want, or use only `+name`/`-name` entries to adjust the defaults (for example `--tools +codemode`). Mixing the two styles is an error; `--exclude-tools` is the pattern-based way to disable tools.
- **`codemode` and `tool_search` are off by default** — pi enables `codemode` when an MCP server with `codemode` exposure connects and `tool_search` for `deferred` servers. Otherwise enable them with `"defaultTools": ["+codemode"]` in settings or `--tools`.
- **`pi update` cannot update a Nix-provided pi** — use `nix profile upgrade pi`; package and model-catalog updates still work. npm installs do not pin transitive dependencies, so prefer the pi.dev installer when pinned updates matter.
- **A session's working directory never changes** — it is recorded at creation. `--resume`/`/resume` open a session in its own directory, which may differ from where you are; `--continue` picks the most recent session for the current directory.
- **Compaction never deletes history** — it appends a summary entry; original entries remain in the session tree and still appear in exports and accounting.
- **Decision and image models do not appear in `/model`** — the model reaches them only through codemode (`models.classify()`, `models.generateImages()`) or extensions (`ctx.modelRegistry`).
- **JSON and RPC framing is strict JSONL** — split records on LF only (Node `readline` also splits on U+2028/U+2029, which are valid inside JSON strings). Stdout is reserved for protocol records; write diagnostics to stderr and keep reading stdout continuously or pi stalls when the pipe buffer fills.
- **Extensions execute in-process with full permissions** — review third-party extension and package code before installing it. Never list pi's host-provided packages (`@earendil-works/pi-ai`, `pi-agent-core`, `pi-coding-agent`, `pi-tui`, `typebox`) in a package's `dependencies`; declare them in `peerDependencies` with a `"*"` range.
- **`auth.json` and session files contain sensitive data** — review sessions before `/export` or `/share`; they can include prompts, tool output, file contents, and credentials exposed during the conversation.
- **`/reload` is required after manual edits** — settings, keybindings, resources, and context files changed while pi runs are not picked up automatically.

## References

- [01-install-and-cli](references/01-install-and-cli.md) — install and update paths, interactive vs print/JSON/RPC modes, CLI options, `install`/`update`/`auth`/`mcp` subcommands
- [02-configuration](references/02-configuration.md) — agent directory and project `.pi` layout, context files, settings reference, environment variables
- [03-models-and-providers](references/03-models-and-providers.md) — model and thinking selection, provider credentials and env vars, `models.json` compatible endpoints, local llama.cpp models, decision and image models
- [04-sessions](references/04-sessions.md) — session tree, branching and compaction behavior, session JSONL file format, storage, export and share
- [05-extensions](references/05-extensions.md) — extension module structure, locations, imports, lifecycle events, `ExtensionAPI` methods, custom tools and UI
- [06-resources-and-packages](references/06-resources-and-packages.md) — Pi packages, skills, prompt templates, themes, MCP server configuration and tool exposure
- [07-automation](references/07-automation.md) — TypeScript SDK, JSON event stream, RPC protocol and commands, codemode script API
- [08-security-and-platforms](references/08-security-and-platforms.md) — trust model, containerization patterns, Windows/WSL, Termux, tmux, terminal setup
