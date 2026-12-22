# RobiMez/sma

> **Anonymous messaging web app** in SvelteKit and MongoDB, with a live instance.

## The problem
Otherwise, receiving anonymous messages means handing your data to a closed service.

## What it actually does
Sending and receiving anonymous messages, with a profanity filter that can be turned on. SvelteKit pages call an API, a controller saves through MongoDB schemas. nginx and systemd files are used for deployment.

## How it is wired
```mermaid
flowchart TD
  RT["src/routes"] --> LIB["src/lib/api.ts"]
  LIB --> CT["message.controller.ts"]
  SJ["server.js"] --> CT
  CT --> MD["src/models"]
  NG["nginx-sma.conf"] --> SJ
  TE["tests/test.ts"] --> RT
```

## Trying it
```bash
git clone https://github.com/RobiMez/sma.git
cd sma
pnpm i
pnpm dev
```
First create `.env` with `SECRET_MONGO_URI`; the application listens on `localhost:5340`.

## Cost and gotchas
A MongoDB database is required. Moderation is limited to the advertised filter; opening it to the public exposes you to abuse.

## What it is not
It is not an encrypted messenger: no end-to-end encryption is documented, and the technical anonymity is not detailed.

## Alternatives
No alternative named in the README.

## For you
Skip: a small web project with no data or AI component, useful at most as a SvelteKit example.
