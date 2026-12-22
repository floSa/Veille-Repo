# project-trans/RLE-wiki

> **Chinese-language wiki on the daily life of trans and gender-diverse people.**

## The problem
Advice on social life during a transition is scattered.

## What it actually does
Markdown pages organized under `docs/`: campus, admission, style, studying abroad, voice and health.
VitePress site published on Cloudflare Pages with a theme shared by the organization.

## How it is wired
```mermaid
flowchart TD
  A["docs/campus"] --> F[".vitepress/config.ts"]
  B["docs/admission"] --> F
  E["docs/others"] --> F
  F --> G["theme/index.ts"]
  I["docs/public"] --> K["Cloudflare Pages"]
  F --> K
```

## Trying it
```bash
pnpm update @project-trans/vitepress-theme-project-trans@prerelease
```

## Cost and gotchas
Site under construction, incomplete pages.
Production uses a theme version different from the repository's.

## What it is not
Not medical advice.
Not reusable software.

## Alternatives
No alternative repository named in the README.

## For you
Skip on the work side: community content in Chinese, with no link to data or AI.
