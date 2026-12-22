# App-vNext/Polly

> **Resilience for .NET**: retries, circuit breaker, timeouts and rate limiting.

## The problem
Network calls fail intermittently and can block the whole application.

## What it actually does
You compose a pipeline of strategies (retry, circuit breaker, fallback, hedged requests, timeout, limiter) and then run your code inside it.
Dependency injection integration and telemetry via `Polly.Extensions`.
Fault injection included.

## How it is wired
```mermaid
flowchart TD
  CORE["Polly.Core"] --> EXT["Polly.Extensions"]
  CORE --> RL["Polly.RateLimiting"]
  CORE --> LEG["Polly ancienne API"]
  T["Polly.Core.Tests"] --> CORE
  SM["samples"] --> CORE
```

## Trying it
```sh
dotnet add package Polly.Core
dotnet add package Polly.Extensions
```

## Cost and gotchas
.NET project. A fee of USD 20 per month is asked of companies earning at least USD 20,000 from a product that directly references the next major version.

## What it is not
Not a Python library.
The timeout assumes code that honors cancellation.

## Alternatives
Microsoft.Extensions.Resilience: builds on Polly, without the fee.

## For you
Skip it: reserved for .NET, even if the resilience patterns apply to your LLM calls.
