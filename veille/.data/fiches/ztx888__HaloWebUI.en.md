# ztx888/HaloWebUI

> **Self-hosted chat interface**, derived from Open WebUI, bringing together several model providers.

## The problem
Using Claude, Gemini, Grok, OpenAI and local models means multiplying interfaces.
Keys and history get scattered.

## What it actually does
A FastAPI backend and a Svelte frontend connect these providers, with native calls for Claude and Gemini.
It adds a messaging gateway, RAG and stdio MCP servers.
Two images exist, full or `slim`.

## How it is wired
```mermaid
flowchart TD
  UI["src/routes"] --> LIB["src/lib"]
  LIB --> BE["backend/open_webui"]
  BE --> CFG["config.py"]
  DOCK["Dockerfile"] --> BE
  COMP["docker-compose.yaml"] --> DOCK
  K8S["kubernetes/"] --> DOCK
```

## Trying it
```bash
docker compose up -d
docker compose -f docker-compose.yaml -f docker-compose.slim.yaml up -d
```
Then open `http://localhost:3000`.

## Cost and gotchas
Model calls are billed by their providers. Set `WEBUI_SECRET_KEY`, mount the data volume; the first to sign up becomes administrator.

## What it is not
Not an inference engine. The README feature list is still to be written and the tracking of Open WebUI versions is not documented.

## Alternatives
- Open WebUI: the original base, to prefer if you want to follow the upstream project.

## For you
Worth watching if you want a single interface with MCP, but a fork carried by one person argues for preferring Open WebUI for now.
