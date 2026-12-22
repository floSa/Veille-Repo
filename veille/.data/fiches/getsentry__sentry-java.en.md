# getsentry/sentry-java

> **Sentry SDK** for reporting errors and traces from Java and Android applications.

## The problem
Without error reporting, production crashes are known only through users.

## What it actually does
Captures errors and traces and sends them to Sentry.
Android modules (session replay, navigation, SQLite), Spring, logging and Apollo integrations.
OpenTelemetry bridge and modules distributed on Maven Central.

## How it is wired
```mermaid
flowchart TD
  AC["sentry-android-core"] --> SEN["sentry/ noyau"]
  REP["sentry-android-replay"] --> AC
  SPR["sentry-spring"] --> SEN
  APO["sentry-apollo-4"] --> SEN
  OTEL["sentry-opentelemetry"] --> SEN
  SMP["sentry-samples"] --> SPR
```

## Trying it
No command documented in the README; the `io.sentry` packages are on Maven Central.

## Cost and gotchas
You need a Sentry server, sentry.io or self-hosted, with a minimum version for the latter.
Error data, even session data, leaves the application: to be framed on the privacy side.

## What it is not
It is not the Sentry server.
The Python SDK is not in this repository.

## Alternatives
None cited in the README.

## For you
Skip it unless you have a Java service to monitor, since it does not cover Python pipelines.
