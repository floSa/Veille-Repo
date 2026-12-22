# yvoronoy/awesome-english

> **List of resources** for learning English by skill, at all levels.

## The problem
Learning resources are scattered and of uneven quality.

## What it actually does
Categorizes podcasts, radio, sites, channels, books, writing tools, grammar, vocabulary, tests and courses.
Describes methods: comprehensible input, shadowing, sentence mining, extensive reading.
Suggests ways to use LLMs for practice.
A script generates redirect pages to track clicks.

## How it is wired
```mermaid
flowchart TD
  MD["readme.md"] --> SCR["generate-tracked-links.mjs"]
  MAP["link-map.json"] --> SCR
  SCR --> ANKI["go/anki/index.html"]
  SCR --> NPR["go/npr/index.html"]
  HEAD["_includes/head-custom.html"] --> ANKI
```

## Trying it
No command documented: you read the list.

## Cost and gotchas
The list is free, but several listed services are paid or time-limited trials.
Some links go through tracking pages.

## What it is not
Not a structured course or an evaluation of the resources.
The list contains recent, little-proven products.

## Alternatives
No alternative repository named in the README.

## For you
Worth watching: the tech podcasts and LLM uses can help you work on professional English, unrelated to the job itself.
