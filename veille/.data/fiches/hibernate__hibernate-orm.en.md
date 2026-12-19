# hibernate/hibernate-orm

> Object-relational mapping for Java, an implementation of Jakarta Persistence, for JVM developers.

## The problem
Hand-writing the SQL and the synchronization between Java objects and relational tables is repetitive and fragile.

## What it actually does
Exposes relational data as typed objects, synchronizes in-memory changes with the database, honors ACID transactions and handles temporal data, auditing and multi-tenancy. The code shows a query engine, per-database dialects, a query cache and connection providers (Agroal, C3P0).

## How it is wired
```mermaid
flowchart TD
  APP["Java application"] --> QA["QueryEngine.java"]
  QA --> QE["Query engine"]
  QE --> DT["Dialect translators"]
  DT --> DB["Relational database"]
  SF["Session factory builder"] --> EV["EventEngine.java"]
  CP["Agroal et C3P0 providers"] --> DB
```

## Trying it
```bash
./gradlew test
./db.sh postgresql
./gradlew test -Pdb=postgresql
```

## Cost and gotchas
Free. To build: JDK 25 minimum (Java 17 bytecode), Gradle via wrapper; tests against other databases go through podman or docker.

## What it is not
Not a data analysis tool: it is an application persistence layer in Java. The README commands are for building the project, not for using it.

## Alternatives
No alternative named in the README.

## For you
Ignore: a Java ORM, outside your Python stack; the useful equivalent on the data side would be a Python ORM.
