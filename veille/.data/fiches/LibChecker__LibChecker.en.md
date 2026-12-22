# LibChecker/LibChecker

> **An Android application** that inspects applications' libraries and signatures, for curious developers.

## The problem
You do not know which SDKs, native libraries and permissions an installed application ships with.
Reading an APK by hand takes a long time.

## What it actually does
Analyses installed applications, APKs and split packages.
Recognises known SDKs thanks to the LibChecker-Rules rules, and details ABI, 16 KB alignment, signatures and components.
Lets you take snapshots and compare changes between versions.
A web interface also analyses packages locally in the browser.

## How it is wired
```mermaid
flowchart TD
  set["settings.gradle.kts"] --> app["app : application Android"]
  bl["build-logic"] --> app
  libs["gradle/libs.versions.toml"] --> app
  app --> compat["compat"]
  app --> hidden["hidden-api"]
  bench["macrobenchmark"] --> app
```

## Trying it
No command in the README: you download the application.

## Cost and gotchas
Free; you need an Android device. Detection is only as good as the available rules.

## What it is not
It is neither an antivirus nor a security audit.
It does not modify the inspected applications.

## Alternatives
No alternative named in the README.

## For you
Skip: an Android inspection tool, with no use for data or models.
