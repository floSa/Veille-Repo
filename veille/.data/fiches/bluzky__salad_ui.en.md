# bluzky/salad_ui

> Phoenix LiveView components inspired by shadcn, for Elixir developers.

## The problem
Recreating accessible dialogs, menus and tables in every LiveView application takes time.

## What it actually does
It offers the components either as a ready-to-import library, or copied into the project to be modified. Mix tasks configure Tailwind, colors and JavaScript. A storybook showcases them.

## How it is wired
```mermaid
flowchart TD
  SUI["salad_ui.ex"] --> COMP["lib/salad_ui"]
  SET["salad.setup"] --> PATCH["js et tailwind patchers"]
  INST["salad.install"] --> PATCH
  INST --> COMP
  STORY["storybook"] --> COMP
  TEST["test/salad_ui"] --> COMP
```

## Trying it
```bash
mix salad.setup
mix salad.install --prefix MyUI --color-scheme slate
cd storybook
mix phx.server
```

## Cost and gotchas
Free, MIT. Elixir and Phoenix are required. Version 1.0 is in beta and the v1 components are not fully tested, according to the author, who lacks time.

## What it is not
It is not a complete port of shadcn: carousel, combobox, drawer and OTP input are missing.

## Alternatives
- shadcn/ui: the original, if the front end is in React.

## For you
Skip without a Phoenix project: beta, and an Elixir interface outside the usual data stack.
