# misakano7545/workbuddy2api-panel

> Self-hosted gateway that exposes Tencent CodeBuddy accounts as an OpenAI-compatible API.

## The problem
CodeBuddy offers no open API in the OpenAI format; using several accounts means managing them by hand.

## What it actually does
Reverse proxy with `/v1/chat/completions`, `/v1/responses` and `/v1/messages` routes, an account pool, failover, circuit breakers, session affinity, a web console, images, videos and an MCP endpoint. It also automates growth tasks to earn credits, with imitated client fingerprints.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Client OpenAI / Anthropic"] --> B["Passerelle Go"]
  B --> C["Pool de comptes + proxys"]
  C --> D["CodeBuddy (copilot.tencent.com)"]
  B --> E["Panel web"]
  B --> F["POST /mcp"]
```

## Trying it
```bash
curl -s http://127.0.0.1:7863/v1/images/generations \
  -H "Authorization: Bearer $WB2API_KEY" -H 'Content-Type: application/json' \
  -d '{"prompt":"一只戴礼帽的柴犬，像素风","size":"1024x1024"}'
```

## Cost and gotchas
Unofficial gateway: the risk of an account ban is yours, use restricted to your own accounts. The original source repository was deleted, the parent stopped maintenance, and the author warns of a possible shutdown. An AutoBot pipeline is under development. README provided is truncated.

## What it is not
Not an official Tencent service nor a quota resale offer. The fingerprint-simulation and automatic-credit features are high-risk with respect to the terms of use.

## Alternatives
Sliverkiss/workbuddy2api (deleted), linguo2625469/workbuddy2api-panel (discontinued) and HanawaBanana/workbuddy2api, cited in the README.

## For you
Ignore: it depends on unofficial access that can be cut at any time, with a chain of forks offering no guarantees, and a compliance risk for your account.
