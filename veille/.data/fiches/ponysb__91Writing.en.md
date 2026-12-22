# ponysb/91Writing

> AI-assisted novel-writing **web workshop**, in Chinese, with chapters, world-building and goals.

## The problem
Writing a long novel with a chatbot loses the consistency of characters, world and chapters.

## What it actually does
Management of novels and chapters, streaming continuation and polishing, prompt library.
World-building, analysis of imported works and tracking of word-count goals.
Vue 3 front-end application: data stays in the browser, with tracking of tokens consumed.

## How it is wired
```mermaid
flowchart TD
  R["router/index.js"] --> W["Writer.vue"]
  W --> ST["stores/novel.js"]
  W --> API["services/api.js"]
  API --> P["Fournisseur IA"]
  API --> B["billing.js"]
  ST --> L["Données du navigateur"]
  BK["BackupManager.vue"] --> L
```

## Trying it
```bash
git clone https://github.com/ponysb/91Writing.git
cd 91-writer
pnpm install
pnpm dev
```

## Cost and gotchas
An OpenAI-format API key is yours to provide; a 0.7 version also adds a paid API from the project. The README's `cd 91-writer` does not match the cloned name. Repository archived.

## What it is not
No cloud sync and no model included. A commercial version is sold separately.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: archived and in Chinese; at best a source of ideas for an assisted writing interface.
