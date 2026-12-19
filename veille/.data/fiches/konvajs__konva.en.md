# konvajs/konva

> 2D canvas framework with a scene graph for editors, whiteboards and interactive diagrams.

## The problem
The HTML canvas is raw drawing: without an object graph, handling events, drag-and-drop and transformations is tedious.

## What it actually does
A Stage, Layer, Group, Shape graph where each shape has its own events, drag-and-drop, transformations, animations, cache and export. Filters, server-side rendering via `canvas`, `skia-canvas` or `@napi-rs/canvas`, and drawing in a Web Worker. React, Vue, Svelte and Angular integrations.

## How it is wired
```mermaid
flowchart TD
  ST["src/Stage.ts"] --> LY["src/Layer.ts"]
  LY --> GR["src/Group.ts"]
  GR --> SH["src/Shape.ts"]
  SH --> CV["src/Canvas.ts"]
  CV --> CX["src/Context.ts"]
  CX --> BK["canvas-backend.ts ou skia-backend.ts"]
```

## Trying it
```bash
npm install konva
npm install konva canvas
```

## Cost and gotchas
Free, MIT according to the README (license detected as "unidentified" by GitHub). On the Node side, a rendering engine must be installed separately. The project is run by the Polotno team, a commercial editor SDK.

## What it is not
Not a complete editor: a drawing engine. The ready-to-use editor is Polotno, which is paid.

## Alternatives
Polotno: a commercial SDK built on Konva, for embedding a ready-made design editor.

## For you
Ignore: a web UI graphics library, with no direct relation to your data/AI work.
