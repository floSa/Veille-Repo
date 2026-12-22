# apple/swift-distributed-tracing

> **Common distributed tracing API in Swift, for library authors and server services.**

## The problem
Without a common interface, each Swift library would have to be instrumented separately for each tracing tool.

## What it actually does
Provides the Tracer and Instrument types. Libraries instrument their code once, and a concrete tracer is plugged in at startup. Context propagates via ServiceContext. An in-memory tracer is used for tests; swift-otel exports to OpenTelemetry.

## How it is wired
```mermaid
flowchart TD
  EX["Samples/Dinner main.swift"] --> WT["WithTracer.swift"]
  WT --> TP["TracerProtocol.swift"]
  TP --> SP["SpanProtocol.swift"]
  TP --> SYS["InstrumentationSystem.swift"]
  SYS --> MUX["MultiplexInstrument.swift"]
  MEM["InMemoryTracer.swift"] --> TP
```

## Trying it
No command documented in the README, which refers to the reference documentation.

## Cost and gotchas
Free. You need a Swift project, and a third-party backend such as swift-otel with a collector to see the traces.

## What it is not
It is not a backend or an exporter: on its own, the API collects nothing.

## Alternatives
None named: swift-otel complements the API, it does not replace it.

## For you
Skip, unless you have a service in Swift, since in MLOps OpenTelemetry instrumentation is mostly done in other languages.
