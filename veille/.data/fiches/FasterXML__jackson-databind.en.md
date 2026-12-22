# FasterXML/jackson-databind

> **Binding between Java objects and JSON**, with a tree model, for JVM developers.

## The problem
Reading and writing JSON by hand in Java, field by field, is verbose and fragile.

## What it actually does
`ObjectMapper` converts JSON to objects and back, or to a `JsonNode` tree, with streaming reads.
Annotations control names, ignored fields, constructors and builders.
Version 3.1 can collect several deserialisation errors at once.

## How it is wired
```mermaid
flowchart TD
  MV["mvnw"] --> POM["pom.xml"]
  POM --> MAIN["src/main"]
  TEST["src/test"] --> MAIN
  J21["src/test-jdk21"] --> MAIN
  MAIN --> DOC["docs/javadoc"]
  RN["release-notes/VERSION"] --> MAIN
```

## Trying it
No documented command. The Maven dependency is `tools.jackson.core:jackson-databind`.

## Cost and gotchas
Java required: JDK 8 for 2.x, JDK 17 for 3.x. Moving to 3.x changes the Java package and makes builders mandatory; Android SDK 34 minimum in 3.0.

## What it is not
Not limited to JSON, but other formats require their own parsers. No interest in Python.

## Alternatives
None named in the README.

## For you
Keep in mind if a data pipeline goes through the JVM (Spark, Kafka): it is the JSON building block to know, useless otherwise.
