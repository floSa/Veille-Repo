# cloudflare/computer

> **Virtual file system in a Durable Object with execution**, for building agents on Cloudflare.

## The problem
An agent needs persistent files and somewhere to run code without managing servers.

## What it actually does
The source of truth for state is SQLite inside the Durable Object.
Three backends: a container with a FUSE mount, a just-bash shell in a Worker, or a JavaScript module in Codemode.
`workspace.runtime.exec` is the single entry point.

## How it is wired
```mermaid
flowchart TD
  EX["examples/"] --> C["packages/computer"]
  C --> DO["packages/dofs"]
  C --> RPC["packages/rpc"]
  RPC --> CD["packages/computerd"]
  CD --> DO
```

## Trying it
```bash
npm install
npm run build:types
```

## Cost and gotchas
A Cloudflare account, and billing for Workers and container resources is on you.
The container backend is declared unfit for production; `docs/` describes the intent, not the code.

## What it is not
It is not portable outside Cloudflare.
Large sequential reads are slower than on a real disk.

## Alternatives
The README compares against cloudflare/sandbox-sdk for performance.

## For you
Watch: an interesting sandbox model for agents, worth testing if you already deploy on Cloudflare.
