# easyrdf/easyrdf

> **PHP library** to read, produce and query RDF data.

## The problem
Handling RDF and SPARQL in PHP without a library forces you to write parsers and queries.

## What it actually does
Loads RDF documents over HTTP into an object graph.
Parses and serializes RDF/JSON, N-Triples, RDF/XML and Turtle.
Queries triplestores with SPARQL and handles a SPARQL 1.1 Graph Store, with GraphViz rendering.

## How it is wired
```mermaid
flowchart TD
  HC["Http/Client.php"] --> GR["Graph.php"]
  FM["Format.php"] --> PA["Parser"]
  GR --> PA
  GR --> SE["Serialiser"]
  GR --> RS["Resource.php"]
  SQ["Sparql/Client.php"] --> HC
```

## Trying it
```bash
php -S localhost:8080 -t examples
```

## Cost and gotchas
Actual requirement: PHP 7.1 or later. The README announces BSD-3-Clause but GitHub does not identify it. Last push over a year old.

## What it is not
Not a triplestore: you need an external SPARQL server. Not a reasoning engine.

## Alternatives
- semsol/arc2: RDF parser usable as a complement.

## For you
Skip it: PHP, not very active; for knowledge graphs, stay on a Python stack.
