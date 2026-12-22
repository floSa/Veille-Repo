# agrinman/tunnelto

> **A service that exposes a local server** through a public HTTPS URL, for developers.

## The problem
Receiving webhooks or showing a local demo requires a public address.

## What it actually does
The code has been removed from this repository: only the README remains, which points to tunnelto.dev.
The service advertises HTTPS, WebSocket, subdomains, a request inspector and an MCP server.
None of this can be verified in the repository.

## How it is wired
Simplified diagram based on the summary sheet, since the repository contains only the README.
```mermaid
flowchart TD
  local["serveur local :8000"] --> cli["tunnelto"]
  cli --> svc["tunnelto.dev"]
  svc --> url["URL HTTPS publique"]
  url --> hook["webhooks"]
  readme["README.md"] --> svc
```

## Trying it
```bash
curl -sL https://tunnelto.dev/install.sh | sh
tunnelto --port 8000
```

## Cost and gotchas
Pricing is not documented here. Traffic goes through a third party, and installation runs a remote script.

## What it is not
It is no longer an auditable open source project: the old code has been removed.

## Alternatives
No alternative named in the README.

## For you
Skip: emptied repository and closed service, unacceptable for exposing a model or data.
