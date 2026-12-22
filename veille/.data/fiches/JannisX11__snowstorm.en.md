# JannisX11/snowstorm

> **Particle editor** for Minecraft Bedrock, on the web and as a VS Code extension.

## The problem
Writing particle JSON files by hand, without a preview, is slow.

## What it actually does
The sidebar edits the emitter, curves and events, and the preview replays them.
Imports and exports JSON files.
The VS Code extension reuses the same web application.

## How it is wired
```mermaid
flowchart TD
  A["App.vue"] --> B["Sidebar.vue"]
  A --> C["Preview.vue"]
  B --> D["emitter.js"]
  B --> E["curves.js"]
  F["import.js"] --> D
  D --> G["export.js"]
  H["snowstormEditor.js"] --> A
```

## Trying it
```bash
npm install
npm run watch
```

## Cost and gotchas
Free. Locally, serve the application with a server such as `npx serve`.

## What it is not
It is not an editor for Java Edition.

## Alternatives
None named in the README.

## For you
Skip, as it is content creation for a game.
