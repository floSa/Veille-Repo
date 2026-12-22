# vuejs/vue

> **Web UI framework** Vue 2, end of life since late 2023, for existing projects.

## The problem
Building reactive web interfaces by hand forces you to synchronise the DOM and the data, with a lot of repetitive code.

## What it actually does
A virtual DOM rendering core with reactivity through dependency tracking, compilable at build time or at run time.
It also provides a single-file component compiler and server-side rendering.
The project has received neither features nor fixes since 31 December 2023.

## How it is wired
```mermaid
flowchart TD
  entry["entry-runtime.ts"] --> core["core/index.ts"]
  core --> observer["observer/index.ts"]
  observer --> watcher["watcher.ts"]
  watcher --> vdom["create-element.ts"]
  vdom --> patch["patch.ts"]
  compiler["compiler/parser/index.ts"] --> vdom
```

## Trying it
No command documented in the README: it points to vuejs.org.

## Cost and gotchas
Free under MIT. No security fixes; the README mentions an extended support offer (Vue 2 NES) for compliance constraints.

## What it is not
It is not the current version of Vue. The README asks you to start new projects on vuejs/core and to migrate existing ones.

## Alternatives
- vuejs/core: the maintained version (Vue 3).

## For you
Rule it out for any new project, including an internal dashboard, because the code is abandoned; it only matters if you inherit a Vue 2 application.
