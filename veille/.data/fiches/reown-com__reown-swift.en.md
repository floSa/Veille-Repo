# reown-com/reown-swift

> **Swift SDK** WalletKit and AppKit for connecting iOS applications to crypto wallets.

## The problem
Implementing the WalletConnect v2 protocol yourself on iOS is complex.

## What it actually does
AppKit handles the connection interface, then requests go through WalletConnectSign and WalletConnectRelay.
Example applications, unit tests and Maestro scenarios come with the code.

## How it is wired
```mermaid
flowchart TD
  PKG["Package.swift"] --> SIGN["WalletConnectSign"]
  KIT["ReownAppKit"] --> SIGN
  KIT --> KUI["ReownAppKitUI"]
  SIGN --> RELAY["WalletConnectRelay"]
  WAL["Example/WalletApp"] --> KIT
  DAPP["Example/DApp"] --> KIT
```

## Trying it
Add the dependency via Swift Package Manager or CocoaPods (`pod 'reown-swift'`), then open `Example/ExampleApp.xcodeproj`.

## Cost and gotchas
A PROJECT_ID obtained from the WalletConnect dashboard is required. Xcode, hence a Mac. The cost of the service is not documented.

## What it is not
It is not a complete wallet.
The connection depends on the WalletConnect relay; the license is not identified.

## Alternatives
No alternative named in the README.

## For you
Skip: mobile Web3 SDK, unrelated to data or MLOps.
