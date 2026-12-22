# spring-cloud/spring-cloud-gateway

> **Java API gateway** on Spring, to route and filter microservice traffic.

## The problem
Without a gateway, each service reimplements routing, headers and circuit breaking.

## What it actually does
Routes by path, method, header or host, with filters on requests and responses, configuration or API, and service discovery. Two engines: reactive (WebFlux) and servlet (WebMVC).

## How it is wired
```mermaid
flowchart TD
  A["starter-gateway-server-webflux"] --> WF["server-webflux"]
  B["starter-gateway-server-webmvc"] --> WM["server-webmvc"]
  PX["proxyexchange-webflux"] --> WF
  IT["integration-tests"] --> WF
  DEP["dependencies BOM"] --> POM["pom.xml"]
  POM --> WF
  POM --> WM
```

## Trying it
```bash
./mvnw install
```

## Cost and gotchas
Java 17, Spring Boot 3 and Spring Framework 6 required. Some tests need Docker (Redis).

## What it is not
Not a standalone proxy ready to configure like a server: it is a building block in a Spring application.

## Alternatives
No alternative named in the README.

## For you
Watch: relevant if your models are exposed behind a Java system; otherwise a language-independent gateway fits better.
