# noellegazelle6/kail_location

> **Android app** for simulating location and routes, intended for developers who test.

## The problem
Testing a location-based app forces you to actually move around.
Route or step-cadence scenarios are hard to replay identically.

## What it actually does
Builds and replays itineraries, simulates a fixed position or navigation.
Simulates step-cadence data and NFC.
The Compose application (MVVM) relies on the NewBlackbox virtualization engine and an Xposed module.
The documentation is mostly in Chinese, with an English README.

## How it is wired
```mermaid
flowchart TD
  gradle["settings.gradle.kts"] --> app["app/src (UI Compose)"]
  gradle --> bcore["NewBlackbox/Bcore"]
  gradle --> xp["KailLocationXposed/app"]
  app --> libs["app/libs (BaiduLBS_Android.jar)"]
  app --> bcore
  bcore --> refl["NewBlackbox/black-reflection"]
  xp --> app
```

## Trying it
No documented command. The README points to downloading the app.

## Cost and gotchas
Free. Mapping goes through Baidu, for which an API key must be requested. System permissions have to be granted.
The README forbids reverse engineering and repackaging, to be checked against the GPL-3.0 license.

## What it is not
It is not a tool for cheating on time clocking, running apps or delivery apps: the README forbids it.
It is not an automated testing library.

## Alternatives
- ZCShou/GoGoGo: cited as a reference for location simulation.
- Lerist/FakeLocation: another mock-location reference.
- ella8192/Portal: another project cited as a reference.

## For you
Skip: location-based mobile testing, far from data, AI or MLOps work, and exposed to abusive uses.
