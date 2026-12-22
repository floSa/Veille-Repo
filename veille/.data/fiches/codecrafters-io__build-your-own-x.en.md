# codecrafters-io/build-your-own-x

> **Index of tutorials** for rebuilding technologies yourself, aimed at developers who are learning.

## The problem
Using a tool does not teach you how it works. Guides to reimplement it are scattered across the web and hard to sort by topic.

## What it actually does
A README that sorts external step-by-step guides by technology: database, Git, Docker, shell, neural network, language model, diffusion, RAG, and others.
Each entry states the language used and sometimes the video format.
No executable code in the repository, going by the described architecture.

## How it is wired
```mermaid
flowchart TD
  learner(("Learner")) -->|parcourt| catalog["README.md"]
  catalog --> ai["AI Model"]
  catalog --> nn["Neural Network"]
  catalog --> db["Database"]
  catalog --> search["Search Engine"]
  ai --> guides["External guides"]
  db --> guides
```

## Trying it
No command documented: you open the README and follow a link.

## Cost and gotchas
Free. The guides are hosted elsewhere: their quality, freshness and link validity vary.

## What it is not
It is neither a structured course nor a code library. No licence is declared, so reuse of the content is not explicitly allowed.

## Alternatives
No comparable alternative repository named in the README.

## For you
Bookmark it: the neural network, LLM and RAG sections give exercises for understanding what you already use as a black box.
