# Droid-ify/client

> **Alternative Android client for browsing and installing apps from F-Droid repositories.**

## The problem
Installing and updating free software apps outside the Play Store requires a repository client.

## What it actually does
Browses and installs from F-Droid repositories, with the option to add custom ones.
Updates in the background and allows offline browsing after sync.
Installs via session, root or Shizuku.

## How it is wired
```mermaid
flowchart TD
  ROOT["build.gradle.kts"] --> APP["app/build.gradle.kts"]
  CAT["libs.versions.toml"] --> APP
  APP --> SRC["app/src"]
  SRC --> SCH["app/schemas"]
  SRC --> META["metadata"]
```

## Trying it
```sh
git clone https://github.com/Droid-ify/client droidify
cd droidify
./gradlew assembleRelease
```

## Cost and gotchas
Free under GPL-3.0. The signature of F-Droid builds may differ from the one announced.
The source is moving to Codeberg; GitHub is now only a mirror.

## What it is not
Not an app repository: it is a client.

## Alternatives
No alternative named in the README.

## For you
Skip it: a personal Android utility, unrelated to data or AI work.
