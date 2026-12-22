# BinTianqi/OwnDroid

> **Android application** that administers a device via DevicePolicyManager, for advanced users.

## The problem
Android's enterprise restrictions (blocking an application, cutting USB, freezing accounts) are not exposed to the user.
Without a tool, you need an MDM or ADB commands by hand.

## What it actually does
It acts as device owner, via Shizuku, Dhizuku, root or `dpm set-device-owner`, or within a work profile.
It disables the camera or screenshots, suspends and hides applications, manages permissions, restrictions, users and Wi-Fi networks.
An Intent-based API, protected by a key, lets you script these actions.

## How it is wired
The internal role of the sources is not confirmed; only the file tree is known.
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> mod["app/build.gradle.kts"]
  root["build.gradle.kts"] --> mod
  ver["gradle/libs.versions.toml"] --> mod
  mod --> src["app/src"]
  mod --> pro["app/proguard-rules.pro"]
  fl["fastlane/metadata"] --> src
```

## Trying it
```bash
./gradlew build
am broadcast -a com.bintianqi.owndroid.action.HIDE -n com.bintianqi.owndroid/.ApiReceiver --es key abcdefg --es package com.example.app
```
The second command runs in an ADB shell.

## Cost and gotchas
Activation is refused if accounts or other users exist; MIUI, ColorOS and Samsung have their own limits.
Lifting work profile restrictions is at your own risk: a created user may be deleted on reboot.

## What it is not
It is not a fleet MDM: it manages the device it is installed on.
It does not require root, but some features do.

## Alternatives
No alternative named in the README.

## For you
Skip it for a data or AI profile: this is phone administration, unrelated to data or MLOps.
