# GLEECBTC/gleec-wallet

> **Crypto wallet and decentralised exchange in Flutter, on web, desktop and mobile.**

## The problem
Holding and exchanging cryptocurrencies often goes through a centralised intermediary.

## What it actually does
Flutter application for web, Windows, macOS, Linux, Android and iOS.
The screens rely on state blocs that call the mm2 engine and services.
Local packages handle the interface and persistence.
The README is limited to an index of developer guides.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> V["lib/views"]
  V --> B["lib/bloc"]
  B --> MM["lib/mm2"]
  B --> SV["lib/services"]
  V --> UK["komodo_ui_kit"]
  B --> PL["komodo_persistence_layer"]
```

## Trying it
No command documented in the README; it points to separate guides.

## Cost and gotchas
Firebase configuration planned for development.
Holding crypto exposes you to losses; exchange fees are not documented here.

## What it is not
Not a reusable library: it is a complete application.
The README describes neither a security audit nor how the exchange works.

## Alternatives
No alternative repository named in the README.

## For you
Skip: decentralised finance and Flutter are outside your data and MLOps scope.
