# lichess-org/mobile

> Official Lichess **mobile app**, rewritten in Flutter, for players and contributors.

## The problem
Playing chess on Lichess from a phone requires a dedicated mobile client.
The README presents this repository as the second iteration of that client.

## What it actually does
Flutter application for Android and iOS, with view, model, local database and network layers under `lib/src`.
Generated code (including translations) goes through `build_runner`.
Releases go to the Play Store and F-Droid.

## How it is wired
```mermaid
flowchart TB
  A1["lib/src/view"] --> B1["lib/src/app.dart"]
  A2["lib/src/widgets"] --> B1
  B1 --> C1["lib/src/db"]
  B1 --> C2["lib/src/network"]
  B1 --> D1["android"]
  B1 --> D2["ios"]
```

## Trying it
```bash
flutter pub get
dart run build_runner build
flutter run -d all
flutter test
```

## Cost and gotchas
Flutter must be installed, with the Android or iOS environments.
GPL-3.0 license: distributed derivative code must stay under the same license.

## What it is not
It is not the Lichess server nor a standalone chess engine.
The generated translation files are not edited by hand.

## Alternatives
None named in the README.

## For you
Skip it unless you want to study a real-size Flutter application: nothing here touches data or AI.
