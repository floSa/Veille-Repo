# SortableJS/vue.draggable.next

> **Vue 3 drag-and-drop component** kept in sync with the model array, for front-end developers.

## The problem
Reordering lists with a mouse or finger requires keeping the DOM and the data consistent.
It is tedious to write yourself.

## What it actually does
Wraps Sortable.js in a `draggable` component bound by `v-model`.
Handles touch, handles, moving between lists, undo and `transition-group`.
Emits Sortable's events and a `change` event describing the addition, removal or move.
The `tag` and `componentData` props let you reuse existing UI components.

## How it is wired
```mermaid
flowchart TD
  EX["example/main.js"] --> S1["src/vuedraggable.js"]
  S1 --> S2["src/core/componentStructure.js"]
  S1 --> S3["src/core/renderHelper.js"]
  S1 --> S4["src/core/sortableEvents.js"]
  S3 --> S5["src/util/tags.js"]
```

## Trying it
```bash
yarn add vuedraggable@next
npm i -S vuedraggable@next
```

## Cost and gotchas
Free. `itemKey` is mandatory and the `item` slot replaces the default slot of the Vue 2 version.
Last push in September 2023, with 196 open issues.

## What it is not
It is not the Vue 2 or Vue 1 version, which lives in another repo.
Do not combine the `list` and `modelValue` props.

## Alternatives
- SortableJS/Vue.Draggable: for a Vue 2 or Vue 1 project.

## For you
Skip for a data / AI profile: it is a Vue interface building block, useful only if you build a front end with reorderable lists.
