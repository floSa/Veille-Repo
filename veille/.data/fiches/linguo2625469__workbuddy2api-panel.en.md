# linguo2625469/workbuddy2api-panel

> Multi-account gateway that exposes Tencent CodeBuddy accounts as an OpenAI-compatible API, with a web panel.

## The problem
CodeBuddy offers no open OpenAI-style API, and managing several accounts by hand (login, daily check-in, quotas) is tedious.

## What it actually does
A Go server that forwards `/v1/chat/completions` to CodeBuddy by rotating over a pool of accounts: token refresh, cooldown and circuit breaker on errors, sticky session, check-in and scheduled tasks, admin panel. It rewrites the system prompt and strips fingerprints from requests to avoid upstream blocks.

## How it is wired
```mermaid
flowchart LR
  CL["Client OpenAI"] --> H["HTTP Handler :7863"]
  H --> P["Pool de comptes"]
  H --> S["Session collante"]
  T["Planificateur"] --> P
  P --> AUTH[("auths/*.json")]
  P --> U["Client amont"]
  U --> CB["CodeBuddy (copilot.tencent.com)"]
```

## Trying it
```bash
mkdir -p auths data && cp config.example.json config.json
docker run -d --name workbuddy2api -p 7863:7863 -e TZ=Asia/Shanghai \
  -v ./auths:/app/auths -v ./data:/app/data -v ./config.json:/app/config.json \
  ghcr.io/linguo2625469/workbuddy2api-panel:latest
curl -s http://localhost:7863/healthz
```

## Cost and gotchas
Project declared discontinued since 2026-10-21: no more updates or follow-up. Tokens are stored in plain text in `auths/`. Risk of accounts being blocked by the upstream, at your own expense. The author states the code is partly written with AI agents.

## What it is not
Not an official product and not meant for resale: the README forbids bulk accounts and sold access. The README is in Chinese.

## Alternatives
No alternative named in the README; the upstream repository Sliverkiss/workbuddy2api has been deleted.

## For you
Ignore: abandoned project, fragile against upstream restrictions and risky for your accounts, of no interest for a data, AI or MLOps profile.
