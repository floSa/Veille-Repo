# zyronon/TypeWords

> **Web application** for learning English vocabulary by typing words and articles.

## The problem
Memorizing vocabulary by simply reading is not very active and is quickly forgotten.

## What it actually does
Follow, dictation, self-test and spelling modes, with pronunciation and examples.
Sentence-by-sentence article typing, with import and translation.
Missed words feed a review notebook.
Data stays local; the full exam lists are reserved for the official site.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.ts"] --> APP["App.vue"]
  APP --> RT["router.ts"]
  APP --> ST["src/stores"]
  APP --> PERS["IndexedDB ou localStorage"]
  APP --> DICT["public/dicts"]
  APP --> TR["API de traduction"]
```

## Trying it
```bash
git clone --depth 1 https://github.com/zyronon/TypeWords.git
pnpm install
pnpm run dev
```

## Cost and gotchas
Node required. Manual backup to switch devices. Project in early development.

## What it is not
Not a course platform, and the site's dictionaries are not all provided with the code.

## Alternatives
No alternative named in the README.

## For you
Skip it, as it is personal language practice unrelated to data or AI.
