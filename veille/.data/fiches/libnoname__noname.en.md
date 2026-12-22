# libnoname/noname

> **Card game** inspired by the "Sanguosha" genre, playable in the browser, on mobile or desktop, in Chinese.

## The problem
Playing this kind of game with extensible rules requires an open engine that players can modify.

## What it actually does
Game core in `apps/core`, packaged for mobile and desktop.
Character and rule extensions, with a template provided.
A server package is included.

## How it is wired
```mermaid
flowchart TD
  mob["apps/mobile"] --> core["apps/core"]
  elec["apps/electron"] --> core
  core --> fs["packages/fs"]
  core --> jit["packages/jit"]
  srv["packages/server"] --> core
  build["scripts/build.ts"] --> core
```

## Trying it
```bash
pnpm install
pnpm dev
```

## Cost and gotchas
Node 20.19 or 22.12 minimum, pnpm 9; Firefox not supported. The authors ask that it not be used commercially.

## What it is not
It is not a generic game engine.
The documentation and interface are in Chinese.

## Alternatives
None retained: the README only cites a fork that it criticizes.

## For you
Skip it: a leisure game with nothing for data or AI work.
