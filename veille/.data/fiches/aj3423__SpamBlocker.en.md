# aj3423/SpamBlocker

> Unwanted **call and SMS blocker** for Android 10 and above.

## The problem
Cold calls and bursts of SMS interrupt constantly, and the built-in filters offer few settings.

## What it actually does
Acts as a caller ID app and takes over SMS notifications. Combines contacts, regular expressions, STIR/SHAKEN attestation, downloadable spam databases, schedules and API lookups, plus a locally trained SMS filter. Works without staying in the background.

## How it is wired
```mermaid
flowchart TD
  A["build.gradle.kts"] --> B["app/build.gradle.kts"]
  C["libs.versions.toml"] --> A
  B --> D["app/src"]
  B --> E["proguard-rules.pro"]
  F["metadata/en-US"] --> D
```

## Trying it
```bash
apksigner verify --print-certs SpamBlocker.apk
```
Installation is done from the APK; no other documented command.

## Cost and gotchas
Free. You need to disable the SMS app's notifications to avoid duplicates. The permissions are optional but numerous, and the online features expose your IP and the reported number.

## What it is not
Not a messaging app: it neither sends nor displays the full history. No RCS and no Android 9 or earlier. Unofficial copies circulate on the Play Store.

## Alternatives
None cited in the README.

## For you
Skip: a phone utility, whose "local AI" filter is not described well enough to serve as a technical example.
