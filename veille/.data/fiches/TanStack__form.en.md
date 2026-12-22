# TanStack/form

> **Headless form state management**, in TypeScript, for several web frameworks.

## The problem
Complex forms accumulate state, asynchronous validations and nested fields that are hard to maintain.

## What it actually does
A shared core, `form-core`, wrapped by React, Preact, Svelte, Angular and other adapters.
Synchronous or asynchronous validation with debouncing.
Nested fields, full typing.
Rendering is up to you.

## How it is wired
```mermaid
flowchart TD
  RF["react-form"] --> FC["form-core"]
  SF["svelte-form"] --> FC
  AF["angular-form"] --> FC
  EX["examples react"] --> RF
  GEN["generate-docs.ts"] --> DOC["docs"]
  DOC --> FC
```

## Trying it
No command documented in the README: it points to the documentation and CONTRIBUTING.md.

## Cost and gotchas
Free (MIT). You need a JavaScript or TypeScript front-end project.

## What it is not
It is not a visual component library nor a no-code form builder.

## Alternatives
None named in the README.

## For you
Skip: a front-end building block, only useful if you write a real web app around a model.
