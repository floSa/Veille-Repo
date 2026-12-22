# apache/commons-lang

> **Java utilities** complementing `java.lang`, for any developer on the Java virtual machine.

## The problem
The JDK leaves out common manipulations on strings, numbers or reflection.

## What it actually does
Utility classes that complement the `java.lang` packages.
Tested on the LTS JDKs 8, 11, 17, 21 and 25, targets Java 8.
Available on Maven Central as `commons-lang3`.
Quality checked with PMD and SpotBugs.

## How it is wired
```mermaid
flowchart TD
  POM["pom.xml"] --> MAIN["src/main/"]
  POM --> TEST["src/test/"]
  TEST --> MAIN
  CONF["pmd-ruleset.xml"] --> POM
  POM --> ASM["src/assembly/bin.xml"]
  POM --> SITE["src/site/site.xml"]
```

## Trying it
```bash
mvn
mvn clean site -Dcommons.jacoco.haltOnFailure=false -Pjacoco
```

## Cost and gotchas
Free, Apache-2.0. Requires Java, and Maven to build from source.
Moving from version 2.x to 3.x requires a migration.

## What it is not
Not an application framework, only utility functions.
Nothing for Python.

## Alternatives
No alternative named in the README.

## For you
Skip if your stack is Python; it only matters in JVM code, for example Spark jobs in Java.
