# dfinity/ic-docutrack

> **Demonstrator of encrypted document sharing** on the Internet Computer, for dapp developers.

## The problem
Asking a third party for a sensitive document often forces account creation or key exchange.

## What it actually does
Lets you upload, share, revoke or expire access to documents.
A link is enough for a third party without an account to drop a file.
The browser encrypts; a Rust canister stores the files.

## How it is wired
```mermaid
flowchart TD
  ROUTES["routes Svelte"] --> SERV["lib/services"]
  SERV --> CRYPTO["lib/crypto.js"]
  SERV --> DECL["declarations"]
  DECL --> DID["service.did"]
  DID --> API["backend/src/api"]
  API --> MEM["src/memory.rs"]
```

## Trying it
```bash
dfx start --clean
npm install -g pnpm
pnpm install
dfx deploy
dfx deps pull
dfx deps deploy
```

## Cost and gotchas
dfx and Node required. Keys live in localStorage: clearing the browser loses them, and another browser can read nothing.

## What it is not
It is not ready for sensitive data: the README explicitly advises against it.
There is no key rotation.

## Alternatives
No alternative named in the README.

## For you
Skip it: a blockchain proof of concept, with key management too weak for real data.
