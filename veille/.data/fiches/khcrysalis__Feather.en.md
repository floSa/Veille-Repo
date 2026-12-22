# khcrysalis/Feather

> **Signing and installing iOS applications** outside the App Store, with a developer certificate.

## The problem
Installing an IPA outside the store requires signing it, often from a computer.

## What it actually does
Reads AltStore repositories, downloads, signs on the device with zsign, adjusts the application, injects `.deb` and `.dylib` files, then installs through a local server.

## How it is wired
```mermaid
flowchart TD
  S["SourcesView.swift"] --> DM["DownloadManager.swift"]
  DM --> ST["Storage.swift"]
  L["LibraryView.swift"] --> SV["SigningView.swift"]
  SV --> SH["SigningHandler.swift"]
  SH --> Z["ZsignHandler.swift"]
  SH --> I["ServerInstaller.swift"]
```

## Trying it
No documented command: download the `.ipa` from the releases.

## Cost and gotchas
A developer certificate is required. Modified applications or ones of doubtful origin may pose risks.

## What it is not
Not a jailbreak nor an official app store.

## Alternatives
No alternative named in the README.

## For you
Skip: distribution of personal iOS applications, unrelated to data or AI.
