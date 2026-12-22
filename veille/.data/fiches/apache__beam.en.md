# apache/beam

> **A unified model for batch and streaming pipelines, runnable on Flink, Spark or Dataflow.**

## The problem
Writing the same logic twice, once for batch and once for streaming, then rewriting it when changing engines.
Maintenance doubles.

## What it actually does
You describe a `Pipeline` of `PTransform`s on `PCollection`s, bounded or not.
Java, Python and Go SDKs; a runner executes it locally, on Flink, Spark, Dataflow, Jet or Twister2.
The code also carries connectors such as BigQuery.

## How it is wired
```mermaid
flowchart TD
  PY["pipeline.py"] --> RUN["PipelineRunner.java"]
  JAVA["Pipeline.java"] --> RUN
  RUN --> DIR["Direct runner"]
  RUN --> DF["Dataflow runner"]
  RUN --> FL["Flink runner"]
  RUN --> SP["Spark runner"]
  RUN --> RES["PipelineResult.java"]
```

## Trying it
No command documented in the README; it points to the Java, Python and Go getting-started guides.

## Cost and gotchas
In production, a Flink or Spark cluster to operate, or a Google Cloud Dataflow bill.
An abstraction to learn on top of the chosen engine.

## What it is not
Not a distributed execution engine on its own.
Runners are not necessarily feature-equivalent.

## Alternatives
None cited as competitors: Flink and Spark are backends.

## For you
Keep an eye on it: relevant if you share feature logic between batch and real time, especially on Google Cloud.
