# getsentry/sentry-dart-plugin

> **Dart build plugin** that sends debug symbols and source maps to Sentry.

## The problem
Without these files, the crash traces of a compiled application stay unreadable.

## What it actually does
Uploads Android and iOS/macOS symbols and Web source maps to Sentry, via sentry-cli. The configuration is read, then the uploads are launched.

## How it is wired
```mermaid
flowchart TD
  BIN["bin/sentry_dart_plugin.dart"] --> API["lib/sentry_dart_plugin.dart"]
  PUB["pubspec.yaml"] --> CONF["configuration.dart"]
  API --> CONF
  CONF --> VAL["configuration_values.dart"]
  CLI["scripts/update-cli.sh"] --> API
```

## Trying it
No command documented in the README, which refers to Sentry's documentation.

## Cost and gotchas
A Sentry account is required; quotas and pricing are not documented in the repository.

## What it is not
It is not the error capture SDK: it only sends build artifacts.

## Alternatives
No alternative named in the README.

## For you
Skip outside a Flutter or Dart application monitored in Sentry: nothing useful for Python services or pipelines.
