# Mininglamp-OSS/octo-android

> **Native Android client** for the OCTO messaging app, where teams converse with AI agents.

## The problem
Using agents from a phone often means going through a poorly suited web page.

## What it actually does
Kotlin and Java application connected to `octo-server` over REST and WebSocket. It displays streaming replies and agent identities. Messages go through the WuKongIM SDK, notifications through Firebase or the manufacturers' SDKs.

## How it is wired
```mermaid
flowchart TD
  APP["app/"] --> LOGIN["wklogin/"]
  APP --> UI["wkuikit/"]
  APP --> PUSH["wkpush/"]
  UI --> IM["wkim/"]
  IM --> BASE["wkbase/"]
  PUSH --> MY["MyLibs/"]
```

## Trying it
```bash
git clone https://github.com/Mininglamp-OSS/octo-android.git
cd octo-android
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

## Cost and gotchas
You need your own `octo-server` server. To distribute: your own application ID, Firebase project and signing key. The README also offers a published APK.

## What it is not
Neither the server nor the agents. The module paths in the README differ from the `wk*` modules seen in the code.

## Alternatives
None mentioned in the README; `TangSengDaoDaoAndroid` is the original project, without the agent layer.

## For you
Watch it mainly for the OCTO ecosystem: the client alone brings nothing without the server.
