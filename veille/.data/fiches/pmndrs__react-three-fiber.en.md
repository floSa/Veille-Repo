# pmndrs/react-three-fiber

> React renderer for three.js, for building 3D scenes declaratively.

## The problem
Writing a three.js scene imperatively becomes cumbersome to tie to React state and components.

## What it actually does
A `Canvas` creates a root; the reconciler translates JSX (`mesh`, `ambientLight`...) into three.js objects. The `useFrame` hook subscribes to the render loop, and pointer events are handled by the store. Exists in web and React Native versions. An R3F version matches a React major version (8 with 18, 9 with 19).

## How it is wired
```mermaid
flowchart TD
  W["web/Canvas.tsx"] --> RT["renderer.ts et root.tsx"]
  N["native/Canvas.tsx"] --> RT
  RT --> RC["reconciler.tsx"]
  RT --> ST["store.ts"]
  ST --> LP["loop.ts : boucle de rendu"]
  ST --> EV["events.ts"]
```

## Trying it
```bash
npm install three @types/three @react-three/fiber
```

## Cost and gotchas
Free, MIT. Requires knowing React and three.js. The claim "no limitations, no overhead" comes from the README, not measured.

## What it is not
Not a library of ready-to-use components: the helpers are in `@react-three/drei` and other packages of the ecosystem.

## Alternatives
No alternative named in the README besides three.js itself.

## For you
Ignore: useful only for web 3D visualisations; outside the data/AI/MLOps core.
