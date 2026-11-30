# Resources and Packages

Source: `packages/coding-agent/docs/packages.md`, `skills.md`, `prompt-templates.md`, `themes.md`, `mcp.md` in the pi v1.7.0 repo.

## Table of Contents

- [Pi packages](#pi-packages)
- [Skills](#skills)
- [Prompt templates](#prompt-templates)
- [Themes](#themes)
- [MCP servers](#mcp-servers)

## Pi packages

A Pi package is an ordinary directory or npm package that installs and distributes extensions, skills, prompt templates, and themes as one unit. Install from npm, git, URL, or a local path:

```bash
pi install npm:@example/pi-tools@1.0.0
pi install git:github.com/example/pi-tools@v1
pi install ./local-package
```

`pi list` shows configured packages; `pi remove <source>` removes one; `pi update --extensions` reconciles installations; `--local`/`-l` writes declarations to `.pi/settings.json` instead of `~/.pi/agent/settings.json`. A failed install at startup only warns and skips that package's resources (pi retries on next start or `/reload`); `pi install` and `pi update --extensions` report the failure and exit non-zero. Use `-e npm:@example/pi-tools` to try a package for one invocation without adding it to settings (cached under `~/.pi/agent/tmp/extensions/`).

Versioned npm specs are pinned; git tags and commits are pinned too — updates reconcile the checkout but do not move a configured ref. The same package in personal and project settings: the project entry normally replaces the personal one; with `autoload: false` it acts as a filtering delta. Identity is by npm package name, git repository URL (without ref), or resolved absolute path.

Create a package with conventional directories (`extensions/`, `skills/`, `prompts/`, `themes/` plus `package.json`), or an explicit manifest under the `pi` key (arrays accept globs and exclusions; add the `pi-package` keyword for npm gallery eligibility; optional `pi.changelogPath` or `""` to disable the post-update changelog; `pi.image`/`pi.video` for gallery previews). Narrow which resources load per package via the settings object form (`extensions`, `skills`, `prompts` arrays with `[]`, `!pattern`, `+path`, `-path`); filters narrow the manifest but do not expose undeclared resources. `pi config` enables/disables discovered resources and built-in extensions, starting personal (Tab switches scope, `--local` starts project).

Runtime packages imported by extensions go in `dependencies`; pi installs them. Pi supplies `@earendil-works/pi-ai`, `pi-agent-core`, `pi-coding-agent`, `pi-tui`, and `typebox` to extensions — declare those in `peerDependencies` with a `"*"` range and do not bundle them (a physical copy can bypass pi's module mapping and create duplicate classes and registries). Installed packages load with separate module roots; do not rely on shared dependency instances across packages. Review third-party package source before installing — packages can execute extension code and include skills that instruct the model to run programs.

## Skills

A skill is a directory containing `SKILL.md` (frontmatter plus instructions), optionally with `scripts/`, `references/`, and `assets/`. Pi implements the Agent Skills specification; most invalid fields produce warnings rather than stopping startup.

```markdown
---
name: pdf-tools
description: Extract text and tables from PDF files. Use when reading, converting, or inspecting PDFs.
---

# PDF tools

Read `references/formats.md` before converting a document.
```

At startup pi scans configured skill locations and adds each skill's name, description, and path to the system prompt — not the full instructions. When a task matches, the model reads `SKILL.md`. Force loading with `/skill:name` (arguments are appended as a user request). Frontmatter fields: `name`, `description`, `license`, `compatibility`, `metadata`, `allowed-tools` (experimental pre-approved tool list), `disable-model-invocation: true` (hide from automatic model selection; explicit command still works). Names: lowercase letters, numbers, hyphens, no leading/trailing/consecutive hyphens, max 64 chars; descriptions max 1024. Malformed files or skills without descriptions are not loaded; name collisions keep the first discovered skill with a warning.

Discovery: user and project skills directories (conventional directories load recursively), plus the Agent Skills locations `~/.agents/skills/` and `.agents/skills/` — project `.agents/skills/` directories are discovered from the working directory through its ancestors, stopping at the repository root when one exists. The `enableSkillCommands` setting (default true) controls whether skills register `/skill:name` commands. Review project skills and their supporting files before granting project trust.

## Prompt templates

A Markdown file becomes a `/` command; the filename is the command name. Place it in the user or project prompts directory (conventional directories load direct `.md` children only; settings and packages can select nested files).

```markdown
---
description: Review staged git changes
argument-hint: "[focus]"
---
Review the staged changes. Focus on ${1:-correctness, security, and error handling}.
```

`description` appears in command completion (omitted: first non-empty line). `argument-hint` uses `<required>` and `[optional]` brackets. Substitutions: `$1`/`$2`/… positional, `$@`/`$ARGUMENTS` all arguments, `${1:-default}`, `${@:-default}`, `${@:N}`, `${@:N:L}`. Arguments follow shell-like quoting (a quote starts quoting only at the beginning of an argument; unmatched quotes stay as text; a backslash before the same quote character inside a quoted argument is literal). Extensions receive raw input first through the `input` event unless an extension command with the same name handles it. Run `/reload` after adding or changing a template.

## Themes

Themes provide terminal colors. The `theme` setting selects a built-in or custom theme name; `system` derives colors from the terminal theme. Custom themes are JSON files in `themes/` directories (user, project, or package); `--theme <path>` and `--use-theme <name>` override per run, `--no-themes` disables discovery, and `pi config` lists them. Format details are in the repo's `themes.md`.

## MCP servers

Pi connects to Model Context Protocol servers over stdio or streamable HTTP (legacy SSE is not supported). Quick setup:

```bash
pi mcp add filesystem -- npx -y @modelcontextprotocol/server-filesystem .
pi mcp list
pi mcp add docs --url https://example.com/mcp --bearer-token-env-var DOCS_TOKEN
```

User-level servers live in `~/.pi/agent/mcp.json`; project servers in `.pi/mcp.json` (read only after project trust). A project entry replaces a user-level entry with the same name; a project entry without `command`, `url`, or `type` overrides only `enabled`, `exposure`, and `toolExposure`. Keep personal servers and servers with credentials in the user-level file.

Configuration format (matches other MCP clients): stdio servers use `command` (one executable, not a shell string), `args`, `env`, `cwd` (relative cwd resolves against the session directory); HTTP servers use `url` and `headers`. Both support `timeout` (seconds, default 60), `enabled: false`, `exposure`/`toolExposure`, and `description`. `env`/`headers` values accept `${NAME}` interpolation or a whole-value `!command`. Server names: letters, digits, `_`, `-` only. Invalid entries are reported and skipped without preventing other servers from connecting.

OAuth: remote servers needing OAuth (such as Sentry) need no credentials in `mcp.json` — `/mcp` shows "Sign in" when the server rejects the connection; sign in with `/mcp login <server>` or `pi mcp login <server>` (over SSH, paste the redirected URL). Tokens are stored in `~/.pi/agent/mcp-auth.json` and refreshed; sign-out deletes them. Credentials belong to a server name and URL pair. Advanced OAuth options: `oauth.clientId`/`clientSecret`/`callbackPort`/`callbackUrl`/`clientName`/`clientRegistration` (`auto`/`dcr`/`cimd`)/`authServerMetadataUrl`.

Tool exposure — each server tool registers as `mcp__<server>__<tool>`:

| Exposure | Behavior | Typical use |
|---|---|---|
| `codemode` (default) | Callable from codemode scripts, not declared to the model; scripts find tools with `searchTools()`/`ALL_TOOLS` | General MCP servers |
| `deferred` | Not declared until `tool_search` loads a match for the next model call | Large servers whose tools should be called directly after discovery |
| `direct` | Declared to the model like a built-in tool and also callable from codemode | Small, frequently used tool sets |
| `hidden` | Registered but unreachable | Servers or tools that should remain unavailable |

`toolExposure` overrides per tool (exact names or `*` patterns; exact wins). Pi activates `codemode` when a `codemode`-exposure server connects and `tool_search` for `deferred` servers; `autoEnableCodemode: false` beside `mcpServers` prevents the first. Text results over 20 KB reach the model with their middle truncated (full text saved to a temp file); codemode scripts receive the complete result. Resource tools `list_mcp_resources`, `list_mcp_resource_templates`, and `read_mcp_resource` appear when servers offer resources. Every MCP call passes through the tool pipeline, so extension `tool_call`/`tool_result` handlers (permission gates) apply. Extensions can add servers with `pi.registerMcpServer()` (current session only) or replace built-in MCP support by registering `/mcp`. Diagnostics: `pi mcp list` (exit 1 on problems), server logs in `~/.pi/agent/mcp.log`, connection errors in `/mcp`. Migration recipes from Claude Desktop/Cursor, VS Code, Codex, and OpenCode are in the repo's `mcp.md`.
