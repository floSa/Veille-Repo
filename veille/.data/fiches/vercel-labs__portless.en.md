# vercel-labs/portless

> **Local proxy** that replaces port numbers with stable `.localhost` URLs.

## The problem
In development, ports change or collide between projects and worktrees.
Cookies, OAuth redirects and agent scripts then target the wrong application.

## What it actually does
Each application gets a port between 4000 and 4999 via `PORT` and registers a named route.
The proxy serves `https://<nom>.localhost` over HTTP/2 with a local certificate authority.
Git worktrees get a subdomain; a LAN mode and tunnels allow sharing.
An MCP server lists routes and URLs for agents, without starting the servers.

## How it is wired
```mermaid
flowchart TD
  CLI["cli.ts"] --> CMD["commands.ts"]
  CMD --> PX["proxy.ts"]
  PX --> RT["routes.ts"]
  PX --> CERT["certs.ts"]
  CMD --> HOSTS["hosts.ts"]
  CMD --> MCP["mcp.ts"]
  CMD --> TUN["tunnel.ts"]
```

## Trying it
```bash
npm install -g portless
portless myapp next dev
portless doctor
```

## Cost and gotchas
Node 24+. The first launch installs a CA in the system store and may ask for `sudo` (port 443).
Pre-1.0 project: a change in the state format may require running `portless trust` again.

## What it is not
Not a production proxy: upstream certificate verification is disabled.
Some frameworks ignore `PORT` and depend on the flags added by the tool.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful if you run several web apps and agents in parallel, less so for pure notebook work.
