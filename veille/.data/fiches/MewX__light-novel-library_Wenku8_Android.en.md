# MewX/light-novel-library_Wenku8_Android

> **Android app for reading light novels from the Wenku8 site, with open code in Chinese.**

## The problem
Reading and caching light novels on mobile without a dedicated app is a pain.

## What it actually does
Material Design app with library, search, rankings and offline download.
Two reading engines: horizontal pagination or vertical scrolling.
The current version (app-v2) depends on an api-stub module, the real API not being public.
Old versions are archived.

## How it is wired
```mermaid
flowchart TD
  GR["LightNovelLibrary/build.gradle"] --> APP["app-v2"]
  APP --> API["api-stub"]
  V1["previous_versions/v1.30"] --> API
  V0["previous_versions/v0.5.2.1"] --> V1
  DD["docs/designs"] --> APP
```

## Trying it
No documented command. The README indicates an Android Studio project.

## Cost and gotchas
Without the real API, a build does not necessarily fetch any content.
The historical README announced an end of maintenance and copyright constraints on the texts.

## What it is not
Not an official reading service. The documentation mostly describes the structure and file formats of old versions.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: a niche reading app, with old code and nothing to do with AI.
