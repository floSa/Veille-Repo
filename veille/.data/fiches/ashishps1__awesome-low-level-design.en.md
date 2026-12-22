# ashishps1/awesome-low-level-design

> **Teaching collection** on object-oriented design and concurrency, to prepare for technical interviews.

## The problem
Object-oriented design concepts are scattered across books and blogs.
Practising on interview problems requires statements and worked solutions.

## What it actually does
Covers OOP basics, SOLID principles, design patterns, UML and concurrency.
Offers problems ranked from easy to hard, with solutions in several languages.
Each solution is self-contained, in memory, with a demo entry point.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> O["oop/"]
  R --> P["design-patterns/"]
  R --> Q["problems/"]
  Q --> S["solutions/"]
  S --> PY["solutions/python"]
  S --> JA["solutions/java"]
```

## Trying it
No documented command: read the README and browse the folders.

## Cost and gotchas
Free, but the linked courses on AlgoMaster.io are a product of the author's.
The GPL-3.0 license applies to reused code.

## What it is not
Not a library nor a reference architecture: interview examples, with no database or services.
No distributed system design.

## Alternatives
- Awesome Design Patterns: list dedicated to patterns, cited as a resource.

## For you
Worth watching: a good refresher on design in Python for an interview, without bringing anything to putting models into production.
