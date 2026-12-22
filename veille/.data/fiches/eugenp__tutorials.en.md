# eugenp/tutorials

> **Collection of small tutorials** on Java and Spring, for developers in that ecosystem.

## The problem
Finding an isolated, compiling Java example on a specific point of Spring takes time.

## What it actually does
Many independent modules, each focused on one topic, mostly Spring, Boot and Security.
Maven profiles split them by JDK version and type of tests.
One module covers Spring AI.

## How it is wired
```mermaid
flowchart TD
  P["pom.xml"] --> C["core-java-modules"]
  P --> A["algorithms-modules"]
  P --> B["spring-boot-modules"]
  P --> D["persistence-modules"]
  P --> AI["spring-ai-modules"]
  J["Jenkinsfile"] --> P
```

## Trying it
```bash
mvn clean install -Pparents
mvn clean install
mvn spring-boot:run
```

## Cost and gotchas
Java and Maven required, with several JDKs depending on the module. Cloning is heavy; the README advises enlarging the git buffer.

## What it is not
Not a progressive course: the structured courses are separate offers promoted in the README.

## Alternatives
None named in the README.

## For you
Skip: Java and Spring ecosystem, open only if an integration requires it.
