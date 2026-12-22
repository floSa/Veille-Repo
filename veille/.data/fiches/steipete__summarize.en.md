# steipete/summarize

> **Tool that extracts and summarises** pages, files, videos and podcasts, in the terminal or browser.

## The problem
Getting clean text out of a page or video before summarising it takes several cobbled-together tools.

## What it actually does
Extracts content (Readability, subtitles, local or remote transcription), with JSON output.
Summarises via APIs, Ollama, OpenRouter or authenticated coding CLIs.
Captures slides from videos with optional OCR.
Chrome and Firefox extensions; `@steipete/summarize-core` library.

## How it is wired
```mermaid
flowchart TD
  RUN["src/run"] --> APP["src/application"]
  EXT["apps/chrome-extension"] --> DMN["src/daemon"]
  DMN --> APP
  APP --> CORE["packages/core"]
  APP --> LLM["src/llm"]
  APP --> CACHE["cache-database.ts"]
```

## Trying it
```bash
npx -y @steipete/summarize --version
npm install --global @steipete/summarize
summarize "https://example.com" --extract --plain
summarize "https://example.com" --cli codex
```

## Cost and gotchas
Free (MIT); extraction works without a key, summarising consumes your API or subscription. Node 24 minimum via npm; `ffmpeg`, `yt-dlp` and `tesseract` optional.

## What it is not
It is not a model: summary quality depends on the chosen provider.
Project created in late 2025, carried by one person.

## Alternatives
None named in the README.

## For you
Adopt for monitoring: clean extraction in one command, reusable in a pipeline thanks to JSON.
