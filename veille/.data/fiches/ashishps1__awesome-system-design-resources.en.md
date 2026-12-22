# ashishps1/awesome-system-design-resources

> **Resource list** for learning system design and preparing for interviews.

## The problem
Distributed systems concepts are scattered across articles, videos and papers.

## What it actually does
Sorts links by theme: concepts, networking, databases, caching, asynchronous, architectures.
Offers interview problems by difficulty, books, channels and seminal articles.
Adds small Java and Python examples: load balancing, rate limiting, consistent hashing.

## How it is wired
Simplified diagram based on the repository structure.
```mermaid
flowchart TD
  R["README.md"] --> L["liens externes"]
  R --> D["diagrams/system-design-github.png"]
  J["implementations/java"] --> LB["load balancing"]
  P["implementations/python"] --> RL["rate limiting"]
  J --> CH["consistent hashing"]
  P --> CH
```

## Trying it
No documented command: read the README and open the links.

## Cost and gotchas
Free, but several links lead to the author's newsletter and courses, whose access may differ.

## What it is not
Not an application nor a standalone course. The examples are teaching material, with no server, tests or persistence.

## Alternatives
None named in the README.

## For you
Worth watching: useful for consolidating caching, message queues and replication before sizing a pipeline or going through an interview.
