# aistra0528/Hail

> **An Android app that freezes** unused applications, to save memory and battery.

## The problem
Rarely used applications run in the background.
Disabling them by hand is tedious and not always possible.

## What it actually does
Disables, hides or suspends applications on demand.
Works according to privileges: root, Shizuku, device owner, system app, among others.
An API through intents and `hail://` lets you automate freezing and unfreezing.

## How it is wired
Simplified diagram based on the summary sheet and the file tree.
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> ab["app/build.gradle.kts"]
  lv["gradle/libs.versions.toml"] --> ab
  ab --> src["app/src"]
  pg["app/proguard-rules.pro"] --> src
  fl["fastlane/metadata"] --> store["magasins"]
  src --> fl
```

## Trying it
```bash
adb shell dpm set-device-owner com.aistra.hail/.receiver.DeviceAdminReceiver
adb shell pm unsuspend com.package.name
```

## Cost and gotchas
Free; a privileged mode is required. Device owner must be removed before uninstalling, and a frozen application is unfrozen through the same mode.
Suspension does not prevent background execution.

## What it is not
It is not an uninstaller or an antivirus.
Without privileges, it cannot freeze anything.

## Alternatives
No alternative named; Shizuku and Island are working modes, not replacements.

## For you
Skip: a phone tweak, outside the data and AI field.
