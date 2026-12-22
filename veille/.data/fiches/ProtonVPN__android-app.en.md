# ProtonVPN/android-app

> **Code of the ProtonVPN Android application**, for users of the service and code auditors.

## The problem
Trusting a VPN client requires being able to examine its code.

## What it actually does
Contains the application, its database schemas and test, quality and build modules.
Builds with Gradle or Android Studio.
Publishes the SHA256 fingerprint of the signing certificate.

## How it is wired
```mermaid
flowchart TD
  BL["build-logic"] --> APP["app/src"]
  APP --> SCH["app/schemas"]
  APP --> OBS["observability/domain"]
  REL["release_tests/src"] --> APP
  UIA["ui_automator_test_util"] --> REL
```

## Trying it
```bash
./gradlew assembleProductionVanillaOpenSourceDebug
```

## Cost and gotchas
SDK, NDK, cmake and swig required; the release build needs its own signing keys.
Use goes through the ProtonVPN service, with an account.

## What it is not
Not the VPN server, nor a generic VPN client.

## Alternatives
No alternative named in the README.

## For you
Skip: the mobile client of a VPN service, unrelated to data or AI.
