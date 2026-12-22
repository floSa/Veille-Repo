# chenxiaolong/BCR

> Minimal **Android call recorder**, for rooted devices or custom firmware.

## The problem
Android reserves call audio capture for system applications.

## What it actually does
Installed as a system application, automatically records incoming and outgoing calls.
Opus, AAC, FLAC, WAV or AMR formats, with recording rules and optional JSON metadata.
No network permission.
Shipped as a Magisk or KernelSU module.

## How it is wired
```mermaid
flowchart TD
  LIBS["libs.versions.toml"] --> ROOT["build.gradle.kts"]
  ROOT --> GRADLE["app/build.gradle.kts"]
  GRADLE --> SRC["app/src"]
  SRC --> CUST["customize.sh"]
  CUST --> BOOT["boot_common.sh"]
  CUST --> PFS["post-fs-data.sh"]
```

## Trying it
```bash
./gradlew assembleDebug
./gradlew zipDebug
```

## Cost and gotchas
Root or custom firmware, Android 9 or higher.
No announcement to the other party: where their consent is required, it is up to you to inform them.

## What it is not
Not compatible with an unrooted stock phone.
Stereo is only known to work on recent Pixels; no transcription.

## Alternatives
No alternative named in the README.

## For you
Skip: rooting a phone and managing a legal risk is not worth it to collect audio.
