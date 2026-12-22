# adil192/no_more_background

> **Sets the background activity and data of Android applications on a single screen.**

## The problem
Disabling background use app by app in Android settings is very repetitive.

## What it actually does
Lists a device's applications and lets you tick which ones may run or use data in the background. Works from Linux or Windows via ADB, or on the phone with Shizuku. Flutter application.

## How it is wired
```mermaid
flowchart TD
  MN["lib/main.dart"] --> CP["connect_page.dart"]
  CP --> AD["compute/adb.dart"]
  CP --> AP["apps_page.dart"]
  AP --> UL["use_app_list.dart"]
  UL --> AD
  AD --> RS["RootShellUtil.java"]
  AP --> TL["app_tile.dart"]
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/adil192/no_more_background.git
cd no_more_background
flutter pub get
flutter build linux
./build/linux/x64/release/bundle/no_more_background
```

## Cost and gotchas
Free. On Windows you have to install `adb`; on Android, configure Shizuku. Blocking background activity may delay notifications.

## What it is not
It adds no setting: everything can also be done by hand in Android. It is not a firewall nor an antivirus.

## Alternatives
The manual setting in Android, described by the README.

## For you
Skip professionally: a small personal utility, handy only if your battery is suffering.
