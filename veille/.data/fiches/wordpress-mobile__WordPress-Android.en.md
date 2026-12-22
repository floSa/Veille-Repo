# wordpress-mobile/WordPress-Android

> The official WordPress Android app, for site administrators and mobile contributors.

## The problem
Managing a WordPress site from a phone is awkward with only the web interface.

## What it actually does
You log in to a self-hosted site or a WordPress.com account.
The code is organized around the WordPress module and internal libraries.
FluxC handles exchanges with the servers.
Buildkite and fastlane build and publish.

## How it is wired
```mermaid
flowchart TD
  gr["WordPress/build.gradle"] --> app["WordPress/src"]
  app --> flux["libs/fluxc"]
  app --> ed["libs/editor"]
  app --> img["libs/image-editor"]
  bk[".buildkite/pipeline.yml"] --> fl["fastlane/lanes"]
```

## Trying it
```bash
./gradlew assembleWordPressDebug
./gradlew installWordPressDebug
./gradlew :WordPress:testWordPressDebugUnitTest
```

## Cost and gotchas
Android Studio, npm and JDK 11 recommended; the WordPress.com features require your own OAuth2 credentials.

## What it is not
Not the WordPress server.
Google sign-in always fails in contributor builds.

## Alternatives
None named in the README.

## For you
Skip: a large Android app, with no building block useful to a data or AI pipeline.
