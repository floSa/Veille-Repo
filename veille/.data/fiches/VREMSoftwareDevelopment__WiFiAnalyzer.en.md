# VREMSoftwareDevelopment/WiFiAnalyzer

> **Android app** that analyses nearby Wi-Fi networks to choose a channel.

## The problem
Slow Wi-Fi often comes from a crowded channel, invisible without a tool.

## What it actually does
Lists access points and plots signal strength by channel and over time.
Rates channels on 2.4, 5 and 6 GHz depending on the hardware.
Estimates distance, filters and exports details.
Does not use the internet and states that it collects nothing.

## How it is wired
```mermaid
flowchart TD
  ROOT["build.gradle.kts"] --> APP["app/build.gradle.kts"]
  LIBS["libs.versions.toml"] --> APP
  APP --> SRC["app/src"]
  LIC["check-license-headers.sh"] --> SRC
  SRC --> FAST["fastlane/metadata"]
  MAN["USER_MANUAL.md"] --> SRC
```

## Trying it
```bash
./gradlew testDebugUnitTest
./gradlew lintDebug
```
The build is done by importing the project into Android Studio.

## Cost and gotchas
Free. Android limits the frequency of Wi-Fi scans and requires location. Wide bands depend on the hardware.

## What it is not
It is not a password cracking or phishing tool, as the README states. It is not available on iOS.

## Alternatives
No alternative named in the README.

## For you
Skip for the job: only useful for troubleshooting a home network.
