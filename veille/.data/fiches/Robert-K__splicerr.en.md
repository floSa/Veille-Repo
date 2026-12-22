# Robert-K/splicerr

> **Alternative desktop client** for the Splice sample library, without authentication.

## The problem
Browsing and dragging samples into your music software requires the official application with an account.

## What it actually does
Searches samples with suggestions, tags and sorting by popularity or tempo.
Previews waveforms and allows drag and drop.
Queries a GraphQL API from a Svelte interface in a Tauri shell.

## How it is wired
```mermaid
flowchart TD
  RT["src/routes"] --> LB["src/lib"]
  GQ["schema.graphql"] --> LB
  LB --> RS["src-tauri/src"]
  TC["tauri.conf.json"] --> RS
  VC["vite.config.js"] --> RT
```

## Trying it
```bash
git clone https://github.com/robert-k/splicerr
pnpm i
pnpm tauri dev
```

## Cost and gotchas
Tauri prerequisites (Rust) and pnpm. Accessing samples from a paid service without an account raises a rights question.
The undocumented API can change at any time.

## What it is not
Not affiliated with Splice.
No licence declared for the code.

## Alternatives
- ascpixi/Splicedd: the original project this one is a rewrite of.

## For you
Skip: a music tool of doubtful legality and unrelated to data.
