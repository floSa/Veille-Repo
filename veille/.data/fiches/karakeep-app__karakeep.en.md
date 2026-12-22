# karakeep-app/karakeep

> **Self-hosted manager** for bookmarks, notes, images and PDFs with AI tagging.

## The problem
Accumulated links get lost, without preview or search, and third-party services shut down.

## What it actually does
Saves links, notes, images and PDFs with fetched titles and previews.
Full-text and semantic search, OCR, summaries and tags by LLM, including local ones via Ollama.
Archives pages and videos, imports RSS feeds and other services.
Browser extensions, mobile apps, REST API and CLI.

## How it is wired
```mermaid
flowchart TD
  W["apps/web"] --> T["packages/trpc"]
  M["apps/mobile"] --> T
  E["browser-extension"] --> T
  T --> D["packages/db"]
  K["apps/workers"] --> D
  K --> P["packages/plugins"]
```

## Trying it
No command documented in the README: see the installation documentation, or the read-only demo.

## Cost and gotchas
Self-hosted is free; paid cloud offering. Meilisearch and a crawling browser on top.
OpenAI calls are at your expense, unless you use Ollama. 735 open issues.

## What it is not
Not a vector database nor a RAG system.
Server management and backups remain your job.

## Alternatives
- Linkwarden: focused on links and shared collections.
- memos: quick notes, without link archiving.
- Wallabag: established read-it-later.

## For you
A good choice for centralising your technology watch with tagging by a local model, without depending on a third-party service.
