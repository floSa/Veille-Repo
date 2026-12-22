# logseq/logseq-plugin-samples

> **Commented plugin examples for learning the Logseq API.**

## The problem
Starting a Logseq plugin from the API reference alone is slow.

## What it actually does
Offers independent plugins: slash commands, theme, calendar, Pomodoro timer, translator, emoji picker, IMDB film import. Each has its own folder and README.

## How it is wired
```mermaid
flowchart TD
  RD["README.md"] --> HW["hello-world/index.js"]
  HW --> API["SDK @logseq/libs"]
  SC["slash-commands/index.js"] --> API
  JC["journals-calendar/App.vue"] --> API
  QP["query-playground/App.svelte"] --> API
  TP["logseq.mustache"] --> CSS["base16-themes/css"]
```

## Trying it
```bash
git clone https://github.com/logseq/logseq-plugin-samples
npm install && npm run build
```

## Cost and gotchas
Node, npm and Logseq Desktop in developer mode. Keeping `@logseq/libs` up to date avoids load failures. The IMDB example only works with DB graphs.

## What it is not
It is not a set of finished plugins for daily use, nor the full API documentation.

## Alternatives
None cited in the README.

## For you
Skip it unless you use Logseq for your notes and want to extend it.
