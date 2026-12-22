# vuejs/core

> **The core of the Vue JavaScript framework, for reactive component-based interfaces.**

## The problem
Synchronising interface and data by hand produces fragile code.
Without components, a growing interface becomes unreadable.

## What it actually does
The repository compiles templates and single-file components into render functions.
The reactivity system tracks dependencies and the virtual DOM engine updates the display.
Packages cover the DOM, server rendering and SSR compilation.

## How it is wired
```mermaid
flowchart TD
  SFC["compileScript.ts"] --> P["parser.ts"]
  P --> CG["codegen.ts"]
  CG --> REN["renderer.ts"]
  RX["reactive.ts"] --> DEP["dep.ts"]
  COMP["component.ts"] --> RX
  DOM["runtime-dom"] --> REN
```

## Trying it
No command documented in the README: the documentation is on vuejs.org.

## Cost and gotchas
Free. The repository's issues are reserved for bugs and feature requests; questions go to the forum.

## What it is not
Not a complete application framework: routing and global state come from other projects.
This repository holds the core, not a library of visual components.

## Alternatives
None named in the README.

## For you
Worth watching: a reasonable choice for the interface of an internal data tool if the team knows JavaScript, off topic for modelling.
