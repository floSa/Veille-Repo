# getsentry/sentry-elixir

> **Official Elixir SDK** for sending errors, logs and traces to Sentry.

## The problem
Crashes in an Elixir application go unnoticed in the logs.
Without context, diagnosing them takes time.

## What it actually does
It captures exceptions and messages, automatically via a `:logger` handler or by hand.
It also sends structured logs, OpenTelemetry transactions, metrics and job check-ins.
Integrations cover Phoenix, Plug, Oban and Quantum.

## How it is wired
```mermaid
flowchart TD
  APP["Application Elixir"] --> API["sentry.ex"]
  LH["logger_handler.ex"] --> API
  PC["plug_capture.ex"] --> API
  API --> CL["client.ex"]
  CL --> TP["telemetry_processor"]
  TP --> SD["transport/sender.ex"]
  SD --> HC["http_client.ex"]
```

## Trying it
```bash
MIX_ENV=dev mix sentry.send_test_event
```

## Cost and gotchas
A DSN from a Sentry account is needed; pricing is not in the README.
The README describes the `master` branch, with features not yet released.

## What it is not
It is not the Sentry platform, only the client.
No JSON or HTTP client is installed automatically.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it only if you run Elixir services: otherwise take the Sentry SDK for your language.
