# More about styling

Source: `docs/pages/advanced_topics/styling.rst`, `docs/pages/asking_for_input.rst` (prompt_toolkit 3.0.53).

## Contents

- [Style strings](#style-strings)
- [Class names](#class-names)
- [Dot notation in class names](#dot-notation-in-class-names)
- [Multiple classes in a style sheet](#multiple-classes-in-a-style-sheet)
- [Evaluation order](#evaluation-order)
- [Dictionary style sheets](#dictionary-style-sheets)
- [Loading Pygments styles](#loading-pygments-styles)
- [Merging styles](#merging-styles)
- [Color depths](#color-depths)
- [Style transformations](#style-transformations)

## Style strings

UI controls (e.g. `Window`) take a `style` argument with inline styling:

- Foreground: `fg:ansired` (ANSI palette), `fg:#ffaa33` (hex), `fg:darkred` (named color)
- Background: `bg:ansired`, `bg:#ffaa33`, ...
- Flags: `bold`, `italic`, `underline`, `blink`, `reverse`, `hidden` — and negative forms `nobold`, `noitalic`, `nounderline`, `noblink`, `noreverse`, `nohidden`
- Combinable: `"fg:ansiyellow bg:black bold underline"`

A style string given to a `Container` propagates to all children; children can override parts of it. The notation is compatible with Pygments styles (plus `reverse`/`blink`); `roman`, `sans`, `mono`, `border` are ignored.

ANSI colors (foreground and background):

- Low intensity: `ansiblack`, `ansired`, `ansigreen`, `ansiyellow`, `ansiblue`, `ansimagenta`, `ansicyan`, `ansigray`
- High intensity: `ansibrightblack`, `ansibrightred`, `ansibrightgreen`, `ansibrightyellow`, `ansibrightblue`, `ansibrightmagenta`, `ansibrightcyan`, `ansiwhite`

After the application is done, `Application.get_used_style_strings()` lists the styles actually used.

## Class names

Attach class names to controls and centralize styling in a `Style` instance passed to the `Application` (or `prompt()`):

```python
from prompt_toolkit.layout import VSplit, Window
from prompt_toolkit.styles import Style

layout = VSplit([
    Window(BufferControl(...), style='class:left'),
    HSplit([
        Window(BufferControl(...), style='class:top'),
        Window(BufferControl(...), style='class:bottom'),
    ], style='class:right')
])

style = Style([
    ('left', 'bg:ansired'),
    ('top', 'fg:#00aaaa'),
    ('bottom', 'underline bold'),
])
```

Multiple classes per element: comma list (`class:left,bottom`) or repeated prefix (`class:left class:bottom`). Class names and inline styling can be mixed; order in the string determines priority (`'class:header bg:red'` applies the header class first, then overrides with red background).

## Dot notation in class names

`style="class:a.b.c"` expands to `class:a class:a.b class:a.b.c`. This mirrors Pygments token naming but works generally.

## Multiple classes in a style sheet

Rules can match several class names at once (order does not matter): `('header left', 'underline')` styles anything with both `left` and `header`. For dotted classes, the style sheet must use the full path (`a.b.c`, not `c` or `b.c`). Combinations like `'header body left.text'` work too.

## Evaluation order

1. All style strings from the root control down to the child are concatenated into one big string (rightmost takes precedence).
2. The combined string is scanned left to right starting from the default style; inline styling applies directly. On each class name, all combinations with previously collected class names are generated and matching style-sheet rules are applied (later rules have higher priority). Dotted class names expand to their individual names first.
3. The final style is applied to the element.

## Dictionary style sheets

Rule order is meaningful, so a list of tuples is the canonical form; a dict (or `OrderedDict`) also works as a style sheet. `Style.from_dict({...})` is the common helper.

## Loading Pygments styles

```python
from prompt_toolkit.styles.pygments import style_from_pygments_cls
from pygments.styles import get_style_by_name

style = style_from_pygments_cls(get_style_by_name('monokai'))
```

Pygments token styles are reachable as classnames (`pygments.keyword`, `pygments.literal.string.double`, ...) — see the formatted-text reference for the token→classname mapping.

## Merging styles

`merge_styles([style1, style2, style3])` combines multiple `Style` objects (later ones override earlier ones).

## Color depths

| Level | Meaning | Constant (aliases) |
|---|---|---|
| 1 bit | Black and white | `ColorDepth.DEPTH_1_BIT` (`MONOCHROME`) |
| 4 bit | ANSI colors | `ColorDepth.DEPTH_4_BIT` (`ANSI_COLORS_ONLY`) |
| 8 bit | 256 colors | `ColorDepth.DEPTH_8_BIT` (`DEFAULT`) |
| 24 bit | True colors | `ColorDepth.DEPTH_24_BIT` (`TRUE_COLOR`) |

- Default is 256 colors; if `TERM` is `linux` or `eterm-color`, only ANSI colors are used.
- 24-bit true color must be enabled explicitly (`color_depth=ColorDepth.TRUE_COLOR` on `prompt()` or `Application`).
- With 4-bit output, all colors map to the closest ANSI color.
- The `PROMPT_TOOLKIT_COLOR_DEPTH` environment variable sets the default depth for any application (`DEPTH_1_BIT`, `DEPTH_4_BIT`, `DEPTH_8_BIT`, `DEPTH_24_BIT`).

## Style transformations

Styles can be transformed near the end of the rendering pipeline. `AdjustBrightnessStyleTransformation(min_brightness=0.5, max_brightness=1.0)` raised via `Application(style_transformation=...)` improves rendering on terminals with dark backgrounds by lifting the minimum brightness.
