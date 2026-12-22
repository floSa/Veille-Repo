# goravel/goravel

> **Web skeleton in Go** inspired by Laravel, for developers coming from PHP.

## The problem
In Go, assembling routing, ORM, queues, cache and authentication is left to each developer.

## What it actually does
Provides console, authentication, ORM, migrations, queues, scheduling, gRPC, mail, storage and tests, with the same organisation as Laravel.

## How it is wired
```mermaid
flowchart TD
  M["main.go"] --> B["bootstrap/app.go"]
  B --> P["bootstrap/providers.go"]
  B --> R["routes/web.go"]
  R --> C["user_controller.go"]
  C --> O["app/facades/orm.go"]
  O --> D["config/database.go"]
  O --> MG["database/migrations"]
```

## Trying it
No documented command in the README: see the online documentation.

## Cost and gotchas
Go required, plus a database and Redis depending on the modules used.

## What it is not
Not a minimal library: you adopt its structure and its facades.

## Alternatives
No alternative named in the README.

## For you
Skip: in data and AI your ecosystem is Python; useful only for a Laravel-style Go back end.
