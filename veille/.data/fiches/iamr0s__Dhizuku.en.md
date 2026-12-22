# iamr0s/Dhizuku

> Android application that shares Device Owner rights with other applications.

## The problem
Android allows only a single Device Owner, so other applications cannot obtain these rights.

## What it actually does
Holds the Device Owner role and makes it available to third-party applications through an API.
The `app` module relies on `hidden-api` to call hidden system APIs.
Activation possible through Shizuku on Android 12 and later, on an experimental basis.

## How it is wired
```mermaid
flowchart TD
  B1["settings.gradle.kts"] --> A1["app"]
  B1 --> A2["hidden-api"]
  B3["version.properties"] --> A3["buildSrc"]
  B2["libs.versions.toml"] --> A1
  A1 --> A2
  A1 --> C3["app/schemas"]
```

## Trying it
No command documented: activation is described in the GitHub discussions.

## Cost and gotchas
Free, GPL-3.0. Ideally you need a device with no account configured.

## What it is not
Not a root.
Not a one-click activation, and support is limited if accounts exist.

## Alternatives
- Shizuku: cited as a means of activation, as a complement.

## For you
Skip: Android phone administration, outside your line of work.
