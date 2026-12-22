# jamesward/easyracer

> **Obstacle races comparing structured concurrency across languages, for developers.**

## The problem
Cancellation, timeouts and resource release are hard to compare from one language to another on toy examples.

## What it actually does
A scenario server validates eleven cases: request races, hedging, 10,000 requests, total failure.
Clients implement them in Scala, Kotlin, Java, Go, Python, Swift, Rust and others.
The table shows each one's coverage.

## How it is wired
```mermaid
flowchart TD
  zio["scala-zio client"] --> es["EasyRacerServer.scala"]
  kt["kotlin-coroutines"] --> es
  go["go-stdlib/main.go"] --> es
  py["python-aiohttp/main.py"] --> es
  ag["agent_benchmark"] --> es
  es --> et["EasyRacerServerSpec.scala"]
```

## Trying it
```bash
docker run -it -p8080:8080 ghcr.io/jamesward/easyracer --debug
```

## Cost and gotchas
Free; Docker for the server, then the toolchain of the chosen language.
Several Python clients cover only part of the scenarios.

## What it is not
Not a performance benchmark: it checks behaviors.
Not a library to import.

## Alternatives
No alternative repository named in the README.

## For you
Watch: a useful reference for writing concurrent calls to model APIs with cancellation and timeouts.
