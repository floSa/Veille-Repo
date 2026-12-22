# itskovacs/trip

> **Self-hosted travel planner** with a map of points of interest, for individuals.

## The problem
Spotted places and trip stages get scattered across notes and services that collect data.

## What it actually does
Lets you place points of interest on a map, build multi-day itineraries and share them with companions. An Angular frontend calls a Python API, also exposed to an MCP server. OIDC authentication is configurable.

## How it is wired
```mermaid
flowchart TD
  A["src/src main.ts"] --> B["backend/trip"]
  C["mcp-server/auth.py"] --> B
  D["alembic migrations"] --> B
  E["Dockerfile"] --> A
  E --> B
  F["docker-compose.yml"] --> E
```

## Trying it
```bash
docker-compose up -d
docker pull ghcr.io/itskovacs/trip:1
docker run -d -p 8080:8000 -v ./storage:/app/storage ghcr.io/itskovacs/trip:1
```

## Cost and gotchas
Free, with optional donations. A Docker host is needed; the data lives in the `storage` volume, to back up yourself.

## What it is not
Not a booking service nor GPS navigation. The README does not document the use of the MCP server, only the code diagram mentions it.

## Alternatives
None cited in the README.

## For you
Worth watching: a small readable example of a Python application also exposed to an agent through MCP, but the use remains personal.
