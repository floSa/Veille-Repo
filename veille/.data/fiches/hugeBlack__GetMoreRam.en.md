# hugeBlack/GetMoreRam

> **iOS application** that enables the increased memory limit on sideloaded apps.

## The problem
Enabling "Increased Memory Limit" on a sideloaded application normally requires Xcode.

## What it actually does
You sign in with the Apple account that signed the target app, refresh the App IDs page, choose the app and add the option.
You then have to reinstall the app from SideStore or AltStore. The app relies on StosSign.

## How it is wired
```mermaid
flowchart TD
  APP["GetMoreRamApp.swift"] --> CV["ContentView.swift"]
  CV --> SV["SettingsView.swift"]
  CV --> AV["AppIDView.swift"]
  SV --> LVM["LoginViewModel.swift"]
  AV --> AVM["AppIDViewModel.swift"]
  LVM --> KC["Keychain.swift"]
  AVM --> SA["SideStoreAccount.swift"]
```

## Trying it
No documented command: sideload the app, then follow the steps in its settings.

## Cost and gotchas
Free, but you enter your Apple credentials into a third-party app. The Anisette code is taken from SideStore.

## What it is not
Not a way to add memory to the device: it is a permission requested for an app.
With no declared license, reusing the code is not permitted by default.

## Alternatives
- Xcode: the official route the tool seeks to avoid.

## For you
Ignore: an iOS sideloading utility unrelated to data, and it asks for your Apple credentials.
