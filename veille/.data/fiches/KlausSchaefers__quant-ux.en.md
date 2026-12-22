# KlausSchaefers/quant-ux

> Self-hostable **prototyping and usability testing tool**, for interface designers.

## The problem
Drawing a mockup does not tell you whether users know how to use it.

## What it actually does
Edits mockups on a canvas, has them tested and produces usage data.
This repository contains the Vue front end and a small server that relays to the Java backend `qux-java`.
Optional AI features use an OpenAI token.

## How it is wired
```mermaid
flowchart TD
  M["src/main.js"] --> R["src/router.js"]
  R --> C["src/canvas"]
  C --> CO["src/core"]
  C --> TH["src/themes"]
  DC["docker-compose.yml"] --> SRV["server/start.js"]
  SRV --> BE["backend qux-java"]
```

## Trying it
```bash
npm install
npm run serve
docker compose up
```

## Cost and gotchas
MongoDB, an SMTP server and the Java backend are needed on top of the front end. Change the JWT secret.
`QUX_AI_TOKEN` is shared between all users and can get expensive: cap the budget.

## What it is not
This repository alone is not a complete service: without a backend, nothing is saved.
The licence is GPL-3.0.

## Alternatives
None named in the README.

## For you
Worth watching to test the usability of a data application before coding it.
