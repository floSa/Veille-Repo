# googleapis/google-api-go-client

> **Automatically generated Go libraries** for calling Google APIs, intended for Go developers.

## The problem
Calling each Google API by hand means writing the requests, types and authentication.
The surface is too large to be maintained manually.

## What it actually does
One Go package per API and per version, generated from the JSON descriptions of the Google Discovery service.
Authentication uses Application Default Credentials by default, or a JSON key file, or a `TokenSource`.
The generated code shares `internal/gensupport` and the HTTP and gRPC transports.
Google declares it complete and in maintenance mode: critical bugs and security only.

## How it is wired
```mermaid
flowchart TD
  LIST["api-list.json"] --> GEN["google-api-go-generator"]
  GEN --> CMP["compute/v1 - compute-gen.go"]
  GEN --> GKE["gkehub/v1 - gkehub-gen.go"]
  CMP --> GS["internal/gensupport"]
  GS --> TR["transport/http et transport/grpc"]
  CRED["internal/creds.go"] --> TR
```

## Trying it
```bash
go get google.golang.org/api/tasks/v1
```

## Cost and gotchas
You need a Google project and credentials; quotas and billing depend on each API.
The generator is considered beta: breaking changes can occur from one version to the next. `WithCredentialsFile` is deprecated because of a security risk.

## What it is not
It is not the recommended library for Google Cloud (Datastore, Pub/Sub): the README points to the Cloud Client Libraries for Go.
No new features are planned.

## Alternatives
- Cloud Client Libraries for Go: more idiomatic for Google Cloud services.

## For you
Keep an eye on it: useful only if an MLOps tool in Go has to call a non-Cloud Google API (Sheets, Tasks), otherwise the Cloud Client Libraries are the way to go.
