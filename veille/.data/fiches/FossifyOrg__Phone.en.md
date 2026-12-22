# FossifyOrg/Phone

> Free, ad-free **Android phone application**, for people who care about their privacy.

## The problem
Preinstalled calling applications may ask for broad permissions or display advertising.

## What it actually does
It replaces the phone application, with customisable appearance and settings.
The README stays general: it announces no advertising and no intrusive permissions.
The specific calling functions are not detailed.

## How it is wired
```mermaid
flowchart TD
  gradle["build.gradle.kts"] --> mod["app/build.gradle.kts"]
  libs["libs.versions.toml"] --> mod
  mod --> src["app/src"]
  lint["detekt.yml et lint.xml"] --> src
  src --> lane["fastlane/Fastfile"]
  lane --> meta["fastlane/metadata"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. 174 open issues: check the behaviour on your device before making it the default application.

## What it is not
It is not a telephony or VoIP service.
The privacy promise does not cover the carrier.

## Alternatives
No alternative named in the README.

## For you
Skip: a phone utility unrelated to your job.
