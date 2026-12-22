# shihabal3amri/DiPlay

> Uncertified **CarPlay app** for Android head units in BYD cars.

## The problem
Some Android-based BYD head units don't offer CarPlay.

## What it actually does
Wired or wireless CarPlay, installed on the car, with navigation on the head-up display for some firmwares.
Display settings and local export of diagnostics.
The APK embeds an experimental accessory identity recovered from a public firmware.

## How it is wired
```mermaid
flowchart TD
  MOB["mobile/"] --> COM["common/src"]
  AUTO["automotive/"] --> COM
  COM --> SHA["shared/src"]
  SAMP["samples/maphost"] --> SHA
  SCR["scripts/"] --> SITE["site/"]
  DOC["docs/"] --> SITE
```

## Trying it
No command documented: install the APK on the car.

## Cost and gotchas
Android 7.0 or later. Unofficial MFi identity and extractable private key: future acceptance by iOS not guaranteed, open legal question.

## What it is not
Not a product certified by Apple or affiliated with BYD.
Other brands are not supported; this is a public pre-release.

## Alternatives
None named as an alternative in the README.

## For you
Skip: an automotive niche, with a bypass of Apple authentication that rules out any professional use.
