# yc-software/qm

> Multi-user agent platform for Slack and the web, self-hosted with your own model keys.

## The problem
Vendor-hosted agents run on the vendor's side; a team wants always-on agents in its own cloud, isolated per person and channel.

## What it actually does
A headless TypeScript core (Node, Fastify) stores sessions, memory and the queue in Postgres. The agent loop builds on Pi, with a sandbox isolated per scope to run commands. Slack and web surfaces, crons, webhooks, internal apps published by the agents, shared skills, MCP connectors. Security postures Strict, Auto or Dangerous.

## How it is wired
```mermaid
flowchart LR
  DB[("Postgres")] <--> API["API, identité, politique, planificateur"]
  API <--> LOOP["Boucle d'agent Pi"]
  LOOP <--> SBX["Bac à sable par périmètre"]
  API --> WEB["Interface web Lit"]
  API --> SLK["Plugin Slack"]
```

## Trying it
```bash
npm exec --yes --package=@yc-software/qm@latest -- qm init . --org acme --target docker
npm install
npm exec qm -- check
npm exec qm -- setup
npm exec qm -- up
npm exec qm -- admin-login
```

## Cost and gotchas
Node 24.22.1 or later, Docker, a provider key (Anthropic by default, OpenAI or OpenRouter), or a local model via Ollama. Model providers receive the prompts. Over 1,400 open issues.

## What it is not
The README says so: early, experimental software; the isolation is not a formal guarantee nor a hardened public multi-tenant boundary. Not a personal agent.

## Alternatives
No alternative named in the README (it compares itself to vendor-hosted agents).

## For you
Worth watching: relevant for a self-hosted team agent deployment, but young and experimental; test with a local model before putting any data in it.
