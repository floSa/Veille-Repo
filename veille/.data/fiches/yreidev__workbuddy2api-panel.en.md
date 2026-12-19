# yreidev/workbuddy2api-panel

> Self-hosted gateway that exposes Tencent WorkBuddy accounts as an OpenAI-compatible API, with an admin panel.

## The problem
WorkBuddy accounts cannot be used directly with Claude Code, Codex or the OpenAI SDKs, and managing several accounts is manual.

## What it actually does
Groups several accounts into a pool with selection, cooldown and failover. Exposes `/v1/chat/completions`, `/v1/messages` (Claude Code) and `/v1/responses` (Codex) with model routing. Manages a proxy per account, limited client keys, and automatically performs the daily check-in and points tasks. Requests imitate the official client.

## How it is wired
```mermaid
flowchart LR
    A["Client : SDK, Claude Code, Codex"] --> B["Passerelle WorkBuddy2API"]
    B --> C["Pool de comptes"]
    B --> D["Tâches planifiées"]
    B --> E["Panneau web"]
    C --> F["WorkBuddy Chine"]
    C --> G["WorkBuddy international"]
```

## Trying it
```bash
mkdir -p workbuddy2api/auths workbuddy2api/data && cd workbuddy2api
docker run -d --name workbuddy2api --restart unless-stopped \
  --user "$(id -u):$(id -g)" -p 7863:7863 -e TZ=Asia/Shanghai \
  -v "$PWD/auths:/app/auths" -v "$PWD/data:/app/data" \
  ghcr.io/yreidev/workbuddy2api-panel:latest
```

## Cost and gotchas
You need WorkBuddy accounts. Tokens are stored in plain text in `auths/`. The upstream interfaces are non-public: risk of account blocking or breakage at any time. The README is in Chinese. The license is AGPL with attribution clauses.

## What it is not
Not an official service nor a resale tool: reselling access or opening accounts in bulk is forbidden by the project and the platform's terms. It bypasses the official client's identification.

## Alternatives
The upstream repository linguo2625469/workbuddy2api-panel (discontinued on 2026-10-21) and new-api, cited in the credits.

## For you
Ignore: depends on third-party accounts in a gray area of the terms of use, with no lasting value for a data, AI or MLOps profile.
