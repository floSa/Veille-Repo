# DataDog/dd-sdk-flutter

> **Monorepo of the Flutter packages** of the Datadog SDK for monitoring applications.

## The problem
Without instrumentation, errors, slowness and user journeys in a mobile application remain invisible.

## What it actually does
Provides the main plugin and extensions: HTTP, gRPC and GraphQL tracking, WebView, session replay and feature flags via an OpenFeature provider. Melos orchestrates the packages and tools generate code and releases.

## How it is wired
```mermaid
flowchart TD
  MEL["melos.yaml"] --> CORE["datadog_flutter_plugin"]
  SR["datadog_session_replay"] --> CORE
  FLAGS["datadog_flags_flutter"] --> CORE
  HTTP["datadog_tracking_http_client"] --> CORE
  DIO["datadog_dio"] --> HTTP
  REL["tools/releaser"] --> MEL
```

## Trying it
No command documented in this README: see the one for the main package.

## Cost and gotchas
Data goes to Datadog, a paid service to configure with your credentials. The old flag evaluation API is deprecated.

## What it is not
It is not a standalone monitoring tool nor an SDK for Python servers.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have a Flutter application already monitored by Datadog: nothing for model monitoring.
