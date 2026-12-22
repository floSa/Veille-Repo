# getsentry/sentry-dart

> **Sentry SDK for Dart and Flutter**, for reporting an application's errors and performance.

## The problem
Crashes on users' devices stay invisible without centralized collection.

## What it actually does
A Dart core and integration packages: Flutter, logging, Dio, files, sqflite, drift, Hive, Isar.
The monorepo is orchestrated by Melos, with minimum version and end-to-end tests.
Releases come out in Pre-release, Latest and Stable channels.

## How it is wired
```mermaid
flowchart TD
  melos["melos.yaml"] --> dart["packages/dart"]
  dart --> flutter["packages/flutter"]
  dart --> dio["packages/dio"]
  dart --> hive["packages/hive"]
  dart --> e2e["e2e_test"]
  flutter --> mintest["min_version_test"]
```

## Trying it
The README points to the READMEs of each package. The only command cited:
```bash
flutter pub upgrade
```

## Cost and gotchas
Data goes to Sentry, whose offering is paid beyond a quota.
Adds about 1 to 1.5 MB to the binary. On iOS, use at least version 7.17.0 for the privacy manifest.

## What it is not
It is not the Sentry server.
It is of no use outside a Dart or Flutter application.

## Alternatives
None named in the README.

## For you
Skip it unless you publish Flutter, since your Python observability needs go through another SDK.
