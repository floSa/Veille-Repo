# TelegramMessenger/Telegram-Android

> Official source **code** of the Telegram client for Android.

## The problem
Building a Telegram client or verifying how it works requires the official code.

## What it actually does
Java application with native code and WebRTC for calls.
Several APK variants (app stores) are produced from the same core.
The MTProto protocol and the API are documented separately.
The repository includes dummy keys for reproducible builds.

## How it is wired
```mermaid
flowchart TD
  A["TMessagesProj_App"] --> S["TMessagesProj/src"]
  H["AppHuawei"] --> S
  S --> J["jni"]
  W["webrtc"] --> S
  T["AppTests"] --> S
```

## Trying it
```bash
git clone --recursive --shallow-submodules https://github.com/DrKLO/Telegram.git Telegram
git submodule init && git submodule update --init --recursive --depth=1
```

## Cost and gotchas
Get your own `api_id`, a signing key and a Firebase project. Specific Android Studio, NDK and SDK.

## What it is not
Not the Telegram server.
Using the name and logo is forbidden; publish your code to comply with the license.

## Alternatives
None named in the README.

## For you
Only useful for a derived Android client; for a data bot, the API is the right door.
