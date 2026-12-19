# ANDRETRIPOL/OpenGhost

> Desktop agent for Windows, macOS and Linux that runs commands and illustrates its answers with diagrams.

## The problem
Agents mostly answer in text; explaining a process or a plan requires diagrams drawn by hand.

## What it actually does
Electron agent with a home-made loop and tools (commands, files, git, web), a built-in browser with its own cursor, an engine for 43 types of editable drawings, plans checked before closing, routines, per-discussion memory. Three autonomy modes. Works with ChatGPT, OpenAI, Claude, DeepSeek, OpenRouter or a local server.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    U["Interface Electron"] --> A["Boucle d'agent"]
    A --> T["Outils commandes fichiers git"]
    A --> B["Navigateur intégré"]
    A --> M["Modèle fournisseur"]
    A --> D["Moteur de dessins"]
```

## Trying it
```
npm ci
npm start
npm run dist
```

## Cost and gotchas
Node 22 required to build. Tokens are billed by your provider. The "Full access" mode has no validation: avoid it outside a sandbox. The browser acts inside your logged-in accounts.

## What it is not
Not a reusable agent framework. Plan checks do not guarantee the correctness of results.

## Alternatives
No named alternative; it presents itself as an agent written from scratch.

## For you
Worth watching: an original visual agent, but young, maintained by one person, and with a browser that acts inside your accounts.
