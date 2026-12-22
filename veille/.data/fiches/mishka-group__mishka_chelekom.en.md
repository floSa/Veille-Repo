# mishka-group/mishka_chelekom

> **Generator of Phoenix and LiveView UI components**, copied directly into your project.

## The problem
Writing the components of a Phoenix application by hand takes a long time, and an opaque library limits customization.

## What it actually does
`mix` tasks read styled or unstyled templates and write the code into your project, with the chosen colors, variants and sizes. Development dependency only; Igniter makes code updates easier.

## How it is wired
```mermaid
flowchart TD
  MIX["lib/mix"] --> APP["lib/mishka_chelekom.ex"]
  APP --> COMP["priv/components"]
  APP --> HEAD["priv/headless"]
  APP --> MOB["priv/mob"]
  RULES["usage-rules"] --> COMP
  TEST["test/mishka_chelekom"] --> APP
```

## Trying it
```bash
mix mishka.ui.gen.component alert --color info --variant default
mix mishka.ui.gen.components alert,accordion,chat
```

## Cost and gotchas
Components are free, support and complete templates are paid. Requires Elixir, Phoenix and Tailwind. The `--global` option replaces Phoenix's core components.

## What it is not
It is not a runtime dependency: the generated code is yours and you maintain it. The displayed version is still 0.0.x.

## Alternatives
None named in the README.

## For you
Ignore unless you have an Elixir application: the Phoenix stack is marginal in data and AI.
