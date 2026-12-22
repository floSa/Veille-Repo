# SagerNet/sing-box-for-android

> Experimental **Android client** for sing-box, a universal proxy platform.

## The problem
Using sing-box on a phone requires a client application.

## What it actually does
The README only says it is an experimental Android client and points to the online documentation.
The code lives in an `app` module, with a Room database and the embedded `libxposed-api` library.
The precise features are not documented in the repo.

## How it is wired
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> mod["app/build.gradle.kts"]
  libs["gradle/libs.versions.toml"] --> mod
  mod --> src["app/src"]
  src --> sch["app/schemas"]
  xp["third_party/libxposed-api"] --> src
```

## Trying it
No command documented in the README.

## Cost and gotchas
You need a proxy server or provider, which is not included.
The licence is not identified by GitHub: read it before any reuse.

## What it is not
It is neither a VPN service nor a server provider.
It is not the sing-box core, only the Android interface.

## Alternatives
No alternative named in the README.

## For you
Skip: a network client without local documentation and unrelated to data or AI.
