# spring-projects/spring-batch

> **Java batch processing framework** for enterprise applications in the Spring ecosystem.

## The problem
Hand-writing reliable bulk processing, split into steps and tracked, is repetitive.

## What it actually does
A job is made of steps that read, transform and write data.
`spring-batch-core` orchestrates, `spring-batch-infrastructure` provides readers and writers.
Integration, test and sample modules.
A guide shows an ETL from a flat file to a relational database.

## How it is wired
```mermaid
flowchart TD
  POM["pom.xml"] --> CORE["spring-batch-core"]
  CORE --> INFRA["spring-batch-infrastructure"]
  INTEG["spring-batch-integration"] --> CORE
  TEST["spring-batch-test"] --> CORE
  SAMP["spring-batch-samples"] --> CORE
```

## Trying it
```bash
git clone git@github.com:spring-projects/spring-batch.git
cd spring-batch
./mvnw package
./mvnw verify
```

## Cost and gotchas
Java 17 or later to use it, JDK 22 or later to build the project.
Some integration tests need Docker.

## What it is not
Not a workflow scheduler or a distributed compute engine according to the README.
No more support on StackOverflow since January 2026.

## Alternatives
No alternative named in the README.

## For you
Skip for a Python stack; worth knowing only if you inherit existing Java ETLs.
