# Choice prompts and dialogs

Source: `docs/pages/asking_for_a_choice.rst`, `docs/pages/dialogs.rst` (prompt_toolkit 3.0.53).

## Contents

- [choice()](#choice)
- [Message box](#message-box)
- [Input box](#input-box)
- [Yes/No confirmation](#yesno-confirmation)
- [Button dialog](#button-dialog)
- [Radio list dialog](#radio-list-dialog)
- [Checkbox list dialog](#checkbox-list-dialog)
- [Styling dialogs](#styling-dialogs)
- [Styling reference sheet](#styling-reference-sheet)

## choice()

The `choice` shortcut asks the user to select from a list of options (added in 3.0.52; the underlying `ChoiceInput` widget gained `show_numbers` in 3.0.53).

```python
from prompt_toolkit.shortcuts import choice

result = choice(
    message="Please choose a dish:",
    options=[
        ("pizza", "Pizza with mushrooms"),
        ("salad", "Salad with tomatoes"),
        ("sushi", "Sushi"),
    ],
    default="salad",
)
print(f"You have chosen: {result}")
```

- `message` and the option labels accept any formatted text.
- Styling classes include `input-selection`, `number`, `selected-option` (e.g. `Style.from_dict({"selected-option": "underline"})`).
- `show_frame=True` (or a filter like `~is_done`) draws a frame; `bottom_toolbar` works as in `prompt()`.
- Other parameters: `mouse_support`, `style`, `symbol` (selection marker, default `>`), `enable_suspend`, `enable_interrupt` (default `True`), `interrupt_exception` (default `KeyboardInterrupt`), `key_bindings`.

## Message box

`message_dialog(title=..., text=...)` displays a simple message box. The dialog waits for Enter (or a button press) — there is no built-in "OK" button text in the basic call.

```python
from prompt_toolkit.shortcuts import message_dialog

message_dialog(
    title="Example dialog window",
    text="Do you want to continue?\nPress ENTER to quit.").run()
```

## Input box

`input_dialog(title=..., text=...)` returns the user input as a string. `password=True` turns it into a password box (asterisks).

```python
from prompt_toolkit.shortcuts import input_dialog

text = input_dialog(
    title="Input dialog example",
    text="Please type your name:").run()
```

## Yes/No confirmation

`yes_no_dialog(title=..., text=...)` returns a boolean according to the selection.

```python
from prompt_toolkit.shortcuts import yes_no_dialog

result = yes_no_dialog(
    title="Yes/No dialog example",
    text="Do you want to confirm?").run()
```

## Button dialog

`button_dialog` shows choices as buttons. `buttons` is a list of `(label, return_value)` tuples; the return value comes back from `.run()`.

```python
from prompt_toolkit.shortcuts import button_dialog

result = button_dialog(
    title="Button dialog example",
    text="Do you want to confirm?",
    buttons=[("Yes", True), ("No", False), ("Maybe...", None)],
).run()
```

## Radio list dialog

`radiolist_dialog` shows a single-select radio list. `values` is a list of `(return_value, displayed_label)` tuples — note the value comes first, label second.

```python
from prompt_toolkit.shortcuts import radiolist_dialog

result = radiolist_dialog(
    title="RadioList dialog",
    text="Which breakfast would you like ?",
    values=[
        ("breakfast1", "Eggs and bacon"),
        ("breakfast2", "French breakfast"),
        ("breakfast3", "Equestrian breakfast"),
    ],
).run()
```

## Checkbox list dialog

`checkboxlist_dialog` has the same usage as the radio list dialog but allows multiple selections; `.run()` returns the selected values.

```python
from prompt_toolkit.shortcuts import checkboxlist_dialog

results = checkboxlist_dialog(
    title="CheckboxList dialog",
    text="What would you like in your breakfast ?",
    values=[
        ("eggs", "Eggs"),
        ("bacon", "Bacon"),
        ("croissants", "20 Croissants"),
        ("daily", "The breakfast of the day"),
    ],
).run()
```

## Styling dialogs

- A custom `Style` instance can be passed to all dialogs via `style=` to override the default.
- `title`/`text` accept `HTML` formatted text.
- Since 3.0.53, dialog shortcut return types include `None` when the user cancels — handle that in the caller.

```python
from prompt_toolkit.formatted_text import HTML
from prompt_toolkit.shortcuts import message_dialog
from prompt_toolkit.styles import Style

example_style = Style.from_dict({
    'dialog':             'bg:#88ff88',
    'dialog frame.label': 'bg:#ffffff #000000',
    'dialog.body':        'bg:#000000 #00ff00',
    'dialog shadow':      'bg:#00aa00',
})

message_dialog(
    title=HTML('<style bg="blue" fg="white">Styled</style> '
               '<style fg="ansired">dialog</style> window'),
    text='Do you want to continue?\nPress ENTER to quit.',
    style=example_style).run()
```

## Styling reference sheet

All shortcut dialogs build a full-screen frame from components; every component exposes classnames for styling. All shortcuts use the `Dialog` component.

| Shortcut | Components used |
|---|---|
| `yes_no_dialog` | `Label`, `Button` (x2) |
| `button_dialog` | `Label`, `Button` |
| `input_dialog` | `TextArea`, `Button` (x2) |
| `message_dialog` | `Label`, `Button` |
| `radiolist_dialog` | `Label`, `RadioList`, `Button` (x2) |
| `checkboxlist_dialog` | `Label`, `CheckboxList`, `Button` (x2) |
| `progress_dialog` | `Label`, `TextArea` (locked), `ProgressBar` |

Available classnames per component:

| Component | Classnames |
|---|---|
| `Dialog` | `dialog`, `dialog.body` |
| `TextArea` | `text-area`, `text-area.prompt` |
| `Label` | `label` |
| `Button` | `button`, `button.focused`, `button.arrow`, `button.text` |
| `Frame` | `frame`, `frame.border`, `frame.label` |
| `Shadow` | `shadow` |
| `RadioList` | `radio-list`, `radio`, `radio-checked`, `radio-selected` |
| `CheckboxList` | `checkbox-list`, `checkbox`, `checkbox-checked`, `checkbox-selected` |
| `VerticalLine` | `line`, `vertical-line` |
| `HorizontalLine` | `line`, `horizontal-line` |
| `ProgressBar` | `progress-bar`, `progress-bar.used` |
