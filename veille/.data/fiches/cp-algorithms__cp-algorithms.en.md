# cp-algorithms/cp-algorithms

> **Encyclopedia of algorithms** and data structures for competitive programming.

## The problem
Detailed explanations of many algorithms were mostly available in Russian, on e-maxx.ru.

## What it actually does
Translates and extends those articles: algebra, graphs, geometry, strings, data structures.
The site is assembled with MkDocs and published on cp-algorithms.com.
Code snippets are extracted from the articles, then compiled and tested.
New articles are dated in the README.

## How it is wired
```mermaid
flowchart TD
  art["src/graph, src/algebra"] --> mk["mkdocs.yml"]
  nav["src/navigation.md"] --> mk
  mk --> fb["firebase.json"]
  sh["test/test.sh"] --> ext["test/extract_snippets.py"]
  ext --> art
  sh --> tst["test/test_dijkstra.cpp"]
```

## Trying it
No command documented: the content is read at https://cp-algorithms.com/.

## Cost and gotchas
Free and without ads. CC-BY-SA-4.0 licence: any reuse requires attribution and share-alike.

## What it is not
Not a library to import: articles with illustrative code.
Not a machine learning course; the angle is programming contests.

## Alternatives
- e-maxx.ru/algo: the original source, in Russian (a site, not a repository).

## For you
A good reference to consult when a graph or dynamic programming problem comes up, or before a technical interview; nothing to install.
