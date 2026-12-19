# team-alembic/ash_authentication

> Authentication library for the Elixir framework Ash: passwords, OAuth, magic links, TOTP.

## The problem
Hand-writing login, tokens, confirmation and account recovery is long and risky.

## What it actually does
The README is a documentation index: tutorials (password, API keys, Auth0, GitHub, Google, Slack, magic link, TOTP, recovery codes), topics (custom strategies, tokens, testing) and DSL references. A companion package, Ash Authentication Phoenix, integrates the whole thing into Phoenix.

## How it is wired
Simplified diagram based on the fiche, no diagram supplied.

```mermaid
flowchart TD
  A["Ressource Ash"] --> B["AshAuthentication DSL"]
  B --> C["Stratégies"]
  B --> D["Add-ons"]
  B --> E["TokenResource"]
  F["Ash Authentication Phoenix"] --> B
```

## Trying it
No documented command: the README points to the "Get Started" tutorial on hexdocs.

## Cost and gotchas
Free. Requires Elixir and Ash (not listed). The catalogue detects no licence, whereas the README header states MIT: to be verified.

## What it is not
Not a hosted identity service. Outside the Elixir and Ash ecosystem, it is of no use.

## Alternatives
No alternative named.

## For you
Ignore: specific to Elixir and Ash, with no direct connection to data or MLOps work.
