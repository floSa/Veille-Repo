# demarche-numerique/demarche.numerique.gouv.fr

> **French government platform for putting administrative procedures online.**

## The problem
Administrations have to digitize their procedures without developing each form.

## What it actually does
A Ruby on Rails application with component-based views and a GraphQL API.
Business models persist in PostgreSQL; Redis and libvips complete the picture.
Maintenance tasks, RSpec and Playwright tests frame the code.

## How it is wired
```mermaid
flowchart TD
  RT["config/routes"] --> V["app/views et components"]
  RT --> GQ["app/graphql"]
  V --> MO["app/models"]
  GQ --> MO
  MO --> DB["db/migrate"]
  TK["app/tasks"] --> MO
  SP["spec"] --> MO
```

## Trying it
```bash
bin/setup
bin/dev
```

## Cost and gotchas
Real requirements: Ruby, Bun, PostgreSQL 15, Redis and libvips.
In production, a reverse proxy must rewrite `X-Forwarded-For`, otherwise protections can be bypassed.

## What it is not
Not a turnkey form builder installable in one command.
AGPL: a modified service must publish its code.

## Alternatives
No alternative repository named in the README.

## For you
Worth watching: its GraphQL API can serve as a data source on administrative case files.
