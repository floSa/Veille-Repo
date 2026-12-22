# D4vidDf/HyperBridge

> **Android app** turning notifications into HyperOS islands on Xiaomi phones.

## The problem
HyperOS's island display around the camera is not used by many third-party apps.

## What it actually does
A service reads notifications, filters them then hands them to a translator according to their type: call, media, navigation, download. It offers themes, widgets and per-app settings, with word blocking.

## How it is wired
```mermaid
flowchart TD
  reader["NotificationReaderService.kt"] --> policy["NotificationCandidatePolicy.kt"]
  policy --> registry["TranslatorRegistry.kt"]
  registry --> theme["ThemeRepository.kt"]
  reader --> db["AppDatabase.kt"]
  ui["ThemeCreatorScreen.kt"] --> theme
```

## Trying it
No command: install from Google Play or the APK in the releases.

## Cost and gotchas
Notification access, auto-start and lifting of battery restrictions are required. The app therefore sees the content of every notification.

## What it is not
Not useful outside Xiaomi, POCO or Redmi devices running HyperOS.

## Alternatives
None named in the README.

## For you
Skip it: phone customisation, unrelated to data.
