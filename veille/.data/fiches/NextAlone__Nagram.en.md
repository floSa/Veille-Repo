# NextAlone/Nagram

> Alternative Telegram client for Android, derived from NekoX, with additional options.

## The problem
The official client offers few fine-grained settings.
Some uses require more accounts, translation or proxy options.

## What it actually does
Adds to the NekoX base actions such as message merging, undo and forced copy.
Handles an unlimited number of accounts, proxies, translation and OpenKeychain integration.
Comes in several build variants (standard, standalone, Huawei, HockeyApp).

## How it is wired
```mermaid
flowchart TD
  GR["build.gradle"] --> APP["TMessagesProj_App"]
  APP --> SRC["TMessagesProj/src"]
  HW["TMessagesProj_AppHuawei"] --> SRC
  SRC --> JNI["TMessagesProj/jni"]
  SRC --> PGP["openpgp-api"]
```

## Trying it
```bash
git submodule update --init --recursive
./run init libs
./run libs native
./gradlew assembleRelease
```

## Cost and gotchas
Telegram account required. Building requires the Android SDK and NDK, API credentials and removing the signature check.
The built-in proxies (VMess, Shadowsocks, etc.) are no longer maintained.

## What it is not
Not an official client: trust rests on the fork's maintainer.
The name and icon cannot be reused in a redistributed version.

## Alternatives
No alternative repository presented; NekoX and Nekogram are cited as parent projects.

## For you
Skip it: personal messaging, with nothing to contribute to data or AI work.
