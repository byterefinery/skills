# Progress bars

Source: `docs/pages/progress_bars.rst` (prompt_toolkit 3.0.53). The `ProgressBar` API is documented as still new — it is usable and tested, but may change across versions. The repository `examples/progress-bar/` directory ships many examples.

## Contents

- [Simple progress bar](#simple-progress-bar)
- [Multiple parallel tasks](#multiple-parallel-tasks)
- [Title and labels](#title-and-labels)
- [Custom formatting](#custom-formatting)
- [Key bindings and toolbar](#key-bindings-and-toolbar)

## Simple progress bar

Wrap an iterable with the `ProgressBar` context manager; iterating `pb(iterable)` reports progress to the bar.

```python
from prompt_toolkit.shortcuts import ProgressBar
import time

with ProgressBar() as pb:
    for i in pb(range(800)):
        time.sleep(.01)
```

Iterables without a known length (typical generators) still work — pass `total=` explicitly:

```python
with ProgressBar() as pb:
    for i in pb(some_iterable(), total=1000):
        time.sleep(.01)
```

## Multiple parallel tasks

One `ProgressBar` can display several parallel tasks; each task runs in its own thread while the progress bar UI runs in its own thread.

```python
from prompt_toolkit.shortcuts import ProgressBar
import threading, time

with ProgressBar() as pb:
    def task_1():
        for i in pb(range(100)):
            time.sleep(.05)

    def task_2():
        for i in pb(range(150)):
            time.sleep(.08)

    t1 = threading.Thread(target=task_1)
    t2 = threading.Thread(target=task_2)
    t1.daemon = True   # Ctrl-C must not wait for background threads
    t2.daemon = True
    t1.start(); t2.start()

    for t in [t1, t2]:
        while t.is_alive():
            t.join(timeout=.5)  # timeout because on Windows join() cannot be interrupted by Ctrl-C
```

## Title and labels

The bar can have one title; each task gets an individual label. Both accept formatted text.

```python
from prompt_toolkit.shortcuts import ProgressBar
from prompt_toolkit.formatted_text import HTML
import time

title = HTML('Downloading <style bg="yellow" fg="black">4 files...</style>')
label = HTML('<ansired>some file</ansired>: ')

with ProgressBar(title=title) as pb:
    for i in pb(range(800), label=label):
        time.sleep(.01)
```

## Custom formatting

The default formatting is a sequence of formatters:

```python
from prompt_toolkit.shortcuts.progress_bar.formatters import *

default_formatting = [
    Label(), Text(' '), Percentage(), Text(' '), Bar(), Text(' '),
    Progress(), Text(' '),
    Text('eta [', style='class:time-left'), TimeLeft(),
    Text(']', style='class:time-left'), Text(' '),
]
```

Pass a different list to the `formatters` argument (and style the bar with `style=`). Example — apt-get style:

```python
from prompt_toolkit.shortcuts import ProgressBar
from prompt_toolkit.shortcuts.progress_bar import formatters
from prompt_toolkit.styles import Style
import time

style = Style.from_dict({
    'label': 'bg:#ffff00 #000000',
    'percentage': 'bg:#ffff00 #000000',
    'current': '#448844',
    'bar': '',
})

custom_formatters = [
    formatters.Label(),
    formatters.Text(': [', style='class:percentage'),
    formatters.Percentage(),
    formatters.Text(']', style='class:percentage'),
    formatters.Text(' '),
    formatters.Bar(sym_a='#', sym_b='#', sym_c='.'),
    formatters.Text('  '),
]

with ProgressBar(style=style, formatters=custom_formatters) as pb:
    for i in pb(range(1600), label='Installing'):
        time.sleep(.01)
```

## Key bindings and toolbar

Like other applications, pass `key_bindings=` and `bottom_toolbar=`. Use `patch_stdout` so prints appear above the bar, and prefer a cancel flag over sending `SIGINT` to the main thread:

```python
from prompt_toolkit import HTML
from prompt_toolkit.key_binding import KeyBindings
from prompt_toolkit.patch_stdout import patch_stdout
from prompt_toolkit.shortcuts import ProgressBar
import os, signal, time

bottom_toolbar = HTML(' <b>[f]</b> Print "f" <b>[x]</b> Abort.')

kb = KeyBindings()
cancel = [False]

@kb.add('f')
def _(event):
    print('You pressed `f`.')

@kb.add('x')
def _(event):
    cancel[0] = True
    os.kill(os.getpid(), signal.SIGINT)

with patch_stdout():
    with ProgressBar(key_bindings=kb, bottom_toolbar=bottom_toolbar) as pb:
        for i in pb(range(800)):
            time.sleep(.01)
            if cancel[0]:
                break
```
