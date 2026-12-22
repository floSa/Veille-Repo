# rohitpotato/svelte-command-palette

> **Keyboard command palette with fuzzy search for Svelte application developers.**

## The problem
Building an accessible `Ctrl+K`-style palette takes time.
You have to handle search, shortcuts, focus and mobile.

## What it actually does
Svelte 5 component fed by a list of actions, with fuzzy search via Fuse.js.
Handles shortcuts, groups, icons, conditional actions and a custom empty state.
Store methods open, close or replay actions from anywhere.

## How it is wired
```mermaid
flowchart TD
  IDX["src/lib/index.ts"] --> PAGE["src/routes/+page.svelte"]
  KEYS["src/tinykeys.d.ts"] --> IDX
  THEME["src/store/themeStore.ts"] --> PAGE
  GEN["generateDocSnippets.js"] --> SNIP["command-palette.txt"]
  SNIP --> PAGE
  PW["playwright.config.ts"] --> SPEC["tests/command-palette.spec.ts"]
  SPEC --> PAGE
```

## Trying it
```bash
npm install svelte-command-palette
git clone https://github.com/rohitpotato/svelte-command-palette.git
npm install
npm run dev
npm test
```

## Cost and gotchas
Free. Version 2 requires Svelte 5 and breaks the API; for Svelte 3 or 4, install `svelte-command-palette@1.2.1`.

## What it is not
It is not usable outside Svelte.
The actions and their effect remain entirely to be written.

## Alternatives
None cited in the README.

## For you
Skip unless you write a front end in Svelte: it is a UI component unrelated to data or AI work.
