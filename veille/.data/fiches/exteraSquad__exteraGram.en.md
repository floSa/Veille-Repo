# exteraSquad/exteraGram

> **Third-party Telegram client** for Android, extensible through Python plugins.

## The problem
The official client offers few interface settings and no extensions.

## What it actually does
Adds Python plugins that hook into the app, with settings and an SDK.
Offers Material You themes, icon packs and many chat options.
Two editions: `full` with Python and plugins, `lite` without.

## How it is wired
```mermaid
flowchart TD
  EX["plugins-pysdk/examples"] --> SDK["plugins-pysdk/src"]
  SDK --> TS["TMessagesProj/src"]
  JNI["TMessagesProj/jni"] --> TS
  GR["build.gradle"] --> TS
  TS --> APK["APK full ou lite"]
```

## Trying it
```bash
git clone --recursive --shallow-submodules https://github.com/exteraSquad/exteraGram.git
./gradlew :TMessagesProj:assembleFullArm64Debug
```

## Cost and gotchas
Free, but building requires JDK 17, SDK 36, NDK, Python 3.11, Telegram credentials, a Maps key and a signing key.
Plugins hook into the client: a dubious plugin gets access to your messages.

## What it is not
Not the official Telegram client.
The compiled `full` version downloads a precompiled plugin analyser from GitHub.

## Alternatives
None named in the README apart from the official client.

## For you
Skip: a third-party messaging client, requiring a high level of trust, with no data use.
