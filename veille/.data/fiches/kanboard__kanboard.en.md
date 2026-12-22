# kanboard/kanboard

> **Lean self-hosted Kanban project management**, for small teams.

## The problem
SaaS task management tools are heavy and keep the data on their side.

## What it actually does
PHP application with Kanban boards, automatic actions, JSON-RPC API, plugins and notifications.
In maintenance mode: small fixes by the author, evolution depending on contributions.

## How it is wired
```mermaid
flowchart TD
  C["Navigateur"] --> IDX["index.php"]
  API["jsonrpc.php"] --> PROC["app/Api/Procedure"]
  IDX --> CTRL["app/Controller"]
  CTRL --> ACT["app/Action"]
  CTRL --> MOD["app/Model"]
  PROC --> MOD
  MOD --> PDB["libs/picodb"]
```

## Trying it
No command in the README, which refers to the documentation (installation and Docker).

## Cost and gotchas
Free, MIT. PHP and a database to maintain if you don't use the Docker image.

## What it is not
It is not an actively evolving project: no major new features expected.
It is not a complete management suite.

## Alternatives
No alternative named in the README.

## For you
Watch it: a lightweight Kanban with an API, usable in a homelab, provided you accept it will barely evolve.
