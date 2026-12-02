# Filters

Source: `docs/pages/advanced_topics/filters.rst` (prompt_toolkit 3.0.53).

Filters are dynamic booleans used throughout prompt_toolkit — layout visibility, key binding activation, the `wrap_lines` option of `BufferControl`, and so on. They implement a simple reactive programming model: a `Filter` wraps an expression with no input that evaluates to a boolean; call it like a function to get the current state.

## Creating a condition

The common way is a `Condition` built from a function:

```python
from prompt_toolkit.application.current import get_app
from prompt_toolkit.filters import Condition

is_searching = Condition(lambda: get_app().is_searching)
```

Decorator syntax is equivalent:

```python
@Condition
def is_searching():
    return get_app().is_searching
```

Use a filter in a key binding:

```python
kb = KeyBindings()

@kb.add('c-t', filter=is_searching)
def _(event):
    # Only runs while searching.
    pass
```

Reading the value: `print(is_searching())`.

## Built-in filters

All built-in filters have lowercase names and are callable functions. From `prompt_toolkit.filters.app`:

- Application state: `has_arg`, `has_completions`, `has_focus`, `buffer_has_focus`, `has_selection`, `has_validation_error`, `is_aborting`, `is_done`, `is_read_only`, `is_multiline`, `renderer_height_is_known`, `in_editing_mode`, `in_paste_mode`
- Vi modes: `vi_mode`, `vi_navigation_mode`, `vi_insert_mode`, `vi_insert_multiple_mode`, `vi_replace_mode`, `vi_selection_mode`, `vi_waiting_for_text_object_mode`, `vi_digraph_mode`
- Emacs modes: `emacs_mode`, `emacs_insert_mode`, `emacs_selection_mode`
- Search: `is_searching`, `control_is_searchable`, `vi_search_direction_reversed`

Typical use: `show_frame=~is_done` (frame only while waiting for input), `filter=has_selection` on a binding.

## Combining filters

Chain with `&` (AND), `|` (OR), negate with `~`:

```python
from prompt_toolkit.filters import is_searching, has_selection

@kb.add('c-t', filter=~is_searching)
def _(event): ...

@kb.add('c-t', filter=is_searching | has_selection)
def _(event): ...
```

## to_filter

`to_filter` (from `prompt_toolkit.filters.utils`) normalizes both plain booleans and `Filter` instances into a `Filter` — useful when writing APIs that accept either:

```python
from prompt_toolkit.filters.utils import to_filter

f = to_filter(True)
f = to_filter(False)
f = to_filter(Condition(lambda: True))
f = to_filter(is_searching | has_selection)
```
