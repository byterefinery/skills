# TypeScript, JSX ownership, and the compilers

Source: `documentation/solid-2.0/09-typescript-jsx.md`, `packages/babel-plugin/README.md`, `packages/h/README.md`, `packages/universal/README.md` in the solid repo at tag `solid-js@2.0.4`.

## Contents

- Renderer-owned JSX namespaces
- `solid-js` renderable types
- Compilers: @solidjs/compiler and @solidjs/babel-plugin
- Hyperscript: @solidjs/h
- Custom renderers: @solidjs/universal

## Renderer-owned JSX namespaces

2.0 moves JSX type ownership out of `solid-js` into renderer packages. The core owns renderer-neutral component and child types; `@solidjs/web`, `@solidjs/h`, and custom renderers own their JSX namespaces and `jsx-runtime` / `jsx-dev-runtime` type entries (`solid-js/jsx-runtime` is removed).

For web apps:

```json
{
  "compilerOptions": {
    "jsx": "preserve",
    "jsxImportSource": "@solidjs/web"
  }
}
```

Hyperscript JSX:

```json
{
  "compilerOptions": {
    "jsx": "react-jsx",
    "jsxImportSource": "@solidjs/h"
  }
}
```

| 1.x / earlier 2.0 betas | Replacement |
|---|---|
| `"jsxImportSource": "solid-js"` | `"@solidjs/web"` for web JSX |
| `solid-js/jsx-runtime` | `@solidjs/web/jsx-runtime` |
| `import type { JSX } from "solid-js"` | `import type { JSX } from "@solidjs/web"` |
| `ComponentProps<"button">` from `solid-js` | from `@solidjs/web` |
| `JSXElement` annotations | `Element` from `solid-js` |

## `solid-js` renderable types

Core APIs use `Element` from `solid-js` — values Solid can carry through component trees without naming DOM node types. Don't import `JSX` from `solid-js`; it is no longer exported.

```ts
import type { Element, Component, ParentComponent } from "solid-js";
import type { ComponentProps, JSX } from "@solidjs/web";

type ButtonProps = ComponentProps<"button">;
type ClickHandler = JSX.EventHandler<HTMLButtonElement, MouseEvent>;
```

## Compilers

Two compilers lower JSX to fine-grained DOM operations against `@solidjs/web` (or a custom renderer). Pin exact versions.

- **`@solidjs/compiler`** — the native (Oxc) compiler; the default in the Vite plugin (`@solidjs/vite-plugin`). Its standalone `transformSourceNames` pass names reactive primitives (`createSignal(0, { name: "count" })`) in dev/observe builds.
- **`@solidjs/babel-plugin`** — the Babel integration (the 2.0 replacement for `babel-preset-solid`), running on `@babel/core` 7 (7.20.12+) and 8. Use it when you need a Babel pipeline.

Omitted `@solidjs/babel-plugin` options are the 2.0 defaults: `moduleName: "@solidjs/web"`, `generate: "dom"`, `wrapConditionals`, `contextToCustomElements`, and auto-import of `For` / `Show` / `Switch` / `Match` / `Loading` / `Reveal` / `Portal` / `Repeat` / `Dynamic` / `Errored`.

```json
{
  "plugins": [["@solidjs/babel-plugin", { "moduleName": "@solidjs/web" }]]
}
```

Vite (custom renderer shape):

```js
import solidPlugin from "@solidjs/vite-plugin";

export default defineConfig({
  plugins: [solidPlugin({ solid: { moduleName: "solid-custom-dom", generate: "universal" } })]
});
```

Compiler behaviors that matter in source:

- Lowercase tags are HTML elements; mixed-case tags are components. Custom elements are supported; `ref` and object `style` / `class` parsing work; camelCase event handlers are delegated events.
- On native elements, `on:` / `oncapture:` / `attr:` / `bool:` / `use:` and `classList` are **compile errors** naming the replacement (see 05-dom).
- `sourceNames` (compiler option) carries tag names as written into dev/observe output so diagnostic `ownerPath`s label components even after minification.

## Hyperscript: @solidjs/h

For non-compiled environments or when you can only use a standard JSX transform. The least efficient way to use Solid (larger non-treeshakeable runtime, no expression analysis, manual wrapping of expressions).

```js
import { render } from "@solidjs/web";
import h from "@solidjs/h";

function Counter() {
  const [count, setCount] = createSignal(0);
  return h(Button, { type: "button", onClick: e => setCount(c => c + 1) }, count);
}

render(h(Counter), document.getElementById("app"));
```

`h(...)` already returns a thunk — `h(App)` is the equivalent of JSX's `() => <App />`, so pass it straight to `render`. Wrapping it again (`render(() => h(App), el)`) adds a function too many: the renderer treats the inner thunk as a reactive expression and re-creates the component whenever its output changes (a root `<Show>` rebuilt on every toggle; a root `<Loading>` that never settles). Nested `h(...)` thunks (including from accessors) are created once where consumed — no extra wrapping for `<For>`/`<Show>` composition.

## Custom renderers: @solidjs/universal

`createRenderer` for non-DOM platforms (native, canvas/WebGL, terminal). It relies on custom compilation from `@solidjs/babel-plugin` or `@solidjs/compiler` (`generate: "universal"` with your renderer module) and on the renderer exporting the results of `createRenderer` (plus forwarding `solid-js` control flow if you want it auto-imported). The renderer supplies its own JSX types (`./jsx-runtime` and `./jsx-dev-runtime` entries with its own `JSX` namespace).
