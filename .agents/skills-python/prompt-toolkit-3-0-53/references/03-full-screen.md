# Building full screen applications

Source: `docs/pages/full_screen_apps.rst` (prompt_toolkit 3.0.53).

## Contents

- [A simple application](#a-simple-application)
- [I/O objects](#io-objects)
- [The layout](#the-layout)
- [Focusing windows](#focusing-windows)
- [Key bindings](#key-bindings)
- [Modal containers](#modal-containers)
- [More about Window](#more-about-window)
- [Input processors](#input-processors)

## A simple application

Every prompt_toolkit application is an `Application` instance. The simplest full screen example:

```python
from prompt_toolkit import Application

app = Application(full_screen=True)
app.run()
```

Without `full_screen=True` the application does not use the alternate screen buffer and only consumes the space the layout needs.

An application consists of:

- I/O objects — the `Input` (stdin abstraction) and `Output` (stdout abstraction, used by the renderer). Both are optional; the defaults work.
- The layout — the graphical structure (widgets/regions).
- A style — colors and formatting.
- Key bindings — reaction to user actions.

## I/O objects

`Application.run()` starts the event loop (a while-true loop waiting for input and dispatching key presses to handlers). The application quits when `Application.exit()` is called. A third required object is passed implicitly: the event loop (`prompt_toolkit.eventloop`).

## The layout

Layered abstraction, from low level to high level:

1. **Containers and controls** (lowest level) — `Container` objects arrange the layout and can nest recursively: `VSplit` (vertical split), `HSplit` (horizontal split), `FloatContainer`, `ScrollablePane`. `Window` is the special container that holds one `UIControl`. `UIControl` objects generate content: `BufferControl` (editable/scrollable buffer), `FormattedTextControl` (formatted text). Normally you compose existing classes rather than write new ones.
2. **Widgets** — reusable layout components wrapping containers/controls (`TextArea`, `Button`, `Frame`, `VerticalLine`, `Box`, `Shadow`, `Dialog`, `RadioList`, `CheckboxList`, `MenuContainer`, `MenuItem`, toolbars, and more from `prompt_toolkit.widgets`).
3. **Shortcuts** (highest level) — `prompt`, `choice`, dialogs: no layout thinking at all, but only for their specific use cases.

Difference between the two levels: containers use absolute coordinates and paint on a `Screen` instance; user controls create a `UIContent` (lines of content) and are not aware of the screen. `Window` is the adaptor between the two and handles scrolling and line wrapping. `Layout` wraps the whole tree and tracks which window has focus.

Example — buffer on the left, vertical line, static text on the right:

```python
from prompt_toolkit import Application
from prompt_toolkit.buffer import Buffer
from prompt_toolkit.layout.containers import VSplit, Window
from prompt_toolkit.layout.controls import BufferControl, FormattedTextControl
from prompt_toolkit.layout.layout import Layout

buffer1 = Buffer()  # Editable buffer.

root_container = VSplit([
    Window(content=BufferControl(buffer=buffer1)),
    # Fixed-width vertical line; explicit width stops the layout engine from
    # dividing the screen width by three.
    Window(width=1, char='|'),
    Window(content=FormattedTextControl(text='Hello world')),
])

app = Application(layout=Layout(root_container), full_screen=True)
app.run()
```

- Conditional visibility: wrap part of the layout in `ConditionalContainer`.
- Scrollable long forms / nested layouts: `ScrollablePane`.
- Nesting multiple `VSplit`/`HSplit`/`FloatContainer` objects builds complex layouts.

## Focusing windows

`Layout.focus()` accepts a `Window`, a `Buffer`, a `UIControl`, and more — typically called from a key binding:

```python
from prompt_toolkit.application import get_app

w = Window()  # created earlier
get_app().layout.focus(w)
```

## Key bindings

Create a `KeyBindings` object and pass it to `Application(key_bindings=...)`. Two kinds of bindings:

- **Global** — always active (passed to the application).
- **Control-bound** — belong to a `UIControl` (e.g. `BufferControl`/`FormattedTextControl` take a `key_bindings` argument) and are only active when that control is focused.

```python
from prompt_toolkit import Application
from prompt_toolkit.key_binding import KeyBindings

kb = KeyBindings()

@kb.add('c-q')
def exit_(event):
    """Pressing Ctrl-Q exits the UI."""
    event.app.exit()

app = Application(key_bindings=kb, full_screen=True)
app.run()
```

Handler names are arbitrary (`_` is conventional). A handler return value, if any, quits the event loop and is returned from `Application.run()`.

## Modal containers

`VSplit`, `HSplit`, and `FloatContainer` take a `modal` argument. A modal container does not inherit its parent's key bindings when it has the focus — useful when many regions each have their own bindings. Global key bindings are always active regardless.

## More about Window

`Window` is the leaf wrapping a `UIControl` and provides a "view" on it. Options:

- Left/right margins (scroll bars, line numbers)
- `cursorline` / `cursorcolumn` — highlight the cursor's line or column
- Content alignment: left, right, or centered
- Background fill character
- Line wrapping and scrolling of the control's content

## Input processors

A `Processor` post-processes `BufferControl` content line by line (takes a formatted line, returns a formatted line). Built-in processors:

| Processor | Usage |
|---|---|
| `HighlightSearchProcessor` | Highlight current search results |
| `HighlightSelectionProcessor` | Highlight the selection |
| `PasswordProcessor` | Display input as asterisks |
| `BracketsMismatchProcessor` | Highlight open/close bracket mismatches |
| `BeforeInput` / `AfterInput` | Insert text before/after |
| `AppendAutoSuggestion` | Append auto suggestion text |
| `ShowLeadingWhiteSpaceProcessor` | Visualize leading whitespace |
| `ShowTrailingWhiteSpaceProcessor` | Visualize trailing whitespace |
| `TabsProcessor` | Visualize tabs as spaces or symbols |

A `BufferControl` accepts one processor; combine several with `merge_processors`.
