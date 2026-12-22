# vuejs-translations/docs-fr

> **French translation of the vuejs.org documentation**, a fork of vuejs/docs, for translators.

## The problem
The official documentation in English holds back some French-speaking developers.
Translating separately scatters the effort.

## What it actually does
Centralizes the translation, with a contribution guide and best practices.
The content is in Markdown in src: guide, API, tutorial and examples.
VitePress assembles the site, with Netlify and Vercel configurations present.

## How it is wired
```mermaid
flowchart TD
  G["src/guide"] --> CF[".vitepress/config.ts"]
  A["src/api"] --> CF
  T["src/tutorial"] --> CF
  EX["src/examples"] --> TH[".vitepress/theme"]
  CF --> TH
  CF --> DEP["netlify.toml et vercel.json"]
```

## Trying it
```bash
corepack enable
pnpm i
pnpm run dev
```

## Cost and gotchas
Node v20 or newer; pnpm recommended. Check the license before reusing texts.

## What it is not
It is not the Vue framework.
It is not the original official documentation, which is vuejs/docs.

## Alternatives
- vuejs/docs: the English source, to be preferred for reference content.

## For you
Skip unless you contribute to the translation: to learn Vue, the published site is enough.
