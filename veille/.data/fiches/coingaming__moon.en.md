# coingaming/moon

> **Design system of Elixir and Tailwind components, for Phoenix web interfaces.**

## The problem
Without a shared library, every screen reinvents its components.
Visual consistency and right-to-left writing get lost.

## What it actually does
Surface UI components styled with Tailwind, with a "headless" approach.
A Phoenix site in `lib/moon_web` showcases each component.
`mix moon.gen.component` generates a component and its page; TypeScript scripts import icons and assets from Figma.

## How it is wired
```mermaid
flowchart TD
  MIX["mix.exs"] --> MOON["lib/moon"]
  TASK["lib/mix"] --> TPL["priv/templates"]
  TPL --> MOON
  FIG["scripts/typescript"] --> MOON
  MOON --> WEB["lib/moon_web"]
  TEST["test/moon_web"] --> WEB
  CONF["config/config.exs"] --> WEB
```

## Trying it
```bash
git clone git@github.com:coingaming/moon.git
./run-locally-dev.sh
mix deps.get
mix test
mix moon.gen.component Form.SomethingAwesome
```

## Cost and gotchas
You need Erlang, Elixir and Node, installed via asdf. The Figma import requires access to an assets repository whose read permission must be requested.

## What it is not
It is not a library for React or Python.
The README is mostly a contribution guide; the last push is more than a year old.

## Alternatives
None cited in the README.

## For you
Skip it: only useful to an Elixir team, and activity seems to have slowed.
