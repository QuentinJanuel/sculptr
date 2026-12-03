---
sidebar_position: 5
title: The panel
---

# The panel

A mod can put its own control panel beside the game, in the host's window. This can be useful for putting configuration settings or visual cues that wouldn't fit inside the game area.

```ts
export default createMod((mod) => {
  const key = mod.ui.state("KeyH", { persist: "hitKey" });
  const hits = mod.ui.state(0);

  mod.ui.panel({ title: "My mod" }, (ui) => [
    ui.section({ title: "Controls" }, [
      ui.keybind({ label: "Do the thing", value: key }),
      ui.text(() => `${hits.value} so far`, { tone: "muted" }),
      ui.button({ label: "Reset", onClick: () => (hits.value = 0) }),
    ]),
  ]);
});
```

The mod describes the panel as data; the host renders it with its own components and owns how it
looks. A panel needs a host with a window to render it: the patched game knows nothing about it.

`panel()` is only valid inside `createMod`'s callback. A mod may declare several; the host shows
the mod's name beside each panel's title.

## States

States are variables that will automatically trigger re-renders when their value gets updated. They function like Vue `ref`s and `computed`s.

```ts
const name = mod.ui.state("world", { persist: "name" });
const greeting = mod.ui.computed(() => `hello ${name.value}`);

name.value = "there"; // will trigger a re-render
```

`persist` keeps the value under that key in the mod's settings, which the host stores. With a host
that stores none, every value starts from its default.

Texts, labels, values and `disabled` take a fixed value, a `state`, a `computed`, or a function
of them.

## Nodes

- Layout: `section`, `row`, `col`, `grid`, `scroll`, `separator`, `spacer`.
- Display: `text`, `badge`, `progress`, `image`.
- Controls: `button`, `toggle`, `input`, `select`, `keybind`. A control bound to a `state` writes
  it back; `onClick`, `onChange` and `onSubmit` are there for anything else.
- Regions: `dynamic(fn)` re-runs when what it reads changes; `each(source, render, { key })` is a
  keyed list.

A node says what it is (`tone: "danger"`, `variant: "primary"`), never how it looks: there are no
colours, sizes or CSS. `keybind` holds a `KeyboardEvent.code`, `""` when unbound.

A `section` is also how a panel groups things: nest one in another for a sub-group, and
`collapsible: true` lets the player fold it. Whether it is folded is the host's business, so keep a
collapsible section's nodes stable (an `each` keyed by item, not a `dynamic` that re-runs every
frame), or the host may draw it afresh, unfolded.

## Images

```ts
ui.row([ui.image({ src: "https://cdn.example/icons/apple.png", alt: "Apple" }), ui.text("Apple")]);
```

`alt` is required: a screen reader says it (`""` for a picture whose words are already beside it). `size` is `"icon"` (a line of text, the default),
`"small"` or `"medium"`, and the host picks the pixels.

The host decides what it loads. `src` may be an `https:` URL, a `data:image/` URL (a picture bundled
into the mod), or `http:` to `localhost` for a mod's dev server; anything else is not loaded.
`uiImageSource` in `@sculptr/sculptr/ui` is that rule. Serve pictures with CORS
(`Access-Control-Allow-Origin`): a host that is cross-origin isolated can only load them that way. A picture that is refused or fails to load
takes no room, so put the words beside it in a `text` rather than only in `alt`.

A host older than `image` has no `ui.image`; check `"image" in ui` if your mod must run there.
