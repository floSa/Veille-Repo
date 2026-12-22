# apache/struts

> **Java MVC web framework** from the Apache foundation for enterprise applications.

## The problem
Mixing data access, rendering and control in pages makes a large web application hard to maintain.

## What it actually does
Maps a URI to a request handler, then forwards to a response resource.
Provides a tag library for server-side forms.
Extends through plugins (tiles, convention, json, rest).

## How it is wired
```mermaid
flowchart TD
  POM["pom.xml"] --> PARENT["parent/pom.xml"]
  PARENT --> BOM["bom/pom.xml"]
  BOM --> CORE["core/src/ moteur MVC"]
  CORE --> PLUG["plugins/"]
  CORE --> BOOT["boot/ Spring Boot"]
  PLUG --> SHOW["apps/showcase/"]
```

## Trying it
No command documented in the README; see the project site.

## Cost and gotchas
Java and Maven ecosystem. Read the security guide before any deployment.
Struts 1.x no longer receives fixes.

## What it is not
It is not a component framework nor a front-end framework.
It is not meant for starting a new project in Struts 1.

## Alternatives
Wicket: for building server-side components.
Tapestry: same component-based approach.

## For you
Skip, since enterprise Java web development is outside your Python and ML scope.
