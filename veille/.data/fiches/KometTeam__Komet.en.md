# KometTeam/Komet

> **Alternative free client for the MAX messaging service, on mobile and desktop.**

## The problem
The official MAX client is closed.

## What it actually does
Flutter application whose screens call services that talk to the MAX API.
Encryption relies on a Rust module.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> front["lib/frontend"]
  front --> core["lib/core"]
  core --> back["lib/backend/api.dart"]
  back --> models["lib/models"]
  core --> crypto["native/komet_crypto"]
```

## Trying it
```bash
flutter build linux --release
```

## Cost and gotchas
MAX account required; an unofficial client may be blocked by the service.
README in Russian and very short.

## What it is not
Neither an independent messaging service nor a product of the MAX publisher.

## Alternatives
No alternative repository named in the README.

## For you
Skip: client for a specific messaging service, of no interest for a data or MLOps profile.
