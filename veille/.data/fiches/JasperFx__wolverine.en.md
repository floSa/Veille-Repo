# JasperFx/wolverine

> **A .NET mediator and message bus**, for server application developers.

## The problem
Connecting internal commands and messages between services takes a lot of plumbing code.

## What it actually does
Handles in-process commands and messages across transports (RabbitMQ, Kafka, Azure Service Bus, SQS, MQTT, Pulsar).
Durable persistence with Marten, PostgreSQL, RavenDB or SQL Server, and sagas.
Version 6.x is the active line; 5.x only receives fixes.

## How it is wired
```mermaid
flowchart TD
  EP["Messaging Endpoints"] --> MED["Mediation Core"]
  MED --> PIPE["Pipeline et Middleware"]
  PIPE --> TR["Transports"]
  PIPE --> DUR["Durability et Sagas"]
  DUR --> DB["SQL Server, Postgresql"]
  CG["Codegen"] --> MED
```

## Trying it
```bash
dotnet build wolverine.slnx -c Release -f net9.0
docker compose up -d
```

## Cost and gotchas
Free, MIT, sponsorship offered. .NET SDK required; Docker for integration tests.
Read the migration guide from 5.x.

## What it is not
Not a message broker: it relies on external transports.
Not usable outside .NET.

## Alternatives
None named in the README; FubuMVC is only cited as a predecessor.

## For you
Skip it if your stack is Python; relevant only in a .NET team.
