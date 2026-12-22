# zapstore/zapstore

> **Open Android app store**, fed by Nostr relays, for developers and communities.

## The problem
Android distribution goes through centralized stores that filter publications.
Verifying a publisher's identity and the trustworthiness of an APK remains difficult outside those stores.

## What it actually does
This repository is the Kotlin / Jetpack Compose rewrite of the Zapstore client.
Catalog, releases and publisher profiles sync from Nostr relays through the `iolite` module, stored in SQLite.
APKs are downloaded, verified then installed, with networking able to go through Tor.

## How it is wired
```mermaid
flowchart TD
  MAIN["MainActivity.kt"] --> SCR["screens/HomeScreen.kt"]
  CAT["catalog/CatalogSync.kt"] --> POOL["RelayPool.kt"]
  SCR --> STO["IoliteStore.kt"]
  POOL --> TOR["EmbeddedArtiEngine.kt"]
  SCR --> INS["install/Installer.kt"]
  INS --> VER["apk/ApkVerifier.kt"]
```

## Trying it
```bash
make build
make run
./gradlew test
```

## Cost and gotchas
JDK 21, Android SDK API 37 and an arm64-v8a device.
The production APK still comes from the old Flutter client; this code is in beta.

## What it is not
It is not yet the version distributed to users.
No declared license: reuse of the code is not allowed by default.

## Alternatives
No alternative named in the README.

## For you
Skip it: mobile app distribution, without a license and outside your data scope.
