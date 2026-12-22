# babalae/bettergi-pocket

> **Android application that automates Genshin Impact dialogues and routes through screen vision.**

## The problem
The game's dialogues and resource gathering are repetitive.

## What it actually does
A floating bubble that captures the screen, recognizes patterns and simulates taps through accessibility.
Map tracking is calibrated on a single tablet.
Two APKs: full or dialogues only.

## How it is wired
```mermaid
flowchart TD
  R["build.gradle.kts"] --> A["app/build.gradle.kts"]
  C["libs.versions.toml"] --> A
  A --> S["app/src"]
  L["app/libs - Baidu Mtj"] --> S
  G["tools/bgi-golden"] --> S
  T["tools scripts"] --> V["version.properties"]
```

## Trying it
No command documented: install the APK from the Releases.

## Cost and gotchas
Free, no declared license; accessibility and screen capture give broad access.
Automating an online game risks violating its terms and getting banned.

## What it is not
Not reliable on all resolutions: flying and climbing remain to be validated.
Interface and documentation in Chinese.

## Alternatives
- BetterGI: the original version of which this is the Android port.

## For you
Skip: a game bot, with account risk and no professional value.
