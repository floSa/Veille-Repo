# databricks/sjsonnet

> **Jsonnet interpreter in Scala, for generating large JSON or YAML configurations.**

## The problem
Evaluating large Jsonnet files with the reference implementations gets slow in a configuration pipeline.

## What it actually does
Evaluates Jsonnet on the JVM, GraalVM, Scala Native and JavaScript, on the command line or as a Java and Scala library. Caches parsing and lazy values; the standard library is written in Scala. A client-server mode reduces JVM startup time.

## How it is wired
```mermaid
flowchart TD
  MILL["build.mill"] --> SRC["sjsonnet/src"]
  SRC --> JVM["src-jvm-native"]
  SRC --> JS["src-js"]
  SRC --> CLI["sjsonnet/client"]
  JS --> PLAY["playground"]
  BENCH["bench/src"] --> SRC
```

## Trying it
```bash
chmod +x sjsonnet.jar
./sjsonnet.jar foo.jsonnet
./mill playground.start
```

## Cost and gotchas
Java required for the JAR. JVM startup adds about one second; deep recursion requires increasing the stack.

## What it is not
It is not a deployment engine: it only produces the configuration. The advertised speed gain rests on a 2023 benchmark with a warm JVM.

## Alternatives
- google/go-jsonnet: Go implementation, without a JVM.
- jrsonnet: another native implementation cited by the README.

## For you
Worth watching, since it helps if your deployment manifests are in Jsonnet and slow to generate; otherwise nothing to change.
