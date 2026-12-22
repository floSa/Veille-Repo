# CherretGit/zaprett-app

> **Android app** that controls the zaprett module to bypass network blocking, in Russian.

## The problem
Sites and services are filtered by the network, and configuring the module by hand is tedious.

## What it actually does
Starts, stops and restarts the service.
Manages domain lists, IP address lists and strategies, with downloads from a repository.
Updates itself. A rootless mode relies on byedpi.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  AB --> SRC["app/src"]
  CT["rust/Cargo.toml"] --> LR["rust/src/lib.rs"]
  CM["rust/CMakeLists.txt"] --> LR
  LR --> SRC
  UPJ["update.json"] --> SRC
```

## Trying it
No command documented in the README.

## Cost and gotchas
Root access recommended for correct operation. The file tree contains a `google-services.json`, with no explanation in the README. The legality of circumvention depends on the country.

## What it is not
Not a documented VPN nor an anonymity tool. Without the zaprett module, the app is mostly useful with the byedpi mode. Documentation in Russian only.

## Alternatives
None retained: egor-white's app, of which this one is a rewrite, is abandoned.

## For you
Skip: a network tool on Android, with nothing to add for data or AI.
