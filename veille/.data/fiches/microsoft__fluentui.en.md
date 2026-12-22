# microsoft/fluentui

> **Microsoft UI components** in React and Web Components, for web application developers.

## The problem
Building a consistent and accessible interface in the Microsoft style requires many components to design and maintain.

## What it actually does
Nx monorepo gathering React v9 (`@fluentui/react-components`), React v8 (`@fluentui/react`) and Web Components, with icons, charts, documentation sites and visual tests. v8 and v9 can be combined for a gradual migration.

## How it is wired
```mermaid
flowchart TD
  WP["tools/workspace-plugin"] --> RC["packages/react-components"]
  IC["react-icons-mdl2"] --> R8["packages/react"]
  RC --> EX["packages/react-examples"]
  R8 --> EX
  EX --> DOC["apps/public-docsite"]
  RC --> VR["vr-tests-react-components"]
```

## Trying it
No command documented in the README, which refers to the getting started guides at react.fluentui.dev.

## Cost and gotchas
Free. The licence is not identified by GitHub: read the file before integration. React Northstar has been end of life since July 2025.

## What it is not
Not a single library but three projects with distinct packages. For new work, do not start from v8.

## Alternatives
Not documented.

## For you
Ignore unless you need a React interface aligned with Microsoft 365, since this is not a data or AI tool.
