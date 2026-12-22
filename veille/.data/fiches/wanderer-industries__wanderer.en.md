# wanderer-industries/wanderer

> **A mapping tool** for EVE Online, hosted or self-hostable, for players.

## The problem
Navigating with several characters in EVE Online requires a shared, up-to-date map. The README positions itself as a replacement for Pathfinder.

## What it actually does
An Elixir/Phoenix web application with a PostgreSQL database and an interactive React map. It shows all characters on a single page. A community edition is self-hosted; a cloud version is run by the team and updated more often.

## How it is wired
```mermaid
flowchart TD
  CONF["config/config.exs"] --> APPEX["wanderer_app/application.ex"]
  APPEX --> APP["lib/wanderer_app"]
  ROUTER["wanderer_app_web/api_router.ex"] --> WEB["lib/wanderer_app_web"]
  WEB --> APP
  APP --> REPO["priv/repo"]
  APP --> ACL["acls.ex"]
  REL["rel/docker-entrypoint.sh"] --> APPEX
```

## Trying it
```bash
mix setup
make yarn
make server
```
First copy `.env.example` to `.env` and fill it in; the interface is on `localhost:8000`.

## Cost and gotchas
Self-hosting leaves server, backups and security to you, with no support guarantee. The community edition gets new features later.

## What it is not
It is not a geographic mapping tool: it only serves EVE Online. Funding relies on donations, according to the README.

## Alternatives
- Pathfinder: the tool Wanderer wants to replace, to be preferred if you already use it.

## For you
Skip on the data / AI side: usage limited to a game, even if the Phoenix and React application can be read as an architecture example.
