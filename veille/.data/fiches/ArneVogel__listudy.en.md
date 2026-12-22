# ArneVogel/listudy

> **Chess training web app, written in Elixir with Phoenix.**

## The problem
Memorising openings and working on tactics calls for a dedicated training tool.

## What it actually does
A Phoenix site backed by PostgreSQL, with PGN studies, blindfold exercises and gettext translations. A Python script generates opening images (optional).

## How it is wired
```mermaid
flowchart TD
  CF["config/config.exs"] --> EP["endpoint.ex"]
  EP --> RT["router.ex"]
  RT --> BT["blind_tactics.ex"]
  RT --> AU["authors.ex"]
  APP["application.ex"] --> SD["priv/repo/seeds.exs"]
  GT["gettext.ex"] --> PO["priv/gettext"]
  PR["scripts/prod"] --> EP
```

## Trying it
```bash
mix setup
npm install --prefix assets
mkdir priv/static/study_pgn
mkdir priv/static/images/opening
mix ecto.create
mix ecto.migrate
mix run priv/repo/seeds.exs
mix phx.server
```

## Cost and gotchas
Elixir, npm and PostgreSQL required. The expected database user and password are `postgres`: change them outside local development.

## What it is not
It is not a chess engine or a turnkey package: the README is aimed mainly at contributors and translators.

## Alternatives
None cited in the README.

## For you
Skip unless you play chess: no data or AI value.
