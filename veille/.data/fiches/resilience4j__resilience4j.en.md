# resilience4j/resilience4j

> Java fault-tolerance library: circuit breaker, retry, rate limiter, bulkhead.

## The problem
A slow or failing remote service propagates the failure to its callers if nothing cuts, limits or replays the call.

## What it actually does
Provides composable decorators around a function: CircuitBreaker, RateLimiter, Bulkhead, Retry, TimeLimiter, Cache, with fallback. Each pattern emits consumable events, and modules exist for Spring Boot, Feign, RxJava and Reactor.

## How it is wired
```mermaid
flowchart TD
  APP["Application"] --> DEC["Decorators.java"]
  DEC --> CB["Circuit Breaker"]
  DEC --> RL["Rate Limiter"]
  DEC --> BH["Bulkhead"]
  CB --> BE["Backend Service"]
  EV["Event Consumers"] --> M["Sliding Metrics"]
```

## Trying it
```bash
# Pas de commande shell : on ajoute la dépendance resilience4j-all
# (Maven Central) puis on décore un appel en Java :
# Decorators.ofSupplier(supplier).withCircuitBreaker(cb).withRetry(retry).decorate()
```

## Cost and gotchas
Free. Resilience4j 3 requires Java 21 (missing from the prerequisites list). A separate instance per protected service is required for the circuit breaker, the bulkhead and the rate limiter.

## What it is not
Not a service mesh or a proxy: it is a library embedded in the code. The main author indicates slower responses, as their work is focused elsewhere.

## Alternatives
Hystrix: cited as a predecessor, now abandoned. Polly: the .NET equivalent that the README draws inspiration from.

## For you
Ignore for your profile: a Java library for JVM services, with no direct link to a Python data or MLOps pipeline.
