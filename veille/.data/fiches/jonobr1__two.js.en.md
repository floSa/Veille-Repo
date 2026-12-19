# jonobr1/two.js

> 2D drawing API that renders the same scene in WebGL, canvas or SVG, for web developers.

## The problem
Drawing the same graphic scene in canvas, SVG and WebGL forces you to write three different codebases.

## What it actually does
A scene of groups and paths renders in canvas, SVG or WebGL as you choose. It can import sanitized SVG (`two.load()`). It also runs server-side with node-canvas to save images.

## How it is wired
```mermaid
flowchart TD
  A["src/two.js"] --> B["src/group.js"]
  B --> C["src/path.js"]
  A --> D["renderers/canvas.js"]
  A --> E["renderers/svg.js"]
  A --> F["renderers/webgl.js"]
```

## Trying it
```bash
npm install --save two.js
npm install canvas   # pour le rendu sans navigateur
```

## Cost and gotchas
Free. Server rendering requires node-canvas, installed separately. The README notes the absence of tree shaking: the main import loads all modules.

## What it is not
Not a 3D engine or a data charting library: it is low-level 2D drawing, with no axes or statistics.

## Alternatives
No alternative named in the README.

## For you
Ignore: for data visualizations, a charting library is more direct; two.js is only worthwhile for custom 2D drawing.
