# evolutionary-architecture/evolutionary-architecture-by-example

> Course by example on the evolution of a .NET architecture, for developers and architects.

## The problem
Most examples praise a single architecture, or stay too simple or too heavy.
There are few guideposts for knowing when to change structure.

## What it actually does
Evolves a gym application, Fitnet, across four chapters.
A single project in vertical slices, then separate modules, then extraction of a microservice.
Ends with tactical DDD, with an architecture decision log.
Each chapter is a standalone project in C# and .NET 9.

## How it is wired
```mermaid
flowchart TD
  C1["Chapter-1-initial-architecture"] --> C2["Chapter-2-modules-separation"]
  C2 --> C3["Chapter-3-microservice-extraction"]
  C3 --> C4["Chapter-4-applying-tactical-domain-driven-design"]
  CT["Fitnet.Contracts"] --> C3
  CM["Fitnet.Common"] --> C3
```

## Trying it
No documented command in this README: each chapter has its own launch README.

## Cost and gotchas
Free. The real requirement is .NET 9; Docker is among the platforms used.
Start with chapter 1, the following ones assume the previous ones are understood.

## What it is not
Not a template ready to copy into production: the authors ask you to adapt the choices to your context.
The frontend choice and logging are left to the reader.

## Alternatives
No alternative repository named in the README.

## For you
The approach (splitting by subdomains, extracting at the right time) carries over to ML platforms, but the .NET code limits reuse.
