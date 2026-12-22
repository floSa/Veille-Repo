# altstoreio/AltStore

> iOS **alternative store** for installing ipa files with your own Apple ID.

## The problem
Installing an app outside the App Store on a non-jailbroken iPhone is complicated.
Apps signed this way expire.

## What it actually does
The iOS app sends the ipa files to AltServer, on a computer, which re-signs them with your personal certificate and installs them over WiFi.
It periodically refreshes apps in the background.
The data model is shared with the widgets.

## How it is wired
```mermaid
flowchart TD
  AS["AltStore/"] --> OPS["AltStore/Operations"]
  OPS --> SH["Shared/Server Protocol"]
  SH --> SRV["AltServer/"]
  AS --> CORE["AltStoreCore/Model"]
  WID["AltWidget/"] --> CORE
```

## Trying it
```bash
git clone https://github.com/rileytestut/AltStore.git
cd AltStore
git submodule update --init --recursive
```

## Cost and gotchas
Build: Xcode 15 and Swift 5.9. Apple ID required and AltServer on the same WiFi network.

## What it is not
Not an iPhone jailbreak.
Does not work without a computer running AltServer.

## Alternatives
None named in the README.

## For you
Skip: iOS app distribution, outside the data and MLOps scope.
