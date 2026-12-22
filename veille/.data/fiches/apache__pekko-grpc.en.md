# apache/pekko-grpc

> **Streaming gRPC servers and clients** on Apache Pekko Streams, for Java and Scala.

## The problem
Plugging gRPC into a Pekko application means generating and wiring the code by hand.

## What it actually does
From proto files, generates models, `Source` interfaces, server-side Pekko HTTP routes and clients. sbt, Maven and Gradle plugins. The client is based on grpc-netty-shaded.

## How it is wired
```mermaid
flowchart TD
  SBT["sbt-plugin"] --> CG["codegen"]
  MVN["maven-plugin"] --> CG
  CG --> TW["templates Twirl"]
  TW --> SCALA["runtime scaladsl"]
  TW --> JAVA["runtime javadsl"]
  SCALA --> INT["internal Codecs"]
  TEST["interop-tests"] --> SCALA
```

## Trying it
```bash
sbt compile
sbt test
sbt publishLocal
```

## Cost and gotchas
JDK 17+ and sbt; Maven and Gradle to test their plugins. The APIs and plugins may still change.

## What it is not
It is not a standalone server nor a gRPC library for Python.

## Alternatives
No alternative named in the README.

## For you
Skip unless you run Scala services on Pekko; to serve models in Python, native gRPC is enough.
