# WalletConnect/WalletConnectSwiftV2

> **Deprecated Swift SDK linking wallets and decentralised applications through WalletConnect.**

## The problem
Connecting a mobile wallet to a decentralised application requires a session protocol and a relay.

## What it actually does
Manages sessions (Sign) on top of a WebSocket relay, with a modal interface and notifications. Example applications illustrate both sides. The README now contains only a deprecation notice.

## How it is wired
```mermaid
flowchart TD
  WA["Example/WalletApp"] --> SG["Sources/WalletConnectSign"]
  MO["Sources/WalletConnectModal"] --> SG
  SG --> RL["Sources/WalletConnectRelay"]
  SG --> UT["Sources/WalletConnectUtils"]
  NT["Sources/WalletConnectNotify"] --> RL
  RL --> UT
```

## Trying it
No command documented in the README.

## Cost and gotchas
End of life announced for 17 February 2025. Migration guide on docs.reown.com.

## What it is not
It is no longer an SDK to adopt: WalletConnect Inc became Reown and the packages have moved.

## Alternatives
The Reown equivalents, indicated by the migration guide; no repository is named.

## For you
Skip: archived repository, and mobile crypto is far from your profile.
