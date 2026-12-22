# software-mansion-labs/live-stash

> **Saves and restores the state of a Phoenix LiveView after a reconnection.**

## The problem
When the WebSocket connection drops, the server-side assigns are lost.
The user gets a reset page.

## What it actually does
You declare the keys to keep, call `stash/1`, then `recover_state` at `mount`.
Choice of storage: ETS by default, browser, Redis or Mnesia.
Optional automatic saving.

## How it is wired
```mermaid
flowchart TD
  API["lib/live_stash.ex"] --> OPT["opts_helpers.ex"]
  API --> AD["adapter.ex"]
  SUP["application.ex"] --> AD
  AD --> ETS["ETS"]
  AD --> BR["navigateur"]
  AD --> RM["Redis, Mnesia"]
  DEMO["examples/showcase_app"] --> API
```

## Trying it
No shell command documented; add `{:live_stash, "~> 1.0"}` to `mix.exs` and initialize the script in `app.js`.

## Cost and gotchas
Free. You need Elixir and Phoenix, and Redis if you pick that adapter.

## What it is not
It is not meant for forms, interface toggles or URL state.
The README points to better options for these cases.

## Alternatives
No repository named; the README refers to LiveView's native mechanisms.

## For you
Skip outside a Phoenix project: a need specific to the Elixir ecosystem.
