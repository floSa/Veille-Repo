# hackclub/hcb

> **Fiscal sponsorship platform** for hackathons and high school clubs, run by Hack Club.

## The problem
Small groups need to receive and spend money without setting up their own nonprofit.

## What it actually does
A Ruby on Rails application that manages each organization's restricted funds: transfers, cards, transactions.
Controllers delegate to services and models backed by PostgreSQL, with ERB views.
Hack Club uses it for its own program.

## How it is wired
```mermaid
flowchart TD
  CTRL["app/controllers"] --> VIEWS["app/views"]
  VIEWS --> JS["app/javascript"]
  CTRL --> SRV["app/services"]
  SRV --> MOD["app/models"]
  MOD --> DB["db/schema.rb"]
  CONF["config/initializers"] --> SRV
  SPEC["spec RSpec"] --> MOD
```

## Trying it
No command in the README: the development environment (Codespaces, Docker or native) is described in the documentation.

## Cost and gotchas
AGPL-3.0 license: hosting a modified version requires publishing its code.
Requires Ruby and third-party financial integrations.

## What it is not
It is not generic accounting software.
The code does not grant 501(c)(3) status, which belongs to Hack Club.

## Alternatives
None named in the README.

## For you
Ignore, as it is a nonprofit finance application with no documented data or AI component.
