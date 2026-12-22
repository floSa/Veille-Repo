# hxreborn/morphe-patches

> **Morphe patches modifying Android applications: dark themes, ads, tracking, settings.**

## The problem
Many applications impose ads and tracking and offer no black theme for AMOLED screens.

## What it actually does
Publishes 829 patches for about 250 applications, to apply with Morphe Manager.
Extensions provide the injected code.
The release produces the bundle and the browsable list.

## How it is wired
```mermaid
flowchart TD
  SHA["extensions/shared"] --> PRO["extensions/proton"]
  PRO --> PAT["patches/src"]
  SHA --> OUT["extensions/outlook"]
  OUT --> PAT
  PAT --> REL[".releaserc"]
  REL --> BUN["patches-bundle.json"]
```

## Trying it
```bash
./gradlew buildAndroid
```

## Cost and gotchas
Free. Building requires Java 21, the Android SDK and a GitHub `read:packages` token. Modifying an application may violate its terms and get the account banned.

## What it is not
It is not an APK repository. The author forbids pirating applications or paid subscriptions, and guarantees no compatibility.

## Alternatives
No alternative named as a replacement in the README.

## For you
Ignore, as this is Android customization with terms-of-use risks, with no data contribution.
