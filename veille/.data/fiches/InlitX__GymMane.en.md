# InlitX/GymMane

> **An offline Android strength training log**, without account or ads, for people who lift.

## The problem
Sports tracking apps often require an account and send data elsewhere. You want to log your sets without that.

## What it actually does
You tap muscles on a body map to get a workout, then enter sets, weights and rest. Strength curves, records, measurements and photos. More than 500 animated exercises. CSV export and ZIP backup, import from Hevy, Strong and others. A nutrition module is in beta.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> SCR["lib/screens"]
  SCR --> WID["lib/widgets"]
  SCR --> STA["lib/state"]
  STA --> SVC["lib/services"]
  SVC --> PKG["packages/sync"]
  PKG --> SRV["server/lib"]
```

## Trying it
No documented commands: install from F-Droid, IzzyOnDroid, OpenAPK, Obtainium or the GitHub releases (`arm64-v8a` APK by default).

## Cost and gotchas
Free. Android 7.0 minimum. The GPL-3.0 license imposes its conditions on any modified redistribution.

## What it is not
Not yet available on iOS, Wear OS or desktop. The app has no internet permission: no sync in this version, although the code contains an optional sync server. Nutrition has neither a scanner nor an online database.

## Alternatives
- openGym: an import source cited in the README.
- Hevy and Strong: apps cited as import sources.

## For you
Skip it for work: a personal app with nothing for data or MLOps, apart from a usable CSV export if you train.
