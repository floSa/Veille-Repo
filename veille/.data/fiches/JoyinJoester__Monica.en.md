# JoyinJoester/Monica

> **A local Android password vault, compatible with Bitwarden and KeePass.**

## The problem
Juggling Bitwarden, KeePass and a one-time code app is tedious.

## What it actually does
Stores logins, cards, notes and attachments encrypted locally.
Reads and writes `.kdbx` files, syncs with Bitwarden.
Generates TOTPs and autofills.
Optional backup over WebDAV.

## How it is wired
```mermaid
flowchart TD
  A["app"] --> K["kotpass"]
  A --> M["mdbx-engine"]
  A --> L["rust-lan-sync"]
  M --> S["mdbx/docs"]
  G["CLIENT_INTEGRATION_GUIDE.md"] --> S
  C["docs/storage"] --> S
```

## Trying it
No documented commands. APK from the Releases, Android 8.0+.

## Cost and gotchas
Free. Passkeys are impossible on some Xiaomi HyperOS devices.
The MDBX format is still being developed.

## What it is not
It is not a hosted service, and the README does not mention any security audit having been performed.

## Alternatives
- Keyguard: cited as an interface reference for an Android manager.
- Bitwarden: a vault ecosystem with sync.

## For you
Only worth watching: entrusting secrets to an individual project with no announced audit is worth waiting on.
