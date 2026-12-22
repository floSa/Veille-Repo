# Dev4Mod/WaEnhancer

> **Xposed module** that adds options to WhatsApp on rooted Android.

## The problem
WhatsApp offers few privacy, appearance and media settings.

## What it actually does
Modifies the app in memory without touching its package: hide read receipts and typing, keep deleted messages, download statuses, customise colours and themes, transcribe audio.

## How it is wired
```mermaid
flowchart TD
  A["libs.versions.toml"] --> B["app/build.gradle.kts"]
  C["build.gradle.kts"] --> B
  B --> D["app/src hooks"]
  B --> E["proguard-rules.pro"]
  F["crowdin.yml"] --> D
```

## Trying it
No documented command: APK taken from the Actions, then enabled in Vector or LSPosed.

## Cost and gotchas
Root and an Xposed framework are mandatory. Risk of account ban and breach of WhatsApp's terms. Some options keep messages the sender wanted to erase.

## What it is not
Not a WhatsApp client or an official product; the project calls itself educational and does not distribute a modified APK.

## Alternatives
None cited in the README.

## For you
Skip it: root, account risk and privacy issues, for no professional gain.
