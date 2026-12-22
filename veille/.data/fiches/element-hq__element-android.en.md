# element-hq/element-android

> **Former Matrix messaging client for Android**, now limited to security fixes.

## The problem
Accessing a Matrix server from a phone requires a compatible client.

## What it actually does
Android client written in Kotlin, from Android 5.
Shares the repository with the Matrix SDK, copied to a dedicated repository at each release.
Distributed through Google Play, F-Droid or development APKs.

## How it is wired
```mermaid
flowchart TD
  VA["vector-app/"] --> V["vector/src/"]
  VC["vector-config/"] --> V
  V --> SDK["matrix-sdk-android"]
  V --> FLOW["matrix-sdk-android-flow"]
  FLOW --> SDK
  V --> UI["library/ui-styles"]
  FL["fastlane/"] --> VA
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free; an account on a Matrix server is needed. AGPL-3.0 license, and more than 2,000 open tickets.

## What it is not
Not the recommended client: Element X replaces it, and no new features are planned here.

## Alternatives
- element-hq (Element X): next-generation client, recommended by the README.
- matrix-org/matrix-android-sdk2: the SDK alone for your own application.

## For you
Skip it: an end-of-life product, and for notifying from a pipeline it is better to use the Matrix API.
