# starlake-ai/qod

> Secure gateway for DuckDB and DuckLake: governed access for humans, BI and AI agents.

## The problem
DuckDB has no users, no network listener and no permissions: exposing it to several teams or agents is risky.

## What it actually does
A single binary launches DuckDB nodes on demand and routes queries. It enforces table, row and column security (masking) inside the engine. Clients connect through Arrow Flight SQL (JDBC, ODBC, ADBC), through DuckDB's native Quack protocol, through a read-only REST API or through MCP. Agents write to branches that a human merges. A heavy query can be spread across several nodes.

## How it is wired
```mermaid
flowchart LR
    A["BI, JDBC, ADBC, agents MCP"] --> B["Passerelle QoD : Flight SQL 31338"]
    B --> C["Authentification et droits"]
    C --> D["Pool de nœuds DuckDB"]
    D --> E["Catalogue DuckLake : Postgres"]
    D --> F["Stockage objet S3"]
```

## Trying it
```bash
uvx qod@latest serve --demo
uvx qod@latest serve ./sales.duckdb
docker run --rm -p 20900:20900 -p 31338:31338 starlakeai/quack-on-demand demo
```

## Cost and gotchas
The demo only needs `uv`, but it is deliberately insecure. For production, you need your own Postgres and object storage. The REST route requires a reverse proxy with rate limiting. macOS Intel is not supported. README truncated: the end was not read.

## What it is not
Not a distributed engine for hundreds of nodes with distributed writes: distribution only targets standalone `SELECT`s, on a few to a few dozen nodes. Not a simple embedded DuckDB.

## Alternatives
Trino, Dremio and StarRocks for a large-scale distributed engine; DuckDB alone for a single application.

## For you
Watch: a useful governance layer for exposing a DuckLake lake to agents and BI, but the surface is wide and the project is young.
