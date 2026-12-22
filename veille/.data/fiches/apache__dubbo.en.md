# apache/dubbo

> **RPC and web framework** for building microservices, mostly in Java.

## The problem
Connecting many services requires discovery, load balancing and failure handling.

## What it actually does
Communication through Triple (gRPC compatible), Dubbo2 over TCP or REST.
Consumers discover providers in a registry (Zookeeper, Nacos).
Routing, balancing, metrics, tracing and security; Spring Boot integration.

## How it is wired
```mermaid
flowchart TD
  CO["consommateur RPC"] --> P["protocoles RPC"]
  P --> PR["ServerService.java"]
  CO --> D["découverte"]
  D --> R["registre"]
  CL["invocation cluster"] --> RT["RouterChain.java"]
  CL --> LB["répartition de charge"]
```

## Trying it
No command documented in the README: it points to an online getting-started guide.

## Cost and gotchas
Java (JDK 1.8 to 21 for 3.3) required. A registry is needed for discovery, to be operated yourself. The 2.x versions are end of life.

## What it is not
Not a turnkey service mesh nor an inference tool. Other languages are separate implementations.

## Alternatives
None named in the README.

## For you
Skip: unless you have an existing Java platform, it brings nothing for serving models in Python.
