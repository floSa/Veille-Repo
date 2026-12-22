# uber/uForwarder

> **A Kafka-to-consumers proxy** over gRPC, for teams running asynchronous queues at large scale.

## The problem
With Kafka, parallelism is limited by partitions and one blocking message delays the queue.

## What it actually does
Reads Kafka and pushes messages to consumers over gRPC, out of order, at least once.
Adds a retry queue, dead-letter queue, rate control and head-of-line blocking detection.
A controller and workers are launched from the same image.

## How it is wired
```mermaid
flowchart TD
  A["uforwarder/src"] --> B["uforwarder-core/src"]
  B --> C["idl/src protos"]
  D["uforwarder-client/src"] --> C
  E["sample-consumer/src"] --> D
  B --> F["instrumentation/src"]
  G["uforwarder-image Dockerfile"] --> A
```

## Trying it
```bash
./gradlew jar
./gradlew test
cd uforwarder-image/build/docker
docker build -t uforwarder:latest .
./gradlew uforwarder-sample-consumer:bootRun
```

## Cost and gotchas
Java 11+, Docker 24+, Kafka 2.8+ and ZooKeeper 3.4+. No license declared, to be clarified before any use.

## What it is not
It is not a broker and it guarantees neither ordering nor exactly-once delivery.

## Alternatives
None named in the README.

## For you
Worth watching for slow inference task queues on Kafka, but the missing license blocks adoption.
