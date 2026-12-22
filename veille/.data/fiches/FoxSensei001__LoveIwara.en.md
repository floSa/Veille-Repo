# FoxSensei001/LoveIwara

> Unofficial **Flutter client** for the Iwara video site, on mobile, desktop and Quest.

## The problem
The website is less comfortable than a native application, especially in a VR headset.

## What it actually does
Search, videos, galleries, forums, favourites and downloads.
libmpv player with panoramic views and a spatial environment on Meta Quest.
Translation of texts and tags, passcode lock, configuration backup.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> A["lib/app"]
  A --> DB["lib/db"]
  A --> U["lib/utils"]
  A --> I["lib/i18n"]
  A --> F["native/frame_interp"]
  M --> AND["android/app"]
  AND --> Q["android/questui"]
```

## Trying it
```bash
git clone https://github.com/FoxSensei001/LoveIwara.git
cd LoveIwara
flutter doctor
flutter pub get
flutter run --flavor standard
```

## Cost and gotchas
Adult content depending on the third-party site. Actual requirement: Flutter SDK. The author forbids any public promotion and advises against production use.

## What it is not
Not an official client and no hosted content. The Linux version is untested.

## Alternatives
- iwrqk/iwrqk: another Iwara client in Flutter.

## For you
Skip: a client for an adult site, nothing for data or AI.
