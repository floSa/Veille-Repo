# LedgerHQ/ledger-secure-sdk

> **C SDK** for developing applications on Ledger hardware wallets.

## The problem
An embedded Ledger application has to talk to the BOLOS OS and its cryptographic functions.

## What it actually does
Libraries for cryptography, interface (NBGL, BAGL) and USB or Bluetooth transport.
The Makefiles compile per device; one `API_LEVEL_` branch per OS version.

## How it is wired
```mermaid
flowchart TD
  S["lib_standard_app"] --> C["lib_cxng"]
  S --> U["lib_stusb"]
  S --> B["lib_blewbxx"]
  F["app_features"] --> N["lib_nbgl"]
  M["Makefile.standard_app"] --> T["target script.ld"]
```

## Trying it
```bash
grep API_LEVEL Makefile.defines | head -n1
make doc-wallet
pip install pre-commit
```

## Cost and gotchas
The SDK version must match the device's OS. Ledger's Docker image is the recommended route.

## What it is not
Not a computer-side or web-side integration SDK.

## Alternatives
Not documented.

## For you
Skip: embedded development for crypto assets, unrelated to data or AI.
