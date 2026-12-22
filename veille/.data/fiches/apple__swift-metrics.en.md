# apple/swift-metrics

> **Standard metrics API for Swift applications and libraries, independent of the backend.**

## The problem
Each server library emits its metrics its own way, and the application cannot gather them into a single tool.

## What it actually does
Defines counters, gauges, value counters, recorders and timers.
The application picks a backend (Prometheus, StatsD, OpenTelemetry) with `MetricsSystem.bootstrap`.
Lets you rename or enrich metrics, and verify them in tests with `MetricsTestKit`.

## How it is wired
```mermaid
flowchart TD
  MET["Metrics/Metrics.swift"] --> CM["CoreMetrics/Metrics.swift"]
  CM --> MF["MappingMetricsFactory.swift"]
  CM --> WF["WithMetricsFactory.swift"]
  TM["TestMetrics.swift"] --> CM
  CT["CoreMetricsTests.swift"] --> CM
```

## Trying it
No documented command. Dependency to add to `Package.swift`:
```bash
# .package(url: "https://github.com/apple/swift-metrics.git", "1.0.0" ..< "3.0.0")
```

## Cost and gotchas
Free, Swift project required. Creating a metric per request blows up cardinality and memory.

## What it is not
It is not a monitoring system: without a backend, nothing is collected or stored. Libraries must not choose the backend.

## Alternatives
No alternative named in the README; the libraries cited are backends, not replacements.

## For you
Skip, since it is only useful for a service written in Swift, rare in data or MLOps.
