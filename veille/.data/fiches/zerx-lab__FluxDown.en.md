# zerx-lab/FluxDown

> **Multiprotocol download manager** with an API and MCP server, for desktop, mobile and NAS.

## The problem
Large slow or interrupted downloads, and controlling them remotely or by script, remain painful.

## What it actually does
Rust engine with dynamic segmentation: HTTP, FTP, BitTorrent, eD2K, HLS and DASH, with resume through SQLite or PostgreSQL.
Desktop, web, mobile and CLI clients, browser extension.
REST API, aria2-compatible JSON-RPC and a 12-tool MCP server.

## How it is wired
```mermaid
flowchart TD
  ui["crates/app"] --> agent["native/agent"]
  web["web/src"] --> agent
  agent --> daemon["native/daemon"]
  daemon --> engine["native/engine"]
  cli["native/cli"] --> agent
  mob["mobile/Android"] --> agent
```

## Trying it
```bash
docker compose -f docker/docker-compose.yml up -d
fluxdown ping
fluxdown add "https://example.com/file.zip"
```

## Cost and gotchas
Free locally without an account; FluxCloud optional. Install and activity statistics are on, can be disabled with `analytics_enabled`. Do not expose port 17800 before setting the key.

## What it is not
The README states it is not a telemetry-free application.
Old Flutter APKs do not update to the new Android version. Young project, with many open issues.

## Alternatives
No other repository named in the README.

## For you
Worth watching if you want an agent to download datasets or weights via MCP; the project's youth suggests waiting.
