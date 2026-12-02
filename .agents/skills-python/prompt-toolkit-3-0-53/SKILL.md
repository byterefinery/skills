---
name: prompt-toolkit-3-0-53
description: >
  Python prompt_toolkit 3.0.53, a library for building interactive command
  lines and full screen terminal UIs. Use when replacing input() with rich
  prompts — autocompletion, validation, Pygments syntax highlighting,
  history, auto suggestion, bottom toolbar, vi/emacs modes — or when
  building full screen applications with layouts, containers, widgets, key
  bindings, and filters, as well as choice prompts, dialogs, progress bars,
  formatted text output, and asyncio integration. Covers 3.0.53 changes —
  Python 3.10-3.15, show_numbers ChoiceInput option, lazy __version__.
license: BSD
compatibility: Requires Python 3.10-3.15; wcwidth>=0.1.4; Pygments needed for syntax highlighting
metadata:
  tags:
    - python
    - terminal
    - cli
    - readline
    - prompt-toolkit
---

# prompt-toolkit 3.0.53

prompt_toolkit 3.0.53 (released 2026-07-26) is a library for building powerful interactive command lines in Python. It replaces GNU Readline (rich single-line prompts with completion, validation, and highlighting) and goes further — a layout engine with windows and splits for full screen terminal applications (the same core powers PyVim and pymux). Since 3.0 it is built natively on asyncio and is fully type annotated. Requires Python 3.10-3.15; runtime dependency `wcwidth>=0.1.4`, Pygments for syntax highlighting.

## Overview

Key capabilities:

- **Prompt shortcuts** — `prompt()` / `PromptSession.prompt()` with autocompletion (`WordCompleter`, `NestedCompleter`, custom, fuzzy, threaded), validators, Pygments lexers, history, auto suggestion, bottom toolbar, right prompt, vi mode, multiline input, password input, mouse support, frame, cursor shapes
- **Choice prompt** — `choice()` shortcut (added in 3.0.52) for selecting from a list of options
- **Dialogs** — Whiptail-style dialog windows in pure Python: message, input, yes/no, button, radio list, checkbox list
- **Full screen apps** — `Application` with layered layouts (containers → windows → controls), widgets, key bindings, filters
- **Formatted text** — `print_formatted_text` plus `HTML`, `ANSI`, `FormattedText`, `PygmentsTokens` representations accepted anywhere plain text is accepted
- **Progress bars** — `ProgressBar` context manager with formatters and parallel task support

New in 3.0.53: support for Python 3.14 and 3.15 (minimum is 3.10), `show_numbers` option in `ChoiceInput`, lazy-loaded `__version__`, dialog shortcut return types now include `None` when cancelled. Other fixes: `get_word_before_cursor`, vt100 6x6x6 color cube range, macOS kqueue `OSError` treated as `EOFError`, surrogate pairs in `FileHistory`.

## Usage

Minimal prompt — like `input()` but with Emacs key bindings:

```python
from prompt_toolkit import prompt

text = prompt("Give me some input: ")
print(f"You said: {text}")
```

For multiple inputs, create a `PromptSession` once — it keeps history between calls and takes the same options as `prompt()`, which each call can override:

```python
from prompt_toolkit import PromptSession

session = PromptSession()

while True:
    text = session.prompt("> ", completer=my_completer, validator=my_validator)
    print(f"You said: {text}")
```

In an `asyncio` application, call `await session.prompt_async(...)` instead — `prompt()` is blocking and must never run inside a coroutine:

```python
from prompt_toolkit import PromptSession
from prompt_toolkit.patch_stdout import patch_stdout

async def main():
    session = PromptSession()
    while True:
        with patch_stdout():  # keeps other coroutines' prints from corrupting the prompt
            result = await session.prompt_async("Say something: ")
        print(f"You said: {result}")
```

The repository `examples/` directory contains runnable examples (prompts, choices, dialogs, full-screen, progress-bar, print-text, tutorial); each example explains one idea.

## Gotchas

- **Never call blocking `prompt()` inside an asyncio coroutine** — it would try to run the event loop again. Use `await session.prompt_async()`; in 3.0 asyncio is the default event loop, so `Application.run()` already runs asyncio.
- **Dialog functions return an `Application`, not a result** — call `.run()` (or `await ... .run_async()`) to display the dialog and get the return value. Since 3.0.53 the return type includes `None` when the user cancels.
- **`c-s` and `c-q` cannot be bound** — the terminal captures them for software flow control (the app freezes on `c-s` until `c-q`). Disable with `stty -ixon` if those bindings are essential.
- **Alt/Option/Meta keys arrive as a leading `escape`** — VT100 terminals translate `alt-f` into two keys; bind `('escape', 'f')`. The binding is indistinguishable from typing `escape` then `f`.
- **`complete_while_typing=True` is incompatible with `enable_history_search`** — up/down would conflict; disable history search when using it. Completion is synchronous by default, so wrap slow completers in `ThreadedCompleter` or pass `complete_in_thread=True` to avoid blocking the event loop.
- **`multiline=True` changes what Enter does** — Enter inserts a newline; the user accepts with `Meta+Enter` (or `Escape` then `Enter`). Provide a `prompt_continuation` callable for the continuation prefix.
- **History-based auto suggestion needs a shared history object** — use a `PromptSession` (it creates one `InMemoryHistory` for the session) or pass the same `History` to consecutive `prompt()` calls, or suggestions will not match.
- **Tests must send `\n`** — when feeding input through `create_pipe_input()`, `inp.send_text("hello")` without a trailing newline leaves the app waiting forever.
- **Use `run_in_terminal` (or `in_terminal` in handlers) for printing from key bindings** — printing directly while the prompt is rendered mixes output with the prompt. `patch_stdout()` does the same for prints from other coroutines/threads.
- **Custom Pygments style doubles colors unless you opt out** — pass `include_default_pygments_style=False` when passing both a lexer and a style built with `style_from_pygments_cls`, or the default scheme merges in and changes colors the custom style leaves unset.
- **`show_frame` accepts a filter, not just a bool** — pass `show_frame=~is_done` to show the frame only while waiting for input; a plain `True` keeps it visible after accept.
- **Style class names use dot expansion** — `class:a.b.c` expands to `a`, `a.b`, and `a.b.c` (this is how Pygments tokens style); a style sheet rule for a dotted class must use the full path.
- **Two distinct timeout settings for key sequences** — `Application.ttimeoutlen` decides when a lone `\x1b` is "escape"; `KeyProcessor.timeoutlen` decides how long to wait for a longer match (e.g. binding `a` vs `a`+`b`).
- **`<sigint>` is not `c-c`** — bind `<sigint>` for signals from external sources; `c-c` for the user's Control-C (input is in raw mode, so it is not translated into SIGINT).

## References

- [01-prompts](references/01-prompts.md) — `prompt()` options in depth: completion, validation, history, auto suggestion, toolbars, vi mode, key bindings, multiline, asyncio
- [02-choice-dialogs](references/02-choice-dialogs.md) — `choice()` shortcut and all dialog functions with their styling classnames
- [03-full-screen](references/03-full-screen.md) — building full screen `Application`s: layouts, containers, windows, controls, widgets, focus, modal containers, processors
- [04-styling](references/04-styling.md) — style strings, class names, `Style`, Pygments styles, color depths, style transformations
- [05-key-bindings](references/05-key-bindings.md) — special keys and aliases, key sequences, filters, `ConditionalKeyBindings`, merging, `eager`, asyncio handlers, timeouts, macros
- [06-filters](references/06-filters.md) — `Filter`/`Condition`, built-in filters, combining, `to_filter`
- [07-progress-bars](references/07-progress-bars.md) — `ProgressBar` context manager, parallel tasks, custom formatters, key bindings
- [08-formatted-text](references/08-formatted-text.md) — `print_formatted_text`, HTML/ANSI/FormattedText/PygmentsTokens, `to_formatted_text`
- [09-async-testing](references/09-async-testing.md) — asyncio integration, input hooks, unit testing patterns, type checking, upgrading from 2.x to 3.0
