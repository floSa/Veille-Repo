# wintermeyer/vutuv

> **A federated, self-hostable professional social network**, for individuals, organizations and intranets.

## The problem
Proprietary professional networks lock in profiles and contacts.
An organization cannot host its own.

## What it actually does
Profiles, posts, direct messages, domain-verified organization pages and job listings.
Federates over ActivityPub when each member opts in.
Passwordless sign-in, Markdown and JSON outputs, OAuth 2 REST API.
Image moderation by a local Ollama vision model, which can be disabled.

## How it is wired
```mermaid
flowchart TD
  web["lib/vutuv_web"] --> ctx["lib/vutuv"]
  ctx --> repo["priv/repo"]
  web --> gt["priv/gettext"]
  cfg["config/runtime.exs"] --> ctx
  dep["scripts/deploy.sh"] --> rel["rel/env.sh.eex"]
  rel --> sysd["scripts/systemd"]
```

## Trying it
```bash
mise install
mix setup
mix phx.server
```

## Cost and gotchas
Needs Elixir, Erlang, Node and PostgreSQL; nginx and SMTP for production, see `docs/ADMINS.md`.
Image moderation requires Ollama.

## What it is not
Not a network with LinkedIn's audience.
Actual reach in the Fediverse cannot be measured, according to the README itself.

## Alternatives
- Mastodon: cited as a federated network that can follow members.

## For you
Worth watching: local-model moderation and the architecture documentation are concrete cases to study, the product itself is off topic.
