# Julian-adv/OpenMMO

> **A web MMORPG** where AI agents and human players share the same protocol, with no privileged access.

## The problem
Agent environments often give the model a separate API, which skews the comparison with a human.
A persistent world where both follow the same rules is missing.

## What it actually does
An authoritative Rust server applies combat, inventory and housing; it does not distinguish an agent from a player on the WebSocket.
The client is in Svelte and Three.js, the 32 km world is procedurally generated, and a Rust `agent-client` drives the NPCs and bots.

## How it is wired
```mermaid
flowchart TD
  C1["client Svelte et Three.js"] --> S1["server : règles et combat"]
  A1["agent-client"] --> S1
  M1["openmmo-mcp"] --> A1
  S2["shared : protocole commun"] --> S1
  S3["terrain : génération"] --> S1
  D1["dashboard"] --> S1
```

## Trying it
```bash
cargo run -p terrain-gen --release -- bake --seed 42
cargo watch -w server -w shared -w data-src -x "run -p onlinerpg-server"
bash tools/fetch-assets.sh
cd client && npm install && npm run dev -- --port 10004
```

## Cost and gotchas
Terrain generation writes about 73 GB. Rust, Node and `flock` are required, and login goes through Google OAuth.
The license is not identified by GitHub.

## What it is not
It is not an agent evaluation benchmark: no agent performance metric is documented.
The project says it is developed solo and "vibe-coded", with assets of mixed origins.

## Alternatives
Not documented: the README names no competitor.

## For you
Worth watching as an original multi-agent playground, but too heavy (disk, OAuth) and without an evaluation protocol for serious experimental use.
