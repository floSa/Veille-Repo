# googleapis/elixir-google-api

> Generated Elixir clients for the Google APIs, repository now archived and unmaintained.

## The problem
Calling Google APIs from Elixir otherwise requires writing requests, models and authentication by hand.

## What it actually does
It contains one client per API under `clients/` and the generator: mix tasks download the discovery descriptions, convert them to OpenAPI and then produce the code. Authentication goes through the goth package. The generated clients are announced as experimental.

## How it is wired
```mermaid
flowchart TD
  CFG["config/apis.json"] --> MIX["lib/mix"]
  MIX --> SPEC["specifications/gdd"]
  SPEC --> GEN["lib/google_apis"]
  TPL["template/elixir"] --> GEN
  GEN --> CLI["clients/"]
  TEST["test/google_apis_test.exs"] --> GEN
```

## Trying it
```bash
mix deps.get
export GOOGLE_APPLICATION_CREDENTIALS=/path/to/service_account.json
```

## Cost and gotchas
Free code; calls are billed by Google according to the API. You need Elixir and a Google Cloud account. Generation also requires Node and Docker.

## What it is not
It is not an officially supported Google product. No fixes to expect: the code is delivered as is.

## Alternatives
None named in the README.

## For you
Skip: archived, and in a data context you would rather go through the official clients of another language.
