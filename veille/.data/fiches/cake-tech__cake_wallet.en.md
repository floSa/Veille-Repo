# cake-tech/cake_wallet

> **Crypto wallet**, non-custodial and multi-currency, for individuals on mobile and desktop.

## The problem
Entrusting your keys to a platform means losing control of your funds. Otherwise, managing Monero, Bitcoin and other chains requires several applications.

## What it actually does
Flutter application for Android, iOS, macOS and Linux, with Monero, Bitcoin, Ethereum, Litecoin, Solana, Tron and others. It integrates exchange, buying and selling, node selection and Tor connections. Each chain is a Dart package implementing the common contracts of `cw_core`. Exchange and payment providers are plugged in through adapters.

## How it is wired
```mermaid
flowchart TD
  A["main.dart"] --> B["di.dart"]
  B --> C["view_model"]
  C --> D["app_store.dart"]
  C --> E["wallet_creation_service.dart"]
  E --> F["wallet_base.dart"]
  G["cw_monero et cw_bitcoin"] --> F
  G --> H["proxy_wrapper.dart"]
```

## Trying it
No command in the README: binaries are on the app stores and GitHub releases, building is described in `docs/builds/`.

## Cost and gotchas
The application is free, but exchanges and purchases go through third parties with their own fees. Building requires native libraries (Monero, Zcash, Decred) built by scripts.

## What it is not
Neither a custody service nor a library to embed elsewhere. Losing your keys means losing your funds. Privacy also depends on the chosen nodes and providers.

## Alternatives
None cited in the README.

## For you
Skip: it is a consumer wallet, with nothing to offer data or MLOps work.
