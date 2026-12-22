# xiaoshengxianjun/51mazi

> **Desktop software** for novel writing with worldbuilding tools and AI assistance.

## The problem
A novelist scatters manuscript, character sheets, maps and timeline across several tools.

## What it actually does
TipTap editor, multi-book management with password, canvas maps, relationship graphs, timeline, glossary, name generator.
DeepSeek polishes and continues the text; Tongyi Wanxiang generates covers, portraits and scenes. One module downloads novels from web sources.

## How it is wired
```mermaid
flowchart TD
  REND["src/renderer (Vue 3)"] --> PRE["src/preload/index.js"]
  PRE --> MAIN["src/main/index.js"]
  MAIN --> TRASH["src/main/trash.js"]
  EB["electron-builder.yml"] --> UPD["dev-app-update.yml"]
  REL["scripts/release.js"] --> EB
```

## Trying it
```bash
npm install
npm run dev
npm run build:linux
```

## Cost and gotchas
Free application; the AI features require your DeepSeek and Tongyi keys, billed per use. Interface and documentation mostly in Chinese.

## What it is not
Not entirely local: the selected text goes to the AI APIs when you use them.
Downloading novels raises rights questions, which the README leaves to the user.

## Alternatives
- None cited in the README.

## For you
Skip: an author's tool, the AI integration is limited to API calls with no technique to reuse.
