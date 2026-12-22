# WalletConnect/walletconnect-docs

> **Archived sources** of the WalletConnect documentation site, built with Docusaurus.

## The problem
Web3 app developers need per-platform guides to connect wallets.

## What it actually does
Contains the pages per product: AppKit, WalletKit, API and Cloud.
Tabbed components display the code per platform.
Old versions remain in `versioned_docs`.

## How it is wired
```mermaid
flowchart TD
  C["docusaurus.config.js"] --> S["sidebars.js"]
  S --> A["docs/appkit"]
  S --> W["docs/walletkit"]
  S --> P["docs/api"]
  C --> T["src/theme"]
  C --> V["vercel.json"]
```

## Trying it
```bash
pnpm install
pnpm start
```

## Cost and gotchas
Free, but the repository has been archived since 2024: the guides are probably out of date.

## What it is not
Not the WalletConnect SDK. Not to be taken as the current source of their documentation.

## Alternatives
None named in the README.

## For you
Skip: archived web3 documentation, of no data or AI interest.
