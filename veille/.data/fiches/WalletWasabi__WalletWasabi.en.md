# WalletWasabi/WalletWasabi

> Non-custodial **desktop Bitcoin wallet**, focused on transaction privacy.

## The problem
The Bitcoin chain is public: payments are easy to cross-reference.
Entrusting your keys to a third party adds a risk.

## What it actually does
A C# application with an Avalonia interface.
The `WalletWasabi` library handles the blockchain, Tor and the WabiSabi coinjoin protocol.
`WalletWasabi.Coordinator` orchestrates the coinjoin rounds.
A headless daemon also exists.

## How it is wired
```mermaid
flowchart TD
  D["Fluent.Desktop"] --> F["WalletWasabi.Fluent"]
  F --> C["WalletWasabi.Client"]
  DA["WalletWasabi.Daemon"] --> C
  C --> K["WalletWasabi"]
  K --> W["WabiSabi"]
  O["Coordinator"] --> W
```

## Trying it
```bash
git clone --depth=1 --single-branch --branch=master https://github.com/WalletWasabi/WalletWasabi.git
cd WalletWasabi/WalletWasabi.Fluent.Desktop
dotnet build
```

## Cost and gotchas
Building requires the .NET 10 SDK, whose telemetry is disabled through an environment variable.
Network and coinjoin fees are to be expected; their amount is not documented here.

## What it is not
It is not guaranteed anonymity nor a mobile wallet.
Losing the keys is irreversible in a non-custodial wallet.

## Alternatives
None named in the README.

## For you
Skip: a personal finance tool, unrelated to data or MLOps.
