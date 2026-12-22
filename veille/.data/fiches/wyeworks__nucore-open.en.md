# wyeworks/nucore-open

> **A Rails application** for managing university research facilities and their instruments.

## The problem
Instrument reservations, orders and billing between labs are hard to track.

## What it actually does
Controllers, services and models, HAML views, recurring tasks in `lib/daemons`.
Optional modules: payment, power relays, projects, Sanger sequencing, LDAP, SAML.

## How it is wired
```mermaid
flowchart TD
  C["app/controllers"] --> S["app/services"]
  C --> V["app/views"]
  S --> M["app/models"]
  M --> DB["db/schema.rb"]
  R["lib/daemons"] --> M
```

## Trying it
```bash
./docker-setup.sh
docker-compose run app bundle exec rake demo:seed
docker-compose up
```

## Cost and gotchas
Oracle or MySQL database. Demo accounts have a known password: do not expose them.

## What it is not
Not a general-purpose LIMS.
Per-institution customization goes through a derived repository to keep in sync.

## Alternatives
Not documented.

## For you
Skip: administrative management of facilities, with no data or AI side.
