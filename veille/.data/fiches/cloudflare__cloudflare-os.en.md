# cloudflare/cloudflare-os

> Enterprise **AI agent environment**, with sandboxed mini-applications and controlled access.

## The problem
Giving agents access to internal tools forces a choice between approving everything by hand and allowing everything.

## What it actually does
An agent chat builds "gadgets", private applications that can be shared and modified.
Gatekeepers limit access to each resource, log it and submit side effects for approval.
Approval is deferred: the result is simulated while the agent keeps going.
The language model is your choice, including self-hosted.

## How it is wired
```mermaid
flowchart TD
  FE["workshop-frontend"] --> BE["workshop-backend"]
  BE --> GG["gatekeeper-google"]
  BE --> GM["gatekeeper-microsoft"]
  CFG["wrangler.jsonc"] --> BE
  REL["scripts/release"] --> CFG
```

## Trying it
```bash
pnpm run-local
pnpm dev-server
pnpm dev-client
```

## Cost and gotchas
A language model to supply, OAuth credentials per service; deployment is documented on a Cloudflare account.
The local launch is not meant for production, and hosting on your own `workerd` is "coming".

## What it is not
Not an operating system. Early access version, with acknowledged rough edges.

## Alternatives
No alternative named in the README.

## For you
Watch closely for its agent permission model, transferable even without adopting the platform.
