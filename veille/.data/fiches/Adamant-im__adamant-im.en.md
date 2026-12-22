# Adamant-im/adamant-im

> **A decentralised messenger with a crypto wallet, for privacy-conscious users.**

## The problem
Common messengers require a phone number and depend on a single provider that can be blocked.

## What it actually does
Web, Tor, Android and desktop client of an encrypted messenger on the ADAMANT blockchain.
Integrates ADM, BTC, ETH and other wallets, with transfers inside the chat.
Works with several nodes and can be self-hosted.

## How it is wired
```mermaid
flowchart TD
  main["src/main.ts"] --> views["src/views"]
  views --> comps["src/components"]
  comps --> hooks["src/hooks"]
  hooks --> store["src/store"]
  store --> lib["src/lib - protocole"]
  vite["vite-config"] --> main
```

## Trying it
No shell command documented in the excerpt: publishing possible through the GitHub Pages workflow or with the `deploy/nginx` files.

## Cost and gotchas
Free. The secret phrase cannot be recovered: losing it means losing the account and the funds.

## What it is not
It is not a wallet with recovery or a messenger with account support. The repository only contains the client, not the blockchain.

## Alternatives
No alternative named in the README.

## For you
Skip it, as it is a crypto messenger unrelated to data or AI.
