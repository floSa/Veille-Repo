# LedgerHQ/ledger-live

> **Companion applications** for Ledger hardware wallets, on desktop, mobile and command line.

## The problem
A hardware wallet needs software to manage assets, update the firmware and sign.

## What it actually does
Contains Ledger Wallet Desktop (Electron), Mobile (React Native) and Wallet CLI, presented as agent-friendly.
Hosts more than 150 npm packages, including per-chain modules and the libraries for talking to the devices.
Organised into domains and features, with `libs` maintained but frozen.

## How it is wired
```mermaid
flowchart TD
  D["ledger-live-desktop"] --> F["features"]
  M["ledger-live-mobile"] --> F
  F --> Dom["domain"]
  Dom --> L["libs/ledger-live-common"]
  W["wallet-cli"] --> L
  L --> C["libs/coin-modules"]
  L --> J["libs/ledgerjs"]
```

## Trying it
```bash
mise install
pnpm i
```

## Cost and gotchas
Free code, but real use requires a Ledger device. Very heavy monorepo with pnpm, Nx and mise.

## What it is not
Not the device firmware. Several consumed packages live in neighbouring repositories. The Testflight nightlies are reserved for authorised users.

## Alternatives
None named in the README.

## For you
Skip for data: interesting only as an example of a monorepo equipped for agents.
