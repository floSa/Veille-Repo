# vuejs-translations/docs-zh-cn

> **Chinese translation** of the official Vue documentation, for Chinese-speaking developers.

## The problem
The English documentation holds back some users.

## What it actually does
A translated mirror, with no additions or cuts, built with VitePress.
A script and a Claude skill help keep up with the English version.

## How it is wired
```mermaid
flowchart TD
  SY["scripts/sync.js"] --> G["src/guide"]
  SK[".claude/skills"] --> G
  CFG["config.ts"] --> G
  CFG --> TH["theme/index.ts"]
  LINT[".zhlintrc"] --> API["src/api"]
```

## Trying it
```bash
pnpm i
pnpm run dev
corepack enable
```

## Cost and gotchas
Node 20 or higher. Some paragraphs may remain untranslated.

## What it is not
It is not original content or the Vue framework.

## Alternatives
None named; the English repository remains the source.

## For you
Skip if you do not read Chinese, as the content is the same as the original.
