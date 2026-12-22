# 18F/identity-idp

> The identity provider of Login.gov, for single sign-on to participating US government services.

## The problem
Each agency would manage its own accounts. The public would have as many passwords and different security levels.

## What it actually does
A Rails application: controllers call business services and render views made of components and JavaScript.
Persists to a database, sends codes by SMS or voice via `lib/telephony`.
Translations in `config/locales`, RSpec tests and Docker images.

## How it is wired
```mermaid
flowchart TD
  CT["app/controllers"] --> SV["app/services"]
  CT --> VW["app/views"]
  VW --> CP["app/components"]
  VW --> JS["app/javascript"]
  SV --> DB["db/primary_migrate"]
  SV --> LB["lib/telephony"]
  SP["spec - RSpec"] --> CT
```

## Trying it
```bash
make README.md
```
This command only regenerates the README; for local installation it points to the "Local Development" documentation.

## Cost and gotchas
Ruby on Rails, a database and telephony services to provide. The licence is not identified by GitHub: read it before reuse.

## What it is not
It is not a generic IdP ready to deploy: it is tailored to Login.gov. The README documents neither protocols nor configuration.

## Alternatives
No alternative named in the README.

## For you
Skip it: interesting to read as an example of identity at scale, but outside your data and AI scope.
