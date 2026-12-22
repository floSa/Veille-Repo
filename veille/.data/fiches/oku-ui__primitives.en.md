# oku-ui/primitives

> **Vue interface components** with no imposed style, accessible, for building a design system.

## The problem
Writing an accessible menu, dialog or slider yourself takes time.
Styled libraries impose their look.

## What it actually does
The pnpm monorepo provides Vue primitives in `packages/core`, inspired by Radix.
The README's list marks most as done; Form is not started, Select and NavigationMenu are in progress.
Demos live in Storybook, a documentation site and a Nuxt playground.

## How it is wired
```mermaid
flowchart TD
  ws["pnpm-workspace.yaml"] --> core["packages/core"]
  ws --> plugins["packages/plugins"]
  nx["nx.json et turbo.json"] --> scripts["scripts_c"]
  scripts --> core
  core --> storybook[".storybook"]
  core --> comps[".docs/components"]
  core --> play["playground/nuxt-app"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, MIT licence. You need a Vue project and Node.
The tests and documentation column is almost empty: check quality before adopting.

## What it is not
It is not a ready-to-use themed kit.
It cannot be used outside Vue.

## Alternatives
None is offered as a replacement; Radix Vue and Headless UI are only credited.

## For you
Skip for a data profile, as this is a Vue front-end building block and your demo interfaces rarely go that way.
