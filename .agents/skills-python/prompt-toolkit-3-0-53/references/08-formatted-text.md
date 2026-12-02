# Formatted text and printing

Source: `docs/pages/printing_text.rst` (prompt_toolkit 3.0.53).

Prompt_toolkit ships `print_formatted_text` — compatible with the built-in `print`, but supporting colors and formatting. On Linux it emits VT100 escape sequences; on Windows it uses the Win32 API or VT100 sequences depending on availability. The same "formatted text" input is accepted by prompts, toolbars, and many other places.

## Contents

- [Printing plain text](#printing-plain-text)
- [The four formatted text kinds](#the-four-formatted-text-kinds)
- [HTML](#html)
- [ANSI](#ansi)
- [(style, text) tuples](#style-text-tuples)
- [Pygments tokens](#pygments-tokens)
- [to_formatted_text](#to_formatted_text)

## Printing plain text

```python
from prompt_toolkit import print_formatted_text

print_formatted_text('Hello world')
```

You can alias it as `print` if you like: `from prompt_toolkit import print_formatted_text as print`.

## The four formatted text kinds

Any instance of these is accepted wherever "formatted text" is expected:

1. `HTML` — string with HTML-like tags
2. `ANSI` — string containing VT100 ANSI escape sequences
3. A list of `(style, text)` tuples (also constructible as `FormattedText`)
4. `PygmentsTokens` — list of `(pygments.Token, text)` tuples

## HTML

`HTML` recognizes the basic tags `<b>`, `<i>`, `<u>`:

```python
from prompt_toolkit import print_formatted_text, HTML

print_formatted_text(HTML('<b>This is bold</b>'))
print_formatted_text(HTML('<i>This is italic</i>'))
print_formatted_text(HTML('<u>This is underlined</u>'))
```

Foreground colors: ANSI palette tags (`<ansired>`, `<ansigreen>`, ...) and named colors from the 256-color/true-color palette (`<skyblue>`, `<seagreen>`, `<violet>`). `fg`/`bg` attributes work on any tag:

```python
print_formatted_text(HTML('<aaa fg="ansiwhite" bg="ansigreen">White on green</aaa>'))
```

Under the hood, all HTML tags map to stylesheet class names, so custom tags can be styled:

```python
from prompt_toolkit.styles import Style

style = Style.from_dict({'aaa': '#ff0066', 'bbb': '#44ff00 italic'})
print_formatted_text(HTML('<aaa>Hello</aaa> <bbb>world</bbb>!'), style=style)
```

## ANSI

`ANSI` parses VT100 escape sequences into formatted text, so ANSI-colored output works on Windows as well. Note that even on a Linux VT100 terminal the final output is not necessarily byte-identical: depending on color depth, colors may be remapped and unknown tags removed.

```python
from prompt_toolkit import print_formatted_text, ANSI

print_formatted_text(ANSI('\x1b[31mhello \x1b[32mworld'))
```

## (style, text) tuples

`HTML` and `ANSI` both compile to lists of `(style, text)` tuples internally; you can build such a list directly with `FormattedText`. The most verbose but most powerful form:

```python
from prompt_toolkit import print_formatted_text
from prompt_toolkit.formatted_text import FormattedText

text = FormattedText([
    ('#ff0066', 'Hello'),
    ('', ' '),
    ('#44ff00 italic', 'World'),
])
print_formatted_text(text)
```

Class names separate text from styling: use `'class:aaa'` in the tuples and define the classes in a `Style`.

## Pygments tokens

Wrap a list of `(Token, text)` tuples in `PygmentsTokens` to print them — including the direct output of a Pygments lexer:

```python
import pygments
from pygments.lexers.python import PythonLexer
from prompt_toolkit import print_formatted_text
from prompt_toolkit.formatted_text import PygmentsTokens

tokens = list(pygments.lex('print("Hello")', lexer=PythonLexer()))
print_formatted_text(PygmentsTokens(tokens))
```

prompt_toolkit ships a default colorscheme for Pygments tokens. Tokens map to classnames:

| pygments.Token | prompt_toolkit classname |
|---|---|
| `Token.Keyword` | `class:pygments.keyword` |
| `Token.Punctuation` | `class:pygments.punctuation` |
| `Token.Literal.String.Double` | `class:pygments.literal.string.double` |
| `Token.Text` | `class:pygments.text` |
| `Token` (base) | `class:pygments` |

A dotted classname decomposes into all its prefixes (`pygments`, `pygments.literal`, `pygments.literal.string`, `pygments.literal.string.double`); the final style combines all matching rules. So token colors can be overridden with:

```python
from prompt_toolkit.styles import Style

style = Style.from_dict({
    'pygments.keyword': 'underline',
    'pygments.literal.string': 'bg:#00ff00 #ffffff',
})
print_formatted_text(PygmentsTokens(tokens), style=style)
```

## to_formatted_text

`to_formatted_text` normalizes any input into valid formatted text, optionally applying an extra style:

```python
from prompt_toolkit import print_formatted_text
from prompt_toolkit.formatted_text import HTML, to_formatted_text

html = HTML('<aaa>Hello</aaa> <bbb>world</bbb>!')
text = to_formatted_text(html, style='class:my_html bg:#00ff00 italic')
print_formatted_text(text)
```
