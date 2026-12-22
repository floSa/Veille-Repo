# apache/storm

> **Distributed computation engine** for processing data streams in real time.

## The problem
Processing a continuous stream across several machines requires handling distribution, failure recovery and connectors.

## What it actually does
Based on the code: topologies written with `storm-client` or Flux (YAML) are executed by `storm-server`.
Kafka, HDFS and Redis connectors.
Components possible in Python, Ruby or JavaScript.
Web monitoring interface.

## How it is wired
```mermaid
flowchart TD
  FLUX["flux-core"] --> CL["storm-client"]
  MULTI["storm-multilang"] --> CL
  KAFKA["storm-kafka-client"] --> CL
  CL --> SRV["storm-server"]
  SRV --> WEB["storm-webapp"]
  EX["storm-starter"] --> CL
```

## Trying it
```bash
mvn javadoc:javadoc -Dnotimestamp=true
cd docs
jekyll serve -w
```
These commands only generate the documentation site; running Storm is not documented in this README.

## Cost and gotchas
Free (Apache-2.0). Real requirement: Java, Maven and a cluster to operate; Jekyll and Ruby for the documentation.

## What it is not
The provided README describes the website, not the engine's installation.
It is not a message broker: Kafka stays separate.

## Alternatives
None named in the README.

## For you
Keep an eye on it for existing systems: worth knowing if you inherit a Storm pipeline, not to be chosen without comparison.
