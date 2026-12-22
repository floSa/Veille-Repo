# getsentry/sentry-symfony

> **Official Sentry SDK** for PHP Symfony applications, which reports errors and traces.

## The problem
Production errors get lost in the logs, without context or grouping.

## What it actually does
A bundle that registers listeners for errors, requests, commands and messages, tracing decorators for database, HTTP and cache, and Monolog handlers.

## How it is wired
```mermaid
flowchart TD
  SB["SentryBundle.php"] --> SX["SentryExtension.php"]
  SX --> SV["services.yaml"]
  SV --> ER["ErrorListener.php"]
  SV --> RL["RequestListener.php"]
  SX --> DB["TracingDriverMiddleware.php"]
  ER --> LH["LogsHandler.php"]
```

## Trying it
```bash
composer require sentry/sentry-symfony
```

## Cost and gotchas
SDK under MIT; you need a DSN from a Sentry instance, whose hosted offerings are paid beyond a tier. Requires PHP and Composer.

## What it is not
It is not the Sentry server nor a model monitoring tool.

## Alternatives
None cited in the README.

## For you
Skip it unless you have a Symfony application: in data, take the Sentry Python SDK.
