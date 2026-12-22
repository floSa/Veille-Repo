# nickheyer/discopanel

> **Web panel** for managing Minecraft servers in containers, with proxy and modpacks.

## The problem
Managing several Minecraft servers, Java versions, ports and modpacks by hand is tedious.

## What it actually does
Runs each server in its own container, with live console, RCON, memory limits and backups.
Routes players by hostname through a proxy and installs CurseForge modpacks.
The SvelteKit front end calls a protobuf RPC API; a WebSocket hub pushes logs and events.

## How it is wired
```mermaid
flowchart TD
  A["servers/[id]/+page.svelte"] --> B["lib/api/rpc-client.ts"]
  B --> E["internal/rpc/server.go"]
  E --> F["internal/rpc/services/server.go"]
  F --> H["internal/docker/client.go"]
  F --> I["internal/proxy/manager.go"]
  F --> J["internal/db/store.go"]
  A --> G["internal/ws/hub.go"]
```

## Trying it
```bash
git clone https://github.com/nickheyer/discopanel
cd discopanel
docker run --rm -v "$(pwd):/workspace" -w /workspace -u "$(id -u):$(id -g)" bufbuild/buf:latest generate
cd web/discopanel && npm install && npm run build && cd ../..
go build -o discopanel cmd/discopanel/main.go
./discopanel
```

## Cost and gotchas
The Docker socket is mounted into the container, which grants extensive control over the host.
Authentication disabled by default; data paths identical to the host's, 1000:1000 permissions.

## What it is not
Not a hosting provider: the machine remains yours.
Precompiled binaries are not yet provided.

## Alternatives
None named in the README.

## For you
Skip it: game server administration; only the Docker plus proxy diagram can serve as inspiration.
