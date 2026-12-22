# facebookexperimental/Recoil

> **State management for React** based on atoms and selectors, for front-end developers.

## The problem
Sharing state between distant React components bloats the code and causes unnecessary renders.

## What it actually does
Atoms and selectors register in a state graph that hooks read from `RecoilRoot`. Packages add synchronisation, Relay and validation; a devtools extension inspects the whole thing.

## How it is wired
```mermaid
flowchart TD
  R["RecoilRoot"] --> ST["Recoil_State.js"]
  AT["Recoil_atom.js"] --> ST
  SE["Recoil_selector.js"] --> AT
  SE --> CA["LRUCache.js"]
  HK["Recoil_Hooks.js"] --> ST
  SY["recoil-sync"] --> AT
  RL["recoil-relay"] --> SE
```

## Trying it
```bash
npm install recoil
```

## Cost and gotchas
Free under MIT. Repository archived, last commit in January 2025: no more fixes to expect.

## What it is not
Not a choice for a new project. Nor is it a library for anything outside React.

## Alternatives
Not documented.

## For you
Ignore it, since the project is archived and concerns React front-end work.
