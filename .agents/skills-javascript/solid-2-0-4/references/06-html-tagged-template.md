# The html tagged template literal (@solidjs/html)

Source: `packages/html/README.md` in the solid repo at tag `solid-js@2.0.4`. Use `@solidjs/html` when there is no build step — it is the JSX alternative for non-compiled environments.

## Contents

- Syntax
- Component registry
- Return shape
- Differences from JSX (and from the README's own caveats)

## What it is

`html` is an AST-based tagged-template runtime: templates are parsed at runtime (no `new Function` / `eval`, so it is CSP-safe) and reactive bindings are installed against the resulting DOM. `html` uses `${}` to escape into JavaScript expressions; components are closed with `<//>`.

```js
import { render } from "@solidjs/web";
import html from "@solidjs/html";
import { createSignal } from "solid-js";

// create an element with a title attribute
html`<button title="My button">Click Me</button>`;

// create a component with a prop (inline expression hole)
html`<${Button} title="My button">Click me<//>`;

// dynamic attribute and spread
html`<div title=${() => selectedClass()} ...${props} />`;
```

```js
function Button(props) {
  return html`<button class="btn-primary" ...${props} />`;
}

function Counter() {
  const [count, setCount] = createSignal(0);
  const increment = (e) => setCount((c) => c + 1);
  return html`<${Button} type="button" onClick=${increment}>${count}<//>`;
}

render(Counter, document.getElementById("app"));
```

Notes:

- `render(h(App), el)`-style: `render(Counter, el)` where `Counter` is a zero-arg function works; with `h` (see 08) the pattern is `render(h(App), el)` because `h(App)` is already a thunk.
- For editor support, the "Tagged JSX Tools" VS Code extension provides syntax highlighting, formatting, conversion commands, and TypeScript diagnostics for JSX inside tagged templates.

## Component registry

Inline expression holes (`<${Component} />`) work without setup. The runtime also supports a **named component registry**: `html.define({ ... })` returns a new tag with the supplied components merged into the registry; capitalized tag names in the template are then looked up by name. The original `html` tag is unchanged.

```js
import html from "@solidjs/html";
import { For, Show } from "solid-js";

const tpl = html.define({ For, Show });

function List(props) {
  return tpl`
    <Show when=${() => props.items.length > 0} fallback=${tpl`<p>No items</p>`}>
      <ul>
        <For each=${() => props.items}>
          ${item => tpl`<li>${item.name}</li>`}
        </For>
      </ul>
    </Show>
  `;
}
```

An **unregistered capitalized tag name throws at template-construction time** — something concrete for tooling (codemods, highlighters) to key off.

## Return shape

A `html`...`` expression returns a **single node** when the template resolves to one root, and an **array of nodes** when it resolves to many. Normalize before spreading or appending:

```js
const result = html`<span/><span/>`;
const nodes = Array.isArray(result) ? result : [result];
```

Multiple top-level elements need no fragment — just write them.

## Differences from JSX

1. **Reactivity is manual where a value is passed.** A raw value in `${}` is static; to bind a reactive value, pass a zero-arg function (getter). Passing an accessor itself (e.g. `${count}`) works because zero-arg functions are auto-wrapped as getters.

```js
// JSX
<div id={props.id}>{firstName() + lastName()}</div>

// html — wrap in functions to be reactive
html`<div id=${() => props.id}>${() => firstName() + lastName()}</div>`;
```

2. **Functions passed to component props are auto-wrapped as getters** — so a zero-arg event handler would be called as a getter, not invoked with the event. Give component event handlers (and any prop that should receive a function, including `ref`) an argument:

```js
// good: passed as a function
html`<${Button} onClick=${e => console.log("Hi")} />`;
// bad: treated as a getter — props.onClick runs the arrow and reads its result
html`<${Button} onClick=${() => console.log("Hi")} />`;
// getter: props.on reads key()
html`<${Loading} on=${() => key()}>...<//>`;
```

This covers every prop, `onXxx` handlers, and `ref`, and the same applies to render props like `<For>`'s.

3. **Refs are callback form only** — the compiled assignment trick does not exist:

```js
let myEl;
html`<div ref=${(el) => (myEl = el)} />`;
```

4. **Only `onXxx` names are event handlers** — on elements, camelCase `onXxx` (an `on` followed by an uppercase letter) are event handlers passed through as functions, as is `ref`. A lowercase `onclick` is a plain attribute, and a zero-arg function passed to it becomes a getter like any other attribute:

```js
html`<button onClick=${() => save()} />`;   // event handler
html`<button onclick=${() => code()} />`;   // reactive onclick attribute
```

5. **Spread** is `...${props}`; force property vs. attribute with `prop:name=${v}` / `attr:name=${v}`.

## Cost

`html` is slightly less efficient than compiled JSX: a larger runtime that isn't tree-shakeable, no expression analysis, and manual wrapping of expressions. Prefer JSX in build-step projects; use `html` for no-build, script, or server-adjacent contexts.
