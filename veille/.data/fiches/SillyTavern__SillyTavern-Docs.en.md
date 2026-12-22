# SillyTavern/SillyTavern-Docs

> **Documentation for SillyTavern, a local chat interface for language models.**

## The problem
SillyTavern offers many settings, with a steep learning curve.

## What it actually does
Guides installation, getting started, API connections, character cards, prompts, world info, extensions and contributing.
The site is built with Retype.

## How it is wired
```mermaid
flowchart TD
  A["readme.md"] --> B["Installation/index.md"]
  B --> C["quick-start.md"]
  C --> D["API_Connections"]
  C --> E["Characters"]
  E --> F["Prompts"]
  F --> G["worldinfo.md"]
  K["retype.yml"] --> A
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free documentation (AGPL-3.0). The application requires Node 20+ and an LLM backend, local or paid.
For local inference, an NVIDIA 3000-series GPU with 6 GB is advised.

## What it is not
Not the application itself, and SillyTavern does not provide a model.

## Alternatives
- TavernAI: the original project SillyTavern came from.

## For you
Skip for work, but the pages on built-in RAG and world info illustrate context management.
