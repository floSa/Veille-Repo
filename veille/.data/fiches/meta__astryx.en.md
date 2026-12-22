# meta/astryx

> **Meta's React design system, with components, themes and a CLI designed for developers and agents.**

## The problem
Building a consistent interface means assembling components, theme and documentation. Code assistants then guess APIs.

## What it actually does
Provides over 150 typed React components, seven themes and templates. You import precompiled CSS, without a build plugin. The CLI documents the components and generates code; `swizzle` copies a component's source into the project. A theme is a set of CSS variables.

## How it is wired
```mermaid
flowchart TD
  DOC["apps/docsite"] --> CORE["packages/core"]
  CLI["packages/cli"] --> CORE
  LAB["packages/lab"] --> CORE
  CORE --> THM["packages/themes"]
  STO["apps/storybook"] --> LAB
  A11Y["internal/a11y-spec"] --> CORE
```

## Trying it
```bash
npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex
npm install -D @astryxdesign/cli
```

## Cost and gotchas
Requires React 19 or later. Project announced as beta, and the chart packages only exist as canary.

## What it is not
Not a solution for Vue or Svelte. Not a stable chart library. StyleX stays internal but appears among the dependencies to install.

## Alternatives
None named in the README.

## For you
Worth watching for styling an AI application in React: the agent-readable CLI is useful, but the beta status means waiting.
