# MassTransit/MassTransit

> **.NET asynchronous messaging framework for loosely coupled applications and services.**

## The problem
Hand-writing routing, retries and sagas on top of a message broker is repetitive.

## What it actually does
Defines a bus and a message pipeline on top of abstract contracts.
Plugs in transports (RabbitMQ, Azure Service Bus, SQS, SQL, Kafka) and saga persistence.
Provides a test harness and scheduling integrations.

## How it is wired
```mermaid
flowchart TD
  B["src/MassTransit"] --> A["MassTransit.Abstractions"]
  C["src/Transports"] --> B
  D["src/Persistence"] --> B
  E["MassTransit.TestFramework"] --> B
  F["MassTransit.Tests"] --> E
```

## Trying it
```bash
git clone https://github.com/MassTransit/MassTransit.git
dotnet build
```

## Cost and gotchas
Apache-2.0 for this repository. You need the .NET 9 SDK to build and a message broker to operate.
Issues are reserved for confirmed bugs.

## What it is not
Not a message broker: it relies on the ones listed above.
Not usable outside .NET.

## Alternatives
No alternative named in the README.

## For you
Skip it for data or Python MLOps: relevant only if your models are served within a .NET architecture.
