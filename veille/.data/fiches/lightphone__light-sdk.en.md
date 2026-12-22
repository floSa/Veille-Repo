# lightphone/light-sdk

> **Android SDK** for creating minimalist tools for the Light Phone III.

## The problem
Developing for a deliberately limited phone requires a framework that restricts APIs and dependencies.

## What it actually does
Provides `:sdk:client`, a `:tool` example application and Compose interface components.
A Gradle plugin validates dependencies and the manifest.
Tools are compiled by a Python builder from a public commit, then signed.
The `trust` module verifies packages according to a bundle format.

## How it is wired
```mermaid
flowchart TD
  F["tool/HomeScreen.kt"] --> A["sdk/client LightActivity.kt"]
  A --> B["sdk/ui LightTheme.kt"]
  A --> D["sdk/shared LightServiceMethod.kt"]
  D --> C["sdk/server LightSdkService.kt"]
  C --> E["sdk/trust LightTrustBundleVerifier.kt"]
  I["builder/recipe.py"] --> J["signer/signing.py"]
  H["plugin/LightSdkPlugin.kt"] --> F
```

## Trying it
No documented command: open the project in Android Studio and edit `HomeScreen`.

## Cost and gotchas
Emulator or Light Phone III; some features require the hardware or the LightOS emulator.
The repository is a work in progress and the released LightOS does not yet support these tools; publication is subject to review.

## What it is not
Not a general-purpose Android SDK: APIs and libraries are restricted.
Community tools must be open source.

## Alternatives
None named in the README.

## For you
Skip it: it targets niche hardware that is still unstable, unrelated to data or MLOps.
