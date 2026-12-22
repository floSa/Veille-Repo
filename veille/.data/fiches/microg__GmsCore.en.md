# microg/GmsCore

> **Free reimplementation** of Google Play Services for Android without Google services.

## The problem
Some apps refuse to work without Play Services on de-Googled systems.

## What it actually does
It exposes the expected APIs and routes requests to dedicated services.
Authentication, location, Cast, FIDO and nearby notifications are present in the tree.

## How it is wired
```mermaid
flowchart TD
  APP["Application"] --> BASE["BaseService.java"]
  BASE --> REG["GmsService.java"]
  BASE --> CHK["PackageUtils.java"]
  APP --> LOC["GoogleLocationManagerService.kt"]
  APP --> FIDO["Fido2AppService.kt"]
  APP --> AUTH["FirebaseAuthService.kt"]
```

## Trying it
No documented command: the wiki contains downloads and instructions.

## Cost and gotchas
Free. Installation depends on the Android system used; details in the wiki.

## What it is not
Compatibility with all apps is not promised.
It is not a complete Android system.

## Alternatives
No alternative named in the README.

## For you
Ignore: an Android system topic, unrelated to data, AI or MLOps.
