# kanriapp/kanri

> **Desktop application** for Kanban boards, offline and without an account, for personal use.

## The problem
Online Kanban tools require an account and keep the data with a third party.

## What it actually does
Columns and cards with rich text, subtasks, due dates, tags and themes.
Stores everything in a local `.json` file, imports from Trello and exports for backup.
Built with Nuxt and Tauri for Windows, macOS and Linux.

## How it is wired
```mermaid
flowchart TD
  B["pages/index.vue"] --> C["pages/kanban"]
  C --> D["Column.vue et Card.vue"]
  C --> H["composables/useBoard.ts"]
  H --> F["stores/boards.ts"]
  F --> G["stores/tauriStore.js"]
  G --> J["src-tauri/src"]
```

## Trying it
```bash
brew install kanriapp/cask/kanri
```

## Cost and gotchas
Free. On Apple Silicon, the unsigned application requires `xattr -cr /Applications/kanri.app`.
The logo and name are not open source.

## What it is not
Not a team tool: no cloud synchronisation, and that is a deliberate choice.

## Alternatives
None named in the README apart from online Kanban services in general.

## For you
Skip for a data job: a nice little personal organisation tool, but no technical contribution to ML.
