# jaisurya-dev-art/rigby2d

> Free 2D skeletal animation editor for games and films, with runtimes for nine engines.

## The problem
Spine and Live2D are paid and closed for animating 2D characters with bones and meshes.

## What it actually does
Rig editor (bones, meshes, IK) with AutoRig from PSD, SVG or Aseprite, timeline, film workshop, GPU rendering. Exports to JSON or `.skel` played by runtimes (Godot, Unity, Phaser, PixiJS, Rust, etc.). Optional MCP server to drive it through an assistant.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.

```mermaid
flowchart LR
    A["PSD SVG Aseprite"] --> R["AutoRig"]
    R --> E["src/editor"]
    E --> C["src/core"]
    C --> X["JSON ou skel et atlas"]
    X --> T["runtimes/"]
    M["src/mcp"] --> C
```

## Trying it
```bash
git clone https://github.com/jaisurya-dev-art/rigby2d.git
cd rigby2d
npm install
npm run dev
```

## Cost and gotchas
Free, offline. Brands and characters in the branding folder are proprietary. The README mentions MIT and Apache 2.0: the catalog indicates Apache-2.0. DragonBones demos are CC BY-NC-SA.

## What it is not
Not an AI art generator. Spine compatibility is provided without guarantee.

## Alternatives
Spine, DragonBones and Live2D are cited as equivalents.

## For you
Ignore: game animation, outside the data/AI scope, unless you have a specific 2D need.
