# Akryum/vue-virtual-scroller

> **Vue 3 virtual scrolling components**, to display very long lists without mounting everything.

## The problem
Mounting thousands of elements in the DOM freezes the interface and consumes memory.

## What it actually does
Only visible elements are mounted. `RecycleScroller` recycles views.
`DynamicScroller` with `DynamicScrollerItem` handles variable heights.
The computation lives in composables and a separate engine; a demo, documentation and benchmarks come with the package.

## How it is wired
```mermaid
flowchart TD
  IDX["index.ts"] --> RS["RecycleScroller.vue"]
  IDX --> DSC["DynamicScroller.vue"]
  DSC --> DSI["DynamicScrollerItem.vue"]
  DSC --> RS
  RS --> COMP["useRecycleScroller.ts"]
  COMP --> ENG["engine/cache.ts et scroll.ts"]
```

## Trying it
```bash
pnpm benchmark:preview
pnpm benchmark
```
No install command is documented in the README.

## Cost and gotchas
Free. The Vue 3 branch is shipped as ESM only: you need Vite, Nuxt, Rollup or webpack 5.
The catalogue records no licence.

## What it is not
It is not a full table component.
The Vue 2 version is elsewhere, and the README is too short to judge the API.

## Alternatives
No alternative named in the README.

## For you
Skip it: this is Vue front end, and common data interfaces (Streamlit, Gradio) do not use it directly.
