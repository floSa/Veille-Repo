# Ackites/Nrfr

> **Android app** that changes, without root, the country code seen for the SIM card.

## The problem
Some apps and carrier settings depend on the country read from the SIM.
With a foreign card, certain features are refused or misconfigured.

## What it actually does
The app modifies the carrier configuration through the Android `CarrierConfigLoader` API, with the rights provided by Shizuku.
The SIM card is not touched, both slots are handled and the change is reversible.
A desktop tool installs Shizuku and the app over ADB.

## How it is wired
```mermaid
flowchart TD
  F[nrfr-client/frontend] --> G[nrfr-client/app.go]
  G --> ADB[ADB]
  ADB --> APP[app : Nrfr]
  APP --> SH[Shizuku]
  SH --> C[CarrierConfigLoader]
```

## Trying it
To build the desktop tool and then the app:
```bash
cd nrfr-client
npm install
wails build
cd app
./gradlew assembleDebug
```

## Cost and gotchas
Free. Requires USB debugging and Shizuku, and can disrupt carrier services.
Some devices do not allow it. Last push in July 2025.

## What it is not
Not a VPN, nor a change of IP address.
Does not modify the SIM card and does not guarantee access to a restricted service, whose terms may forbid it.

## Alternatives
No alternative is named in the README.

## For you
Skip: a phone setting for regional restrictions, unrelated to data, AI or MLOps work.
