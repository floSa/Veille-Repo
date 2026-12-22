# line/armeria

> Reactive microservices **framework in Java**, handling HTTP, gRPC and Thrift, backed by LINE.

## The problem
Running REST, gRPC and Thrift side by side often requires several servers and several tooling stacks.

## What it actually does
A core provides an HTTP server and client, onto which the gRPC, Thrift, GraphQL and JSON-RPC modules plug.
Integration modules cover Spring Boot, Kotlin, Jetty, Brave tracing and OAuth2 or SAML authentication.
The `xds` modules handle Envoy-style configuration.
Retrofit, Reactive Streams and Dropwizard are mentioned.

## How it is wired
```mermaid
flowchart TD
  GRPC["grpc"] --> CORE["core/src"]
  THR["thrift"] --> CORE
  GQL["graphql"] --> CORE
  SPR["spring"] --> CORE
  XDS["xds"] --> CORE
  XDS --> API["xds-api"]
  EX["examples"] --> SPR
```

## Trying it
No documented command in the README, which points to the official site.

## Cost and gotchas
Free. Java 8 or later to use it. The README is thin; the useful documentation is on the external site.

## What it is not
It is not a service to deploy or a ready-made gateway. It is a library to embed in JVM code.

## Alternatives
No alternative named in the README; the technologies mentioned integrate with Armeria.

## For you
Keep it in mind only if your services run on the JVM; for serving Python models, it is not the right stack.
