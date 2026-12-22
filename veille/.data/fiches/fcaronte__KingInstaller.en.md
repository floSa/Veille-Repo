# fcaronte/KingInstaller

> **APK installer** that declares Google Play as the source, so that apps show up in Android Auto.

## The problem
Android Auto hides apps installed from outside the Play Store.

## What it actually does
Offers three methods: classic install, Shizuku remote service or root command.
Each aims to get `com.android.vending` registered as the installer.
Includes a diagnostic tool and log sharing.

## How it is wired
```mermaid
flowchart TD
  MA["MainActivity.kt"] --> IU["InstallationUtils.kt"]
  IU --> SZ["ShizukuUtils.kt"]
  IU --> RT["RootUtils.kt"]
  SZ --> US["MyUserService.kt"]
  US --> IR["InstallationResultReceiver.kt"]
  RT --> IR
  AM["AppManagerActivity.kt"] --> DG["DiagnosticsUtils.kt"]
```

## Trying it
No command in the README. You choose the APK in the app and press Install.

## Cost and gotchas
On Xiaomi, POCO and Redmi, only root works. Bypassing Android Auto's restrictions exposes you to installing unverified apps.

## What it is not
Not an app store. Guarantees nothing across all devices and does not lift restrictions coded into some apps.

## Alternatives
- Shizuku-Next: fork recommended as a complement, with startup without Wi-Fi.

## For you
Ignore it: Android tinkering for the car, outside your field.
