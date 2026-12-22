# mytonwallet-org/mytonwallet

> **Self-custodial multichain crypto wallet**, on web, mobile, desktop and Telegram.

## The problem
Managing assets across several chains forces you to juggle applications.

## What it actually does
Sending, receiving, swaps and staking on eleven blockchains, with Ledger support.
A natural-language agent prepares the actions, which the user confirms.
The web core is packaged for Electron, iOS and Android.

## How it is wired
```mermaid
flowchart TD
  VITE["vite.config.ts"] --> COMP["src/components"]
  COMP --> GLO["src/global"]
  GLO --> API["src/api"]
  API --> UT["src/util"]
  DEP["deploy"] --> IOS["mobile/ios"]
  DEP --> ANDR["mobile/android"]
```

## Trying it
```bash
cp .env.example .env
npm ci
npm run dev
```

## Cost and gotchas
Chain fees and on-ramp provider fees apply. A lost key cannot be recovered through the publisher.
Some agent scripts assume a neighbouring `agent` repository.

## What it is not
It is not a custodial service.
The user and security figures are the publisher's own claims.

## Alternatives
None named in the README.

## For you
Skip it, since it is a crypto wallet, outside the data and AI field.
