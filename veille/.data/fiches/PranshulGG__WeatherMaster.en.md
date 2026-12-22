# PranshulGG/WeatherMaster

> Android weather app inspired by the Pixel one, for Android phone users.

## The problem
Getting the Pixel weather presentation and choosing your data source on another phone.

## What it actually does
An Android application that queries many weather sources, according to the code.
Database schemas indicate local storage.
Translations go through Crowdin.
The README gives very little detail on features.

## How it is wired
```mermaid
flowchart TD
  gr["app/build.gradle.kts"] --> src["app/src"]
  lib["libs.versions.toml"] --> gr
  src --> sch["app/schemas"]
  cr["crowdin.yml"] --> src
  fl["fastlane/metadata"] --> src
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free; the GPL-3.0 license requires sharing distributed modifications.

## What it is not
Not a weather service: the data comes from third-party sources.
Not a reusable library.

## Alternatives
None named in the README.

## For you
Skip: a consumer Android application, with nothing to offer data or AI work.
