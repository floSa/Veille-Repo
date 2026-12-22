# GoogleCloudPlatform/php-docs-samples

> PHP examples of calling Google Cloud services, for PHP developers.

## The problem
Starting a cloud service from PHP without a runnable example wastes time on authentication and clients.

## What it actually does
One folder per service (Spanner, Firestore, Storage, Pub/Sub, KMS, App Engine, Functions) contains short scripts and their tests, to copy into an application.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> GAE["appengine/standard"]
  R --> SPA["spanner/src"]
  R --> SEC["secretmanager/src"]
  GAE --> FIR["firestore/src"]
  FUN["functions/helloworld_http"] --> PUB["pubsub/api"]
  SEC --> KMS["kms/src"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free code under Apache-2.0; the services called are billed by Google. You need PHP, Composer and a Google Cloud project.

## What it is not
It is not a library or a complete application.

## Alternatives
None named in the README.

## For you
Skip: in data work, the Python examples for the same services are more relevant.
