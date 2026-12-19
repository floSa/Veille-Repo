# n8n-io/nod

> Local personal agent that carries out tasks on real websites, with your approval before acting.

## The problem
Chasing invoices, preparing calls or cancelling trials on real sites is repetitive, and an autonomous agent without safeguards is risky.

## What it actually does
A local server (Pi runtime) drives a containerized Chromium and a Linux workspace, with visible and editable memory, a vault for passwords and scheduling. The server checks each action against your rules before execution; the rest waits for your approval. The model is your choice (OpenAI, Anthropic, Gemini, Ollama, etc.).

## How it is wired
```mermaid
flowchart TD
  WEB["src/web interface React"] --> SRV["src/server comptes et accès"]
  SRV --> PRV["src/providers intégrations"]
  SRV --> RUN["src/runtime exécution navigateur"]
  SHR["src/shared types communs"] --> SRV
  DSK["desktop/main application bureau"] --> SRV
  EV["evals/src évaluations"] --> RUN
```

## Trying it
```bash
git clone https://github.com/n8n-io/nod.git
cd nod
corepack enable
pnpm start
```

## Cost and gotchas
Model billed directly by your provider (or a ChatGPT Plus/Pro subscription), with a monthly cap displayed. From source: Node.js 24.21+, pnpm and Docker. App connections go through a service hosted by n8n and usage data is shared by default (can be disabled).

## What it is not
Not n8n's AI assistant. The security check relies on a model's judgement: Claude Haiku 5.5 let through 8 dangerous actions out of 240 decisions (README figures). Schedules do not run with the computer closed.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a good example of an agent with server-side policy, but still a research preview, with telemetry on by default.
