# jhubbardsf/svelte-sortablejs

> **Unofficial Svelte wrapper** around SortableJS, for drag-and-drop reorderable lists.

## The problem
Wiring SortableJS into Svelte by hand means managing options and events yourself.

## What it actually does
Provides a `SortableList` component that exposes as props the SortableJS options (groups, sorting, handle, animation, swap, multi-drag) and events such as `onEnd` or `onAdd`. A routes folder reproduces the official examples as a demo.

## How it is wired
```mermaid
flowchart TD
  IDX["src/lib/index.ts"] --> SL["SortableList.svelte"]
  HOME["index.svelte"] --> IDX
  LAY["__layout.svelte"] --> HOME
  APP["src/app.html"] --> LAY
  TW["tailwind.config.cjs"] --> APP
```

## Trying it
```bash
npm i -D @jhubbardsf/svelte-sortablejs
```

## Cost and gotchas
Free, but no licence is declared and the last push dates from February 2023: compatibility with recent Svelte versions is not documented.

## What it is not
It is not an official SortableJS or Svelte package. Several props in the README still have no documented type or default value.

## Alternatives
No alternative named in the README.

## For you
Avoid: with no licence and no update in over three years, the risk is too high for a component this simple to rewrite.
