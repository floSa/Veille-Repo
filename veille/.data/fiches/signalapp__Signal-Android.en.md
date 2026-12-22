# signalapp/Signal-Android

> Official Android **client** of the Signal encrypted messenger.

## The problem
Common messengers do not guarantee that encryption is always on.

## What it actually does
Messages, media, and HD voice or video calls over a data connection.
Registration, backup, device transfer and storage sync.
Local state in an encrypted database.

## How it is wired
```mermaid
flowchart TD
  M["MainActivity.kt"] --> R["Registration"]
  M --> C["SignalCallManager"]
  M --> N["MessageService.kt"]
  C --> N
  N --> S["Service Signal"]
  A["ArchiveService.kt"] --> DB["SignalDatabase.kt"]
```

## Trying it
No documented command: install from the Play Store or signal.org, beta through the sign-up link.

## Cost and gotchas
Free, AGPL-3.0. Check encryption regulations for your country.

## What it is not
Neither the server nor a messaging SDK.
The README details neither build nor architecture.

## Alternatives
None named in the README.

## For you
Useful as an application; the code is only of interest for studying a real encrypted client.
