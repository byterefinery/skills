# More about key bindings

Source: `docs/pages/advanced_topics/key_bindings.rst` (prompt_toolkit 3.0.53).

## Contents

- [Registering bindings](#registering-bindings)
- [Special keys and aliases](#special-keys-and-aliases)
- [Alt / Option / Meta](#alt--option--meta)
- [Wildcards](#wildcards)
- [Filters on bindings](#filters-on-bindings)
- [ConditionalKeyBindings](#conditionalkeybindings)
- [Merging](#merging)
- [Eager bindings](#eager-bindings)
- [Asyncio coroutine handlers](#asyncio-coroutine-handlers)
- [Timeouts](#timeouts)
- [Macros](#macros)
- [Vi text objects and operators](#vi-text-objects-and-operators)
- [Handling SIGINT](#handling-sigint)
- [`.inputrc`](#inputrc)

## Registering bindings

```python
from prompt_toolkit.key_binding import KeyBindings

bindings = KeyBindings()

@bindings.add('a')
def _(event):
    " Do something if 'a' has been pressed. "

@bindings.add('c-t')
def _(event):
    " Do something if Control-T has been pressed. "
```

Bindings can be a sequence of keys — triggered only when the whole sequence is pressed in order (`@bindings.add('a', 'b')` fires for `a` then `b`; a lone `a` does nothing until `b` follows or the timeout expires).

Note: `c-q` and `c-s` are often captured by the terminal for software flow control — the application freezes on `c-s` until `c-q`. They cannot be bound while that is enabled; disable with `stty -ixon` (e.g. in `.bashrc`).

## Special keys and aliases

Besides literal characters, any of these can be used in a binding:

- Escape: `escape`, `s-escape`
- Arrows: `left`, `right`, `up`, `down`
- Navigation: `home`, `end`, `delete`, `pageup`, `pagedown`, `insert`
- Control+letter: `c-a` ... `c-z`
- Control+number: `c-1` ... `c-0`
- Control+arrow: `c-left`, `c-right`, `c-up`, `c-down`
- Other control: `c-@`, `c-\`, `c-]`, `c-^`, `c-_`, `c-delete`
- Shift+arrow: `s-left`, `s-right`, `s-up`, `s-down`
- Control+Shift+arrow: `c-s-left`, `c-s-right`, `c-s-up`, `c-s-down`
- Other shift: `s-delete`, `s-tab`
- F-keys: `f1` ... `f24`

Aliases: `c-h` = `backspace`, `c-@` = `c-space`, `c-m` = `enter`, `c-i` = `tab`.

Supported keys are limited to what typical VT100 terminals offer — for instance `c-7` (control + 7) is not supported.

## Alt / Option / Meta

VT100 terminals translate the alt key into a leading `escape` key, delivered as two individual key presses. Handling `alt-f` means binding the sequence:

```python
@bindings.add('escape', 'f')
def _(event):
    " alt-f / meta-f / option-f pressed. "
```

This is indistinguishable from typing `escape` then `f`.

## Wildcards

`<any>` catches any key following a given prefix. `@bindings.add('a', '<any>')` handles `aa`, `ab`, `ac`, ...; inspect the `event` object for the exact keys pressed.

## Filters on bindings

Pass `filter=` (a `Filter`, usually a `Condition`) to enable a binding conditionally — the binding is ignored when the condition is false:

```python
from prompt_toolkit.filters import Condition

@Condition
def is_active():
    return datetime.datetime.now().second > 30

@bindings.add('c-t', filter=is_active)
def _(event):
    pass
```

## ConditionalKeyBindings

To enable/disable a whole set at once, wrap it in `ConditionalKeyBindings(key_bindings=my_bindings, filter=is_active)` — all bindings in the set are ignored when the condition is false.

## Merging

Prefer merging independent collections over passing one `KeyBindings` around:

```python
from prompt_toolkit.key_binding import merge_key_bindings

bindings = merge_key_bindings([bindings1, bindings2])
```

## Eager bindings

Normally, when a binding's keys are a prefix of a longer active binding, prompt_toolkit waits for the next key press (or timeout). The `eager=True` flag says "call this handler as soon as its own keys match, even if a longer match exists" — mainly useful to conditionally override another binding:

```python
@bindings.add('a', 'b')
def binding_1(event): ...

@bindings.add('a', eager=True)
def binding_2(event): ...
```

## Asyncio coroutine handlers

Key binding handlers can be asyncio coroutines. Use `in_terminal()` (from `prompt_toolkit.application`) to print above the prompt:

```python
@bindings.add('x')
async def print_hello(event):
    for i in range(5):
        async with in_terminal():
            print('hello')
        await asyncio.sleep(1)  # allows further input editing meanwhile
```

If the user accepts input before the coroutine finishes, it receives an `asyncio.CancelledError`.

## Timeouts

Two settings affect key handling:

- `Application.ttimeoutlen` — like Vim's `ttimeoutlen`. Decides when a lone `\x1b` counts as "escape" (VT100 input cannot distinguish escape from arrow-key prefixes without a timer).
- `KeyProcessor.timeoutlen` — like Vim's `timeoutlen`. Max time to wait for a longer match before calling the shorter handler anyway (e.g. with bindings `AB` and `A`, pressing `A` alone waits up to this timeout unless the `A` binding is `eager`). `None` disables the timeout.

## Macros

Both Emacs and Vi modes support macro recording. By default all key presses are recorded; set `record_in_macro=False` on a binding to exclude it:

```python
@bindings.add('c-t', record_in_macro=False)
def _(event): ...
```

## Vi text objects and operators

prompt_toolkit ships a large set of Vi text objects and operators; new ones can be created — see the `custom-vi-operator-and-text-object.py` example in the repository.

## Handling SIGINT

Bind `<sigint>` to handle a SIGINT sent from an external application into the process. User-initiated Control-C must be bound as `c-c` (raw mode means `c-c` is not translated into SIGINT). For `PromptSession`, a default `<sigint>` binding maps to `c-c`: it exits the prompt and raises `KeyboardInterrupt`.

## `.inputrc`

GNU readline's `.inputrc` is not supported by prompt_toolkit (no key bindings or settings are read from it).
