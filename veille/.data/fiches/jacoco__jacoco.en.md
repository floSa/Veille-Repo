# jacoco/jacoco

> **Java code coverage tool**, for teams that want to measure their tests.

## The problem
Without measurement, you do not know which parts of the code the tests never execute.

## What it actually does
A runtime agent instruments the bytecode, the core analyzes the collected data.
Produces HTML, XML or CSV reports.
Integrates through a Maven plugin, Ant tasks or a command line.

## How it is wired
```mermaid
flowchart TD
  AG["org.jacoco.agent.rt"] --> CORE["org.jacoco.core"]
  CORE --> REP["org.jacoco.report"]
  MVN["jacoco-maven-plugin"] --> AG
  MVN --> REP
  ANT["org.jacoco.ant"] --> REP
  CLI["org.jacoco.cli"] --> REP
```

## Trying it
No command documented in the README; it points to the Maven, Ant and CLI pages.

## Cost and gotchas
Free, JVM only. The README announces the Eclipse Public License, which GitHub does not identify.

## What it is not
High coverage does not prove that the tests verify anything.

## Alternatives
None named in the README.

## For you
Useful only if you have Java or Scala code to test; useless for Python.
