# Xyphyn/photon

> SvelteKit web client for Lemmy and PieFed, to self-host.

## The problem
Lemmy's default interface is heavier and less comfortable.

## What it actually does
Multi-account interface with infinite scrolling, translated and customisable.
A single API client delegates to the Lemmy or PieFed adapter.
Capacitor wraps it for Android.

## How it is wired
```mermaid
flowchart TD
  RL["routes/+layout.svelte"] --> RP["page post"]
  RP --> FP["feature/post/Post.svelte"]
  FP --> CL["api/client.svelte.ts"]
  CL --> LA["lemmy/adapter.ts"]
  CL --> PA["piefed/adapter.ts"]
  CAP["capacitor.config.ts"] --> RL
```

## Trying it
```bash
docker run -p 8080:3000 ghcr.io/xyphyn/photon:latest
git clone https://github.com/xyphyn/photon && cd photon
bun install
ADAPTER=bun bun run build
```

## Cost and gotchas
You need an existing Lemmy or PieFed instance. If Bun causes trouble, a `-node` image exists.

## What it is not
It is not a federated server: only an interface.

## Alternatives
- lemmy-ui: the original interface, if you want to stay with the official one.

## For you
Skip it: a federated forum client, outside data and AI.
