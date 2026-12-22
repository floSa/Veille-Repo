# spacecowboy/Feeder

> Local RSS feed reader for Android, without an account, for people who follow their sources.

## The problem
Most feed readers require an account or a remote service.

## What it actually does
It reads RSS, Atom and JSONFeed directly on the device.
It offers offline reading, notifications and OPML import or export.
It does not sync with the usual services.

## How it is wired
```mermaid
flowchart TD
  lib["libs.versions.toml"] --> gr["app/build.gradle.kts"]
  gr --> src["app/src"]
  src --> sch["app/schemas"]
  ci[".circleci/config.yml"] --> rel["release.sh"]
  rel --> fl["fastlane/metadata"]
```

## Trying it
```bash
git clone https://github.com/spacecowboy/Feeder.git
./gradlew installFdroidDebug
```

## Cost and gotchas
Free; available on F-Droid, Google Play and as an APK.

## What it is not
Not an RSS sync client.
No version other than Android.

## Alternatives
None named in the README.

## For you
Skip as a work tool: handy for your monitoring on a phone, but it feeds no pipeline.
