# mubashardev/WaEnhancer

> **LSPosed module** that customises WhatsApp on rooted Android: privacy, media, statuses, interface.

## The problem
WhatsApp offers few settings for read receipts, statuses, media and the interface.
Changing them requires intervening in the app, on a rooted device.

## What it actually does
Hides read receipts and the typing indicator, keeps deleted messages and bypasses view once.
Downloads statuses, sends uncompressed media and extends status duration.
The code presents preference fragments fed by `pref_*.xml` files, opened by `MainActivity`.
This repository is the V1 branch, under maintenance; active development has moved to WaEnhancerX (V2).

## How it is wired
```mermaid
flowchart TD
  A["app/build.gradle.kts"] --> D["MainActivity.kt"]
  D --> I["res/navigation/nav_graph.xml"]
  I --> F["PrivacyPrefFragment.kt"]
  I --> G["MediaPrefFragment.kt"]
  F --> H["BasePrefFragment.kt"]
  G --> H
  F --> J["res/xml/pref_privacy.xml"]
```

## Trying it
```bash
./gradlew assembleDebug
```

## Cost and gotchas
Android 9 minimum, root (Magisk, KernelSU or APatch) and LSPosed enabled. V1 announces more than 500 MB of memory overhead.
It only supports old versions of WhatsApp.

## What it is not
Not an official app or a replacement client.
Bypassing view once and deletion affects the privacy of correspondents; the README does not address the risk of account bans.

## Alternatives
- WaEnhancerX (V2): version maintained by the author, announced as lighter and compatible with recent WhatsApp releases.

## For you
Skip it: tweaking a rooted mobile app, with no link to data or MLOps, and a version already superseded.
