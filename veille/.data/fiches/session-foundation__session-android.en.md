# session-foundation/session-android

> Decentralized **Android messenger** that onion-routes messages, for users concerned about anonymity.

## The problem
Centralized messengers see users' IP addresses and store messages on their own servers.

## What it actually does
The app talks to the Oxen Service Nodes, distributed nodes that hold offline messages and provide onion routing to hide the IP. Published releases are signed, and the README explains how to verify the APK signature.

## How it is wired
```mermaid
flowchart TD
  GR["gradle/libs.versions.toml"] --> BL["build-logic/"]
  BL --> APP["app/src/"]
  COM["common/"] --> APP
  CD["content-descriptions/"] --> APP
  SC["scripts/"] --> DR[".drone.yml"]
  DR --> APP
```

## Trying it
Install from Google Play, F-Droid or APK. Verifying a release:
```bash
wget https://github.com/jagerman.gpg
gpg --import jagerman.gpg
sha256sum session-$SESSION_VERSION-universal.apk
grep universal.apk signature.asc
```

## Cost and gotchas
Free. The build is described in RELEASE.md. Contributions go to the `dev` branch.

## What it is not
Not the server: the node network lives elsewhere. Anonymity rests on that network, which this repository does not let you assess.

## Alternatives
None cited in the README.

## For you
Skip in a data or AI watch: it is a consumer app with no building block you can reuse.
