# naymspace/backpex

> **Phoenix LiveView admin panels** generated from Ecto schemas, for Elixir developers.

## The problem
Hand-writing the lists, forms, filters and permissions of a back office is repetitive.

## What it actually does
A LiveResource module declares fields, filters, actions and authorisations.
It produces the list, detail and edit views with search, metrics and live updates.
A Claude Code plugin and usage rules help agents.

## How it is wired
```mermaid
flowchart TD
  RT["router.ex"] --> LR["live_resource.ex"]
  LR --> LRI["live_resource/index.ex"]
  LR --> AUTH["authorization.ex"]
  LRI --> ADP["adapters/ecto.ex"]
  LRI --> HTML["html/resource.ex"]
  DPL["post_live.ex"] --> LR
```

## Trying it
```bash
mix archive.install hex igniter_new
mix igniter.install backpex
```

## Cost and gotchas
Free, MIT. Elixir 1.16, Phoenix 1.7 or 1.8, Tailwind 4; a single primary key per schema.
The installer modifies the project: review the diff.

## What it is not
It is not a separate service.
It is useless outside a Phoenix application.

## Alternatives
- ash_backpex: a community bridge to plug Backpex into Ash resources.

## For you
Skip it, since your stack is very likely in Python and this tool requires Elixir.
