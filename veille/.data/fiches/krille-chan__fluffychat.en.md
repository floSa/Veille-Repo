# krille-chan/fluffychat

> **Open source Matrix messenger in Flutter, simple, for mobile, desktop and web.**

## The problem
Proprietary messengers lock in conversations and Matrix clients often look austere.

## What it actually does
Messages, files, voice notes, video calls via Matrix RTC and location sharing.
End-to-end encryption with backup and emoji verification.
Spaces, public rooms, moderation, MDM configuration.

## How it is wired
```mermaid
flowchart TD
  P["lib/pages"] --> C["lib/config"]
  W["lib/widgets"] --> U["lib/utils"]
  C --> U
  U --> M["matrix_sdk_extensions"]
  M --> S["Serveur Matrix"]
  W --> L["assets/l10n"]
```

## Trying it
```bash
git clone https://github.com/krille-chan/fluffychat.git
cd fluffychat
flutter run
```

## Cost and gotchas
Building requires Flutter and Rust; you need an account on a Matrix server.
Integration tests require Docker.

## What it is not
Not a Matrix server. The AGPL license requires publishing the changes of a version offered as a service.

## Alternatives
No alternative named in the README.

## For you
Worth watching if your team wants a self-hosted messenger, with no direct value for data work.
