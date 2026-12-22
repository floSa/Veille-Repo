# MengTo/threeui

> **WebGL and shader visual components** for React, aimed at developers of showcase pages.

## The problem
Writing animated shader backgrounds for a web page requires rare graphics skills.

## What it actually does
Publishes on npm 50 parent components and their free variants, with full source.
A Vite site lets you browse them and copy the code.
Some render entire HTML documents and require files copied into the public folder.
Pro components are downloaded with an authenticated CLI.

## How it is wired
```mermaid
flowchart TD
  main["src/main.tsx"] --> app["src/App.tsx"]
  app --> browse["components/BrowsePage.tsx"]
  browse --> cat["data/shaders.tsx"]
  sync["sync-community-from-main.mjs"] --> cat
  pkg["src/package-components/"] --> idx["src/index.ts"]
  cli["packages/cli"] --> pkg
```

## Trying it
```bash
npm install
npm run dev
npm install @designcodeio/threeui
npx @designcodeio/threeui-cli add cross-beam
```

## Cost and gotchas
The Community version is free; the `add` CLI requires a paid ThreeUI Pro account.
Repository created in August 2026, synced from a private project.

## What it is not
It is not a 3D engine like a scene library, and Pro is not open source.

## Alternatives
No alternative named in the README.

## For you
Skip it: visual effects for showcase sites, of no use for data or MLOps work.
