# googleapis/google-cloud-php

> Official **PHP libraries** for calling Google Cloud services from an application.

## The problem
Calling Google Cloud APIs by hand requires managing authentication and transport.
Each service has its own formats.

## What it actually does
A monorepo publishes one composer package per service, with generated clients, examples and tests.
Authentication goes through `gcloud` credentials, with a customisable token cache.
gRPC is optional or required depending on the client.

## How it is wired
```mermaid
flowchart TD
  LIB["librarian.yaml"] --> SRC["Compute/src"]
  COMP["composer.json"] --> SRC
  RP["release-please-config.json"] --> COMP
  SRC --> SAMP["Compute/samples"]
  SRC --> TST["Compute/tests"]
  AUTH["AUTHENTICATION.md"] --> SRC
```

## Trying it
```bash
composer require google/cloud-storage
composer require google/cloud-bigquery
gcloud init
gcloud auth application-default login
```

## Cost and gotchas
Free libraries, Google Cloud services billed to your account. You need PHP and composer, and the grpc and protobuf extensions are recommended with gRPC.

## What it is not
Not a client for all Google APIs.
Packages at version 0.x may break compatibility at any time.

## Alternatives
No competing Google Cloud library cited; the README points to the Google APIs Client Library for PHP for the other APIs.

## For you
Skip for a data or AI profile, since work on these services is usually done in Python, not PHP.
