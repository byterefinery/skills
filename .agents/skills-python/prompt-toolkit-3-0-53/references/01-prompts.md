# Prompts — `prompt()` and `PromptSession` in depth

Source: `docs/pages/asking_for_input.rst` (prompt_toolkit 3.0.53).

## Contents

- [PromptSession](#promptsession)
- [Syntax highlighting](#syntax-highlighting)
- [Colors](#colors)
- [Autocompletion](#autocompletion)
- [Input validation](#input-validation)
- [History](#history)
- [Auto suggestion](#auto-suggestion)
- [Bottom toolbar and right prompt](#bottom-toolbar-and-right-prompt)
- [Vi mode and editing modes](#vi-mode-and-editing-modes)
- [Custom key bindings](#custom-key-bindings)
- [Other prompt options](#other-prompt-options)
- [Asyncio](#asyncio)
- [Reading raw keys](#reading-raw-keys)

## PromptSession

Instead of calling `prompt()` repeatedly, create a `PromptSession` once and call its `.prompt()` method. Advantages:

- Input history is kept between consecutive `.prompt()` calls (it uses an `InMemoryHistory` for the entire session by default).
- The session constructor and the `.prompt()` method accept about the same arguments; session-level values can be overridden per call.

```python
from prompt_toolkit import PromptSession

session = PromptSession()
text1 = session.prompt()
text2 = session.prompt()
```

## Syntax highlighting

Any Pygments lexer can be used by wrapping it in `PygmentsLexer`; a custom lexer can be written by implementing the `Lexer` abstract base class.

```python
from pygments.lexers.html import HtmlLexer
from prompt_toolkit.shortcuts import prompt
from prompt_toolkit.lexers import PygmentsLexer

text = prompt("Enter HTML: ", lexer=PygmentsLexer(HtmlLexer))
```

The default Pygments colorscheme is included in the default style. To use a different Pygments style, wrap the style class with `style_from_pygments_cls` and pass `include_default_pygments_style=False` (otherwise both styles merge and the custom style's missing colors fall back to the default scheme):

```python
from pygments.styles import get_style_by_name
from prompt_toolkit.lexers import PygmentsLexer
from prompt_toolkit.styles.pygments import style_from_pygments_cls
from pygments.lexers.html import HtmlLexer

style = style_from_pygments_cls(get_style_by_name("monokai"))
text = prompt(
    "Enter HTML: ",
    lexer=PygmentsLexer(HtmlLexer),
    style=style,
    include_default_pygments_style=False,
)
```

## Colors

Colors for syntax highlighting come from a `Style` instance (default: a neutral built-in style). `Style.from_dict` is the simple way:

```python
from prompt_toolkit.styles import Style

our_style = Style.from_dict({
    "pygments.comment": "#888888 bold",
    "pygments.keyword": "#ff88ff bold",
})

text = prompt("Enter HTML: ", lexer=PygmentsLexer(HtmlLexer), style=our_style)
```

The style dictionary is similar to Pygments style dictionaries, with differences:

- The `roman`, `sans`, `mono`, `border` options are ignored.
- Additions: `blink`, `noblink`, `reverse`, `noreverse`.
- Colors can be `#ff0000` hex or built-in ANSI color names (mapped to the terminal's 16-color palette).

Coloring the prompt text itself: the message can be any formatted text (including a list of `(style, text)` tuples or a callable returning one). Class names reference the style sheet:

```python
style = Style.from_dict({
    "username": "#884444",
    "host":     "#00ffff bg:#444400",
    "path":     "ansicyan underline",
})
message = [
    ("class:username", "john"),
    ("class:at",       "@"),
    ("class:host",     "localhost"),
    ("class:path",     "/user/john"),
    ("class:pound",    "# "),
]
text = prompt(message, style=style)
```

Colors default to the 256-color palette; pass `color_depth=ColorDepth.TRUE_COLOR` (from `prompt_toolkit.output`) for 24-bit true color.

## Autocompletion

Pass a `completer` implementing the `Completer` abstract base class.

- **`WordCompleter`** — completes the last word before the cursor with any of the given words:

  ```python
  from prompt_toolkit.completion import WordCompleter

  text = prompt("Enter HTML: ", completer=WordCompleter(["<html>", "<body>"]))
  ```

- **Nested completion** — `NestedCompleter.from_nested_dict` for hierarchical CLIs (router/switch style). A `None` value means no further completion at that point; a dict whose values are all `None` can be replaced with a set.

  ```python
  from prompt_toolkit.completion import NestedCompleter

  completer = NestedCompleter.from_nested_dict({
      "show": {"version": None, "ip": {"interface": {"brief"}}},
      "exit": None,
  })
  ```

- **Custom completer** — implement `get_completions(self, document, complete_event)` as a generator yielding `Completion` instances. Each completion carries text and a `start_position`; a negative `start_position` deletes that many characters before the cursor (fixes case, typos in fuzzy completion).

  ```python
  from prompt_toolkit.completion import Completer, Completion

  class MyCustomCompleter(Completer):
      def get_completions(self, document, complete_event):
          yield Completion("completion", start_position=0)

  text = prompt("> ", completer=MyCustomCompleter())
  ```

- **Styling individual completions** — each `Completion` can take a `style` (inline style string or `class:...`), and `display` can be formatted text (e.g. `HTML`) combined with `style`.
- **Fuzzy completion** — `FuzzyCompleter` wraps any completer so substrings match (typing `djm` finds `django_migrations`); `FuzzyWordCompleter` is a `WordCompleter` wrapped in `FuzzyCompleter`.
- **Complete while typing** — `complete_while_typing=True` shows completions while typing, not only on Tab. Incompatible with `enable_history_search` (up/down keys would conflict).
- **Asynchronous completion** — since 2.0 completion is synchronous: slow completions block the event loop. Wrap the completer in `ThreadedCompleter` or pass `complete_in_thread=True`.

Other completers in `prompt_toolkit.completion`: `PathCompleter` / `ExecutableCompleter` (filesystem), `DeduplicateCompleter`, `DynamicCompleter`, `ConditionalCompleter`, `merge_completers`.

## Input validation

A validator implements `Validator.validate(document)` and raises `ValidationError` (with `message` and optional `cursor_position`) when input is unacceptable. Otherwise the prompt shows an error and moves the cursor.

```python
from prompt_toolkit.validation import Validator, ValidationError

class NumberValidator(Validator):
    def validate(self, document):
        text = document.text
        if text and not text.isdigit():
            raise ValidationError(
                message="This input contains non-numeric characters",
                cursor_position=text.index(next(c for c in text if not c.isdigit())),
            )

number = int(prompt("Give a number: ", validator=NumberValidator()))
```

- By default validation runs in real time while typing; `validate_while_typing=False` validates only after Enter.
- Heavy validators: wrap in `ThreadedValidator`.
- `Validator.from_callable(fn, error_message=..., move_cursor_to_end=...)` builds a validator from a plain function (no custom cursor position possible this way).

## History

A `History` object tracks previously entered strings for the up-arrow.

- `PromptSession` uses `InMemoryHistory` for the session by default — history works out of the box.
- To persist to disk, pass `FileHistory("~/.myhistory")` to `PromptSession(history=...)` or `prompt(history=...)`.

## Auto suggestion

Fish-shell-style gray suggestions behind the current input. `AutoSuggestFromHistory` compares against history; right arrow / `c-e` inserts the whole suggestion, `alt-f` inserts the first word.

```python
from prompt_toolkit import PromptSession
from prompt_toolkit.auto_suggest import AutoSuggestFromHistory

session = PromptSession()

while True:
    text = session.prompt("> ", auto_suggest=AutoSuggestFromHistory())
    print(f"You said: {text}")
```

For history-based suggestions to work, one `History` object must be shared between consecutive prompt calls — `PromptSession` does this for you. Any `AutoSuggest` implementation can be passed.

## Bottom toolbar and right prompt

- **`bottom_toolbar`** — plain text, formatted text, or a callable returning either (callables are re-evaluated on every render, so dynamic info works). The toolbar is always erased when the prompt returns. Default class name `bottom-toolbar` (also used for the background); the default style is reversed, so set a background rather than a foreground:

  ```python
  from prompt_toolkit.formatted_text import HTML

  def bottom_toolbar():
      return HTML('This is a <b><style bg="ansired">Toolbar</style></b>!')

  text = prompt("> ", bottom_toolbar=bottom_toolbar)
  ```

- **`rprompt`** — right prompt (ZSH `RPROMPT` equivalent): plain text, formatted text, or a callable. The class `rprompt` is used for styling.

## Vi mode and editing modes

`prompt()` uses Emacs bindings by default; pass `vi_mode=True` for Vi. The underlying `Application` has an `editing_mode` attribute (`EditingMode.EMACS` / `EditingMode.VI`) that can be switched at runtime (e.g. from a key binding), and the cursor shape can follow the mode via `ModalCursorShapeConfig`.

## Custom key bindings

Pass a `KeyBindings` instance to `key_bindings=`. `@bindings.add("c-t")` registers a handler; the docstring becomes the description.

```python
from prompt_toolkit import prompt
from prompt_toolkit.application import run_in_terminal
from prompt_toolkit.key_binding import KeyBindings

bindings = KeyBindings()

@bindings.add("c-t")
def _(event):
    def print_hello():
        print("hello world")
    run_in_terminal(print_hello)  # keeps print output from mixing with the prompt

@bindings.add("c-x")
def _(event):
    event.app.exit()

text = prompt("> ", key_bindings=bindings)
```

- Bindings can be enabled conditionally with a `filter=` (`Condition` instance).
- Switching Emacs/Vi at runtime: toggle `event.app.editing_mode` from a key binding.
- Control-space completion shortcut:

  ```python
  @kb.add("c-space")
  def _(event):
      buff = event.app.current_buffer
      if buff.complete_state:
          buff.complete_next()
      else:
          buff.start_completion(select_first=False)
  ```

## Other prompt options

- **Multiline** — `multiline=True`: Enter inserts a newline; accept with `Meta+Enter` or `Escape`+`Enter`. `prompt_continuation(width, line_number, is_soft_wrap)` callable returns formatted text (or tuples) for continuation lines; its width must not exceed the given width.
- **Default value** — `default="..."` pre-fills the buffer.
- **Mouse support** — `mouse_support=True` enables cursor positioning, scrolling for large multiline input, and clicking in the completion menu.
- **Line wrapping** — on by default (like GNU Readline); `wrap_lines=False` scrolls horizontally instead.
- **Password** — `is_password=True` replaces input with `*` characters.
- **Cursor shapes** — `cursor=` accepts `CursorShape.BLOCK`, `UNDERLINE`, `BEAM`, `BLINKING_BLOCK`, `BLINKING_UNDERLINE`, `BLINKING_BEAM`, or `ModalCursorShapeConfig()` (shape follows editing mode in Vi mode).
- **Frame** — `show_frame=True` draws a frame around the input; color via the `frame.border` style element. Accepts a filter, e.g. `show_frame=~is_done` hides it after accept.

## Asyncio

`prompt()` is blocking and freezes an asyncio application — inside a coroutine use `await session.prompt_async(...)`. Wrap prompts in `patch_stdout()` so other coroutines printing to stdout do not corrupt the prompt rendering.

## Reading raw keys

To read keys one at a time without rendering a prompt, use the input device directly:

```python
import asyncio
from prompt_toolkit.input import create_input
from prompt_toolkit.keys import Keys

async def main() -> None:
    done = asyncio.Event()
    inp = create_input()

    def keys_ready():
        for key_press in inp.read_keys():
            print(key_press)
            if key_press.key == Keys.ControlC:
                done.set()

    with inp.raw_mode():
        with inp.attach(keys_ready):
            await done.wait()

asyncio.run(main())
```

This is cross-platform (works on Windows).
