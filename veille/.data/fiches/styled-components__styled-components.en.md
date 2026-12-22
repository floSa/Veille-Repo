# styled-components/styled-components

> **Styling library** for React and React Native, writing CSS in JavaScript.

## The problem
Global CSS creates name collisions between components.

## What it actually does
According to the code: you define styled components, themes, global styles and animations.
Rendering compiles the CSS into scoped styles for the web, or into React Native styles, with server rendering.

## How it is wired
```mermaid
flowchart TD
  A["styled.tsx"] --> C["StyledComponent.ts"]
  C --> W["WebStyle.ts"]
  W --> S["Sheet.ts"]
  A --> N["StyledNativeComponent.ts"]
  N --> CN["compileNative.ts"]
  CN --> P["parser.ts"]
```

## Trying it
No command documented in the supplied README.

## Cost and gotchas
Free. Requires a React project; runtime-computed styling has a cost to measure.

## What it is not
Not a library of ready-made components. The supplied README is reduced to a path: this fiche relies on the architecture.

## Alternatives
None named in the README.

## For you
Skip: a React front-end styling question, unrelated to data.
