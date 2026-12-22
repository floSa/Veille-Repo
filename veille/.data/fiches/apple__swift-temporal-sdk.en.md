# apple/swift-temporal-sdk

> **Swift SDK to write durable workflows and activities executed by a Temporal server.**

## The problem
Long-running processes must survive failures, resume and retry without hand-written recovery code.

## What it actually does
Provides `@Workflow` and `@Activity` macros, a worker that runs the code and a client that starts workflows. Also covers scheduling, replay, tests and observability. Works on Linux, macOS and iOS.

## How it is wired
```mermaid
flowchart TD
  DEV["Workflows et activités"] --> WORKER["TemporalWorker.swift"]
  WORKER --> STATE["WorkflowStateMachineStorage.swift"]
  WORKER --> ACT["ActivityWorker.swift"]
  CLIENT["TemporalClient.swift"] --> SERVER["Serveur Temporal"]
  STATE --> CONV["DataConverter.swift"]
  REPLAY["WorkflowReplayer.swift"]
```

## Trying it
```bash
swift build
swift test
temporal server start-dev
cd Examples/Greeting
swift run GreetingExample
```

## Cost and gotchas
Swift 6.2+ and, on Mac, macOS 15+. A Temporal server and its CLI are needed to run anything.

## What it is not
It is not the Temporal server. It is not a ready-to-use data pipeline orchestrator.

## Alternatives
None named in the README.

## For you
Skip, unless you have a Swift backend, since Temporal is usually used from Python in data and AI pipelines.
