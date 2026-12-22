# 1weiho/open-slide

> A React **presentation framework**, designed to be written by a coding agent.

## The problem
Agents are bad at producing classic slide files.
Touching up the result then means describing everything again.

## What it actually does
Each page is a React component on a 1920 × 1080 canvas.
A panel drives Claude Code or Codex from the browser, with the current selection.
Comments in the code, visual editor, presenter mode.
Exports to HTML, PDF and PPTX.

## How it is wired
```mermaid
flowchart TD
  CLI["packages/cli : init"] --> CORE["packages/core : runtime et Vite"]
  SK[".claude/skills"] --> CORE
  CORE --> DEMO["apps/demo"]
  CORE --> WEB["apps/web"]
  CORE --> EXP["Export HTML, PDF, PPTX"]
```

## Trying it
```bash
npx @open-slide/cli init my-deck
cd my-deck
npm run dev
```

## Cost and gotchas
Free; the panel uses your existing Claude Code or Codex subscription or access.
Project created in April 2026: consider the API as moving.

## What it is not
Not a standalone generator: without an agent, you write React.
The fidelity of the PPTX export is not documented.

## Alternatives
None named in the README.

## For you
Watch it: worth testing to produce decks with your agent, but still young and carried by one person.
