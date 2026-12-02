# Asyncio, input hooks, unit testing, upgrading

Sources: `docs/pages/advanced_topics/asyncio.rst`, `docs/pages/advanced_topics/input_hooks.rst`, `docs/pages/advanced_topics/unit_testing.rst`, `docs/pages/upgrading/3.0.rst` (prompt_toolkit 3.0.53).

## Contents

- [Native asyncio](#native-asyncio)
- [Running an Application inside asyncio](#running-an-application-inside-asyncio)
- [Input hooks](#input-hooks)
- [Unit testing](#unit-testing)
- [Type checking](#type-checking)
- [Upgrading from 2.x to 3.0](#upgrading-from-2x-to-30)

## Native asyncio

Since 3.0, prompt_toolkit uses asyncio natively instead of its own event loop implementation: all coroutines are asyncio coroutines, all futures are asyncio futures, and asynchronous generators are real async generators. `Application.run()` automatically runs the asyncio event loop.

## Running an Application inside asyncio

If your program already runs on asyncio, call `run_async` on the application:

```python
from prompt_toolkit.application import Application
import asyncio

async def main():
    application = Application(...)
    result = await application.run_async()
    print(result)

asyncio.get_event_loop().run_until_complete(main())
```

For prompts: `await session.prompt_async(...)` (the 2.0 form `prompt(..., async_=True)` no longer exists). Calling the blocking `prompt()` inside a coroutine is not possible — it would try to run the event loop again.

## Input hooks

Input hooks insert an external event loop into the prompt_toolkit loop so the other loop runs while prompt_toolkit (asyncio) is idle — this is how IPython lets a GUI toolkit display windows while waiting at the prompt. The implementation uses `asyncio.SelectorEventLoop`, not `ProactorEventLoop` (on Windows).

```python
from prompt_toolkit.eventloop.inputhook import set_eventloop_with_inputhook

def inputhook(inputhook_context):
    # Run the other loop until inputhook_context.fileno becomes readable
    # or inputhook_context.input_is_ready() returns True.
    # Register the file descriptor in the other loop with a callback that
    # stops it when the FD is ready; no need to actually read from it.
    while True:
        ...

set_eventloop_with_inputhook(inputhook)
# Any asyncio code from here on uses this new loop with the input hook installed.
```

## Unit testing

Two test I/O objects:

- **Input**: `create_pipe_input()` returns a context-managed pipe input (`PosixPipeInput` on POSIX, `Win32PipeInput` on Windows) into which you send input programmatically.
- **Output**: `DummyOutput()` — renders nothing, so tests do not write to `sys.stdout`.

Prefer testing return values and data structures (like buffer contents) over raw stdout bytes, which change with the rendering algorithm.

```python
from prompt_toolkit.shortcuts import PromptSession
from prompt_toolkit.input import create_pipe_input
from prompt_toolkit.output import DummyOutput

def test_prompt_session():
    with create_pipe_input() as inp:
        inp.send_text("hello\n")  # the \n accepts the prompt; without it the app waits forever
        session = PromptSession(input=inp, output=DummyOutput())
        result = session.prompt()
    assert result == "hello"
```

When input/output cannot be passed down the call stack, create an `AppSession` that applies to all applications and `print_formatted_text` calls:

```python
from prompt_toolkit.application import create_app_session
from prompt_toolkit.shortcuts import print_formatted_text
from prompt_toolkit.output import DummyOutput

def test_something():
    with create_app_session(output=DummyOutput()):
        print_formatted_text('Hello world')
```

Pytest fixture pattern (an autouse, function-scoped fixture so a fresh `AppSession` is created per test — required for compatibility with pytest's `capsys`, which replaces `sys.stdout` per test):

```python
import pytest
from prompt_toolkit.application import create_app_session
from prompt_toolkit.input import create_pipe_input
from prompt_toolkit.output import DummyOutput

@pytest.fixture(autouse=True, scope="function")
def mock_input():
    with create_pipe_input() as pipe_input:
        with create_app_session(input=pipe_input, output=DummyOutput()):
            yield pipe_input
```

## Type checking

prompt_toolkit 3.0 is fully type annotated (`py.typed`). A typed prompt_toolkit application can be checked with mypy — complementary to unit tests.

## Upgrading from 2.x to 3.0

Detect the version at runtime:

```python
from prompt_toolkit import __version__ as ptk_version
PTK3 = ptk_version.startswith('3.')
```

- **`get_event_loop` imports** — in 3.0 use `asyncio.get_event_loop`; 2.0's `prompt_toolkit.eventloop.get_event_loop` returned a prompt_toolkit `EventLoop` with a similar API.
- **Event loop API mapping**:
  - 2.0 `loop.run_in_executor(callback)` → 3.0 `loop.run_in_executor(None, callback)`
  - 2.0 `loop.call_from_executor(callback)` → 3.0 `loop.call_soon_threadsafe(callback)`
- **Running on asyncio is the default** — remove the 2.0 `use_asyncio_event_loop()` call.
- **`async_` parameter removed** — `await PromptSession().prompt('Say something: ', async_=True)` (2.0) becomes `await PromptSession().prompt_async('Say something: ')` (3.0).
- **Dialog functions return an `Application`** — call `.run()` or `await ... .run_async()` (the `async_` parameter was removed from dialogs too).

```python
if PTK3:
    result = input_dialog(title='...', text='...').run()
    # or: result = await input_dialog(title='...', text='...').run_async()
else:
    result = input_dialog(title='...', text='...')
```
