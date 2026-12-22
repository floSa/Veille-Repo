# Tresjs/tres

> **Three.js scenes declared as Vue components**, for front-end developers doing 3D.

## The problem
Writing imperative Three.js in a Vue application forces you to manage the scene and its lifecycle by hand.

## What it actually does
A custom Vue renderer translates components into Three.js objects, with full typing and Vite.
The monorepo adds packages: Cientos (components), post-processing, Rapier physics, controls, Nuxt module.

## How it is wired
```mermaid
flowchart TD
  NX["nx.json"] --> CORE["packages/core"]
  CIE["packages/cientos"] --> CORE
  POST["packages/postprocessing"] --> CORE
  RAP["packages/rapier"] --> CORE
  PLAY["apps/playground"] --> CORE
  DOCS["apps/docs"] --> CORE
```

## Trying it
No command documented in the README, which points to the installation guide in the documentation.

## Cost and gotchas
Free. Assumes a Vue application and knowledge of Three.js; depends on Node.

## What it is not
Not a game engine or a visual editor. The functionality depends on Three.js, whose changes you have to follow.

## Alternatives
None named in the README.

## For you
Skip, unless you need to visualise data in 3D in a Vue interface: outside that case, it is pure front-end.
