# go-dev-frame/sponge

> **Go service generator from SQL or Protobuf, for backend developers.**

## The problem
Writing CRUD, routing and governance configuration for each service is repetitive.
Project structures diverge between teams.

## What it actually does
A local interface reads a database or proto files and generates a layered Gin or gRPC project.
The code relies on GORM, Redis, Kafka, Etcd or Jaeger, loaded on demand.
It also produces the Swagger documentation and deployment scripts.

## How it is wired
```mermaid
flowchart TD
  cli["cmd/sponge"] --> api["api/ protos"]
  api --> rt["internal/routers"]
  rt --> hd["internal/handler"]
  rt --> sv["internal/service"]
  hd --> dao["internal/dao"]
  sv --> dao
  dao --> orm["pkg/sgorm"]
```

## Trying it
```bash
sponge run
```
The prior installation is described in an external guide; then `make docs` and `make run` in the generated project.

## Cost and gotchas
Free; you need Go and an accessible database.
The AI-assisted part assumes a third-party assistant, whose cost is not documented.

## What it is not
It is not a framework that writes the business logic.
The productivity claims and performance measurements come from the authors.

## Alternatives
No alternative named in the README.

## For you
Skip if you serve your models in Python: the tool is only worthwhile for a Go backend.
