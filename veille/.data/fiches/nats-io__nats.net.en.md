# nats-io/nats.net

> **Official .NET client for NATS distributed messaging, for C# developers.**

## The problem
Talking to a NATS server from .NET means handling protocol, reconnection and persistence.
The old `NATS.Client` is due to be abandoned.

## What it actually does
Asynchronous publish, subscribe and request-reply, plus JetStream, key-value and object stores, services.
v3 adds OpenTelemetry traces and metrics and targets .NET 8 and 10 as well as .NET Standard.
Higher-level utilities live separately, in Orbit.

## How it is wired
```mermaid
flowchart TD
  CORE["NATS.Client.Core"] --> JS["NATS.Client.JetStream"]
  JS --> KV["NATS.Client.KeyValueStore"]
  JS --> OBJ["NATS.Client.ObjectStore"]
  CORE --> SVC["NATS.Client.Services"]
  EX["examples"] --> CORE
  TST["tests"] --> CORE
```

## Trying it
```bash
docker run -p 4222:4222 nats
dotnet new console -n Sub && cd Sub && dotnet add package NATS.Net
```

## Cost and gotchas
Free; a NATS server is required.
The NuGet package is `NATS.Net`, not to be confused with `NATS.Client`; .NET 6 is no longer supported.

## What it is not
Not the NATS server.
Not useful outside the .NET ecosystem.

## Alternatives
nats-io/orbit.net: a complement with higher-level abstractions, on top of this client.

## For you
Skip it unless you have a service in C#: for data and AI in Python, the NATS Python client is the right entry point.
