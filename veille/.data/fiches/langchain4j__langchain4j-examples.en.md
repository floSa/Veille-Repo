# langchain4j/langchain4j-examples

> **Java examples** of LLM applications with LangChain4j: RAG, agents, tools, memory.

## The problem
Java developers lack concrete examples for plugging LLMs into their applications.

## What it actually does
Multi-module Maven repository: each folder is a standalone demo per provider, vector store or framework (Spring Boot, Quarkus, Helidon, Wildfly), including a customer support agent with memory, tools and RAG.

## How it is wired
```mermaid
flowchart TD
  A["pom.xml"] --> B["tutorials"]
  A --> C["rag-examples"]
  A --> D["spring-boot-example"]
  A --> E["customer-support-agent-example"]
  E --> F["CustomerSupportAgent.java"]
  F --> G["BookingTools.java"]
```

## Trying it
No documented command in the README.

## Cost and gotchas
Java and Maven required. Most examples call an LLM provider or a vector store: keys and bill are on you.

## What it is not
Not the LangChain4j library itself nor a deployment-ready application.

## Alternatives
None cited in the README.

## For you
Worth watching: useful only if you have to integrate an LLM into a Java system; in Python, pointless.
