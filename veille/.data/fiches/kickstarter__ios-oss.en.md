# kickstarter/ios-oss

> **Source code of the Kickstarter iOS application, an example of real Swift architecture.**

## The problem
iOS tutorials rarely show how a large application in production is organised.
Good testing practices remain theoretical.

## What it actually does
Contains the application, split into a screen framework, ViewModels and a GraphQL API client.
The ViewModels are signal transformations, tested.
Nearly 600 reference snapshots cover languages, devices and edge cases.

## How it is wired
```mermaid
flowchart TD
  APP["Kickstarter-iOS"] --> FW["Kickstarter-Framework"]
  FW --> LIB["Library"]
  FW --> KDS["KDS"]
  LIB --> API["KsApi"]
  API --> GQL["GraphAPI"]
  TEST["LibraryTests"] --> LIB
```

## Trying it
```bash
make test-all
```

## Cost and gotchas
Xcode required, hence a Mac; the README cites Xcode 14.3 and Swift 5.8.
Set `KsApi.Secrets.isOSS` to `true` for dummy data.

## What it is not
Not a turnkey reusable template.
No keys or access to the real service.

## Alternatives
None cited in the README; the Android equivalent is published separately.

## For you
Skip: iOS mobile development, outside the data and MLOps field.
