# DOM — rendering, refs, attributes, form inputs, Portal

Source: `documentation/solid-2.0/07-dom.md`, `packages/web/README.md`, and `CHEATSHEET.md` in the solid repo at tag `solid-js@2.0.4`.

## Contents

- render / hydrate
- Refs and directive factories
- Attributes, class, booleans
- Events
- Form inputs
- Portal

## render / hydrate

```ts
import { render, hydrate, Portal } from "@solidjs/web";

const dispose = render(() => <App />, document.getElementById("root")!);
hydrate(() => <App />, document.getElementById("root")!);
```

- `render(code, element)` mounts fresh and returns a dispose function; `hydrate(code, element)` claims server-rendered DOM (the document must have been rendered with the hydration script in place — see 07-ssr-and-server-functions).
- Delegated event listeners are installed on the render root's container (not the document) and disposed with the root; rendering into a `ShadowRoot` scopes them to that shadow root. `Portal` mounts register outside-root mount points as additional listener containers.
- A root `render(code, element, owner?, options?)` accepts `{ onError }` — the per-root client error hook (see 03-control-flow).

## Refs and directive factories

`use:` directives are gone. **`ref` is the single composition point** for element access, directive factories, and multiple refs (arrays compose; arrays may be nested).

```jsx
// Element access — callback form only, no ref objects
<button ref={el => (myButton = el)} />

// Directive factory (replaces use:tooltip)
<button ref={tooltip({ content: "Save" })} />
<input ref={autofocus} />

// Compose multiple
<button ref={[autofocus, tooltip({ content: "Save" })]} />
```

- A ref runs **before the element is inserted**: `el.isConnected` is `false`, and (unless the template contains a custom element) `el.ownerDocument.defaultView` is `null`. Use the global `window`/`document`, or do attached-element work (measuring, computed styles) in `onSettled`.
- The bare-variable form (`let el; <div ref={el} />`) is a compile-time rewrite of the single `ref` value only — it does not reach inside arrays. A variable placed in an array is never assigned; use a callback instead.
- **Two-phase directive factories** (recommended): setup phase (owned) creates reactive primitives/subscriptions but performs no imperative DOM mutation; apply phase (unowned) receives the element and performs DOM writes only.

```ts
function titleDirective(source) {
  let el;
  createEffect(source, (value) => {
    if (el) el.title = value; // effect can run before the element exists
  });
  return (nextEl) => {
    el = nextEl;
    el.title = source();
  };
}

// <button ref={titleDirective(() => props.title)} />
```

- Native event listener options (`capture`, `once`, `passive`) move to ref callbacks: `const on = (type, handler, options) => el => el.addEventListener(type, handler, options);` then `ref={on("click", handler, { capture: true })}`.

## Attributes, class, booleans

- **HTML standards by default** — attributes over properties; **lowercase** built-in attribute names (`tabindex` not `tabIndex`). The `attr:`, `bool:`, `on:`, `oncapture:` namespaces and `classList` are removed; on native elements the compiler **errors** on `on:`, `oncapture:`, `attr:`, `bool:`, `use:` and `classList`, naming the replacement. (`prop:` and the XML namespaces are unaffected.)
- Form-field stateful properties are the exception and stay properties: `input.value`, `input.defaultValue`, `input.checked`, `input.defaultChecked`, `select.value`, `option.value`, `option.selected`, `textarea.value`, `video.muted`, `audio.muted`, and their `default*` siblings.
- **`class` is the only class prop** — string, object (key = class name, truthy = applied), or array of strings/objects (clsx-style). No string concatenation, no `classList`.

```jsx
<div class="card" />
<div class={{ active: isActive(), disabled: isDisabled() }} />
<div class={["card", props.class, { active: isActive() }]} />
```

- **Consistent booleans** — boolean literals add/remove the attribute (no `="true"` string); when the platform requires the string, pass a string: `<some-element enabled="true" />`.
- `style` accepts object values for style properties.
- **Event handlers stay camelCase** (`onClick`) — only `on` followed by an uppercase letter is an event handler. Lowercase `on*` (`onclick`, `onmouseover`) are plain attributes (the HTML inline-handler style); passing a function to one warns in dev (`LOWERCASE_EVENT_ATTRIBUTE`).
- **Event handlers bind once** — `onClick={cond() ? a : b}` picks a handler at mount and never re-evaluates (spread is the one exception; it re-applies changed props). Put the decision inside a stable handler: `onClick={e => (cond() ? a : b)(e)}`.

## Form inputs

`value={x()}` / `checked={x()}` write the DOM **property** each time the binding re-runs, without comparing against the DOM. Two consequences:

- **Solid inputs are not strictly controlled.** Typing changes the DOM directly; the binding puts its value back only when the signal it reads changes (setting a signal to the value it already has notifies nothing).
- **Any re-run of the binding overwrites uncommitted text.** Stateful properties share the template's grouped effect, so a change to *any other* dynamic attribute in the same template re-runs it (and so does a spread re-evaluating any prop). Dev warns `UNCOMMITTED_INPUT_OVERWRITTEN` when a write puts an unchanged value back over typed-but-uncommitted text.

Patterns that hold regardless of compiler grouping:

```jsx
// 1. Draft signal for editable fields — the binding always reflects the box
function NameField(props) {
  const [draft, setDraft] = createSignal(props.name);
  return (
    <input
      value={draft()}
      onInput={e => setDraft(e.currentTarget.value)}
      onChange={() => props.onCommit(draft())}
    />
  );
}

// 2. Rejecting/transforming input — write the rejected result back to the element
<input
  inputmode="numeric"
  value={digits()}
  onInput={e => {
    const next = e.currentTarget.value.replace(/\D/g, "");
    e.currentTarget.value = next; // setDigits(next) alone won't revert an equal value
    setDigits(next);
  }}
/>;

// 3. Uncontrolled — no reactive value; initial state + read on submit
<form onSubmit={e => {
  e.preventDefault();
  save(new FormData(e.currentTarget).get("title"));
}}>
  <input name="title" defaultValue={initialTitle} />
</form>
```

Don't bind `value` to the committed value while the uncommitted text lives only in the DOM (`value={props.name} onChange={...}` with no draft): any parent refresh or binding re-run replaces what the user typed. To reset an uncontrolled form, call `form.reset()` or remount it by keying it on a changing value.

## Portal

```jsx
<Portal mount={document.body}><Modal /></Portal>
```

Renders children into `mount` (an `Element` or `ShadowRoot`) while keeping the component's reactive and ownership context with the parent. `Portal` throws on the server (SSR).
