# Security and Platforms

Source: `packages/coding-agent/docs/security.md`, `containerization.md`, `windows.md`, `termux.md`, `tmux.md`, `terminal-setup.md` in the pi v1.7.0 repo.

## Table of Contents

- [Security model](#security-model)
- [Project trust](#project-trust)
- [Containerization](#containerization)
- [Windows and WSL](#windows-and-wsl)
- [Termux on Android](#termux-on-android)
- [tmux](#tmux)
- [Terminal setup](#terminal-setup)

## Security model

Treat model-generated commands and code as untrusted. Pi can read, change, and execute files with the permissions of the account that started it, and it does not ask for approval before every tool call. Extensions, package installers, language servers, and other child processes run with those same permissions unless an OS or virtualization boundary restricts them. Files, comments, instructions, command output, and model responses can steer the model through prompt injection. Project trust controls which project resources load at startup, but it does not make content or actions safe; watching the transcript, using project trust, and reviewing changes do not create a security boundary.

Safety comes from limiting what pi can access and affect: only provide the files and services required for the task, keep credentials out of the environment where possible (or use narrowly scoped, short-lived credentials), and restrict network access when commands do not need it. Use snapshots, backups, or version control before substantial changes, and review diffs and generated output before applying them elsewhere.

## Project trust

Project trust gates most settings and resources supplied by a working folder. Pi requires a trust decision when it finds any of these from the current directory: `.pi/settings.json`, `.pi/mcp.json`, `.pi/extensions`/`.pi/skills`/`.pi/prompts`/`.pi/themes`, `.pi/SYSTEM.md` or `.pi/APPEND_SYSTEM.md`, and project `.agents/skills` in the current or an ancestor directory. A bare `.pi` directory does not require trust. Exception: the project `sessionDir` setting is read before trust is resolved.

Decision order: a command-line `--approve`/`--no-approve` override applies first; then user-level and command-line extensions may handle the `project_trust` event (the first yes/no wins); then the closest saved decision in `~/.pi/agent/trust.json` (canonical directory paths); then the global `defaultProjectTrust` setting (`"ask"` default, agent-directory only). `/trust` saves a decision for future processes. In non-interactive print/JSON/RPC modes there is no prompt: `"always"` loads protected resources, `"ask"` or `"never"` skips them — use `--approve`/`--no-approve` for explicit one-time decisions.

Declining trust skips protected resources, but context files (`AGENTS.override.md`, `AGENTS.md`, `CLAUDE.md`) load regardless of trust unless context loading is disabled. Treat folder instructions as untrusted input even when trust is declined.

## Containerization

| Method | Where pi runs | What is isolated | Best for |
|---|---|---|---|
| Plain Docker | Container | Pi, built-in tools, `!` commands, extensions | A straightforward local container boundary |
| Docker Sandboxes | Managed sandbox | Same; a proxy keeps the real provider credential on the host | Managed local isolation without exposing the real key |
| OpenShell | Local or remote sandbox | Same, with policy-controlled credentials and inference routing | Filesystem, process, network, and credential policies |
| Gondolin extension | Host (tools in a local Linux micro-VM) | Built-in tools and `!` commands only | Host interface with isolated tool execution |

An isolated process can still affect whatever you expose: a read-write mount lets pi modify those host files; mounting `~/.pi/agent` exposes credentials, settings, extensions, and sessions; passed environment variables and network access are available inside. Plain Docker example from the docs:

```dockerfile
FROM node:24-bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends bash ca-certificates git ripgrep \
  && rm -rf /var/lib/apt/lists/*
RUN npm install -g --ignore-scripts @earendil-works/pi-coding-agent
WORKDIR /workspace
ENTRYPOINT ["pi"]
```

```bash
docker run --rm -it -e ANTHROPIC_API_KEY -v "$PWD:/workspace" -v pi-agent-home:/root/.pi/agent pi-sandbox
```

Do not mount the host's `~/.pi/agent` unless the container should have your host pi configuration and credentials; use read-only mounts or copy files in/out when writes should not affect the host. With Docker Sandboxes, configure credentials before creating the sandbox and do not run `/login` inside it. The method changes where extensions run: whole-process isolation moves extensions too; tool-only isolation (Gondolin) leaves other extension tools on the host.

## Windows and WSL

Native Windows uses Git Bash by default for the `bash` tool and `!` commands; WSL uses the Linux environment. Bash resolution order: `shellPath` from settings, Git Bash under `%ProgramFiles%\Git\bin`, `%ProgramFiles(x86)%\Git\bin`, the Git for Windows installation providing `git.exe` on PATH (Git 2.47+), then `bash.exe` on PATH (Cygwin, MSYS2, legacy WSL). Verify with `!printf 'Bash is working\n'`.

The optional `powershell` tool (native Windows only) runs commands through `pwsh.exe` when available, falling back to Windows PowerShell, started with `-NoProfile -NonInteractive -ExecutionPolicy Bypass`. Replace `bash` with it via `defaultTools`: `["read", "powershell", "edit", "write"]` or `["-bash", "+powershell"]`. `!`/`!!` editor commands always use Bash. Windows Terminal reserves some Alt shortcuts; `terminal-setup.md` documents alternatives such as forwarding Shift+Enter.

## Termux on Android

Text input, file tools, and shell commands are supported; clipboard text needs Termux:API (image paste not supported). Install Termux from GitHub or F-Droid (not the deprecated Google Play build), then:

```bash
pkg update && pkg upgrade
pkg install nodejs git
npm install -g --ignore-scripts @earendil-works/pi-coding-agent
pi --version
```

Grant shared-storage permission once via the documented Termux command to reach Android shared storage.

## tmux

tmux can report `Shift+Enter`, `Ctrl+Enter`, and plain `Enter` as the same key. For tmux 3.5+, add to `~/.tmux.conf`:

```tmux
set -g extended-keys on
set -g extended-keys-format csi-u
```

Then restart the tmux server (`tmux kill-server && tmux`, saving work first) and verify that Shift+Enter inserts a line and Enter submits. tmux 3.2–3.4 uses the older-version configuration documented in the repo.

## Terminal setup

Terminal support for mouse input, keyboard shortcuts, and inline images varies. The repo's `terminal-setup.md` covers Kitty, iTerm2 (including slow fullscreen scrolling), Apple Terminal, Ghostty, WezTerm (including forwarding Alt+Enter on macOS), Alacritty, VS Code and Zed integrated terminals, Windows Terminal, xfce4-terminal/Terminator, and IntelliJ IDEA, plus WSL IME candidate-window positioning, recovering the terminal after pi was killed, and program status/resume (OSC 7501/7577). Override capability detection with `PI_IMAGE_PROTOCOL`, `PI_TRUE_COLOR`, `PI_HYPERLINKS`, `PI_HARDWARE_CURSOR`, and `PI_TUI_ESC_TIMEOUT` (raise it if Alt-key input is misread as Escape). `terminal.*` settings override the same detections from within pi.
