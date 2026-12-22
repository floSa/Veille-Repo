# DataDog/dogapi-rb

> **Ruby client** for the Datadog API to send events, metrics and tags.

## The problem
Calling the raw HTTP API means handling authentication and formats yourself.

## What it actually does
Sends events and metric points, individually or in batches, with host, type and tags.
Sets host tags and reads points back by query.
The API URL is configurable, the `DATADOG_HOST` variable taking priority.
A facade routes to the v1 or v2 modules; a Capistrano hook is provided.

## How it is wired
```mermaid
flowchart TD
A1["lib/dogapi.rb"] --> A2["facade.rb"]
A2 --> B1["v1.rb"]
A2 --> B5["v2.rb"]
B1 --> B4["v1/metric.rb"]
B1 --> A3["common.rb"]
C1["capistrano/datadog.rb"] --> A1
```

## Trying it
```bash
gem install dogapi
```

## Cost and gotchas
Usage-billed Datadog account, API key and sometimes an application key; Ruby 1.9.3 or later.
End-of-life Ruby versions do not necessarily get the new endpoints.

## What it is not
Not full API coverage.
Not a collection agent.

## Alternatives
- DataDog/datadog-api-client-ruby: generated client that exposes all endpoints.

## For you
Skip in favour of the generated client that the README points to, the only one covering the whole API.
