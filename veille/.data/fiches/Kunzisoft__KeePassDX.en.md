# Kunzisoft/KeePassDX

> **Local password and passkey manager for Android, compatible with KeePass databases.**

## The problem
Remembering a different password for each service is impractical without an encrypted vault.

## What it actually does
Reads and writes encrypted `.kdb` and `.kdbx` databases (AES, Twofish, ChaCha20, Argon2).
Handles passkeys, OTP codes, autofill, a dedicated keyboard and biometric unlocking.
Stays compatible with KeePass, KeePassXC and KeeWeb.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> DB["database/src"]
  DB --> CR["crypto/src"]
  APP --> ICO["icon-pack"]
  APP --> SCH["app/schemas"]
  GR["libs.versions.toml"] --> APP
```

## Trying it
```shell
apksigner --version
apksigner verify --verbose --print-certs -min-sdk-version 24 KeePassDX-*.apk
```

## Cost and gotchas
Free under GPL-3.0; the paid Pro version only adds styles.
F-Droid is the route recommended by the project.

## What it is not
Not a cloud-synchronised service: the database is a file you manage and back up yourself.

## Alternatives
KeePassXC: for the desktop.
KeeWeb: compatible web version.

## For you
Useful personally to protect your keys and passwords on Android; it is not a secrets manager for pipelines.
