# imsyy/vitepress-theme-curve

> **VitePress blog theme** in Chinese, designed first for its author's own use.

## The problem
VitePress's default theme targets documentation, not a personal blog with archives and categories.

## What it actually does
The Markdown files in `posts` and `pages` become a static site with pagination and built-in pages. Configuration goes through `themeConfig.mjs`. Only the Artalk comment system is supported.

## How it is wired
```mermaid
flowchart TD
  conf["config.mjs"] --> init["init.mjs"]
  conf --> theme["theme : App.vue"]
  posts["posts/"] --> theme
  pages["pages/"] --> theme
  vercel["vercel.json"] --> pkg["package.json"]
```

## Trying it
```bash
pnpm install
pnpm build
```

## Cost and gotchas
Archived repository, with a configuration the author considers possibly incomplete. The documentation is in Chinese.

## What it is not
It is not a maintained or general-purpose theme: a rewrite in Nuxt was announced.

## Alternatives
None named in the README.

## For you
Skip: archived theme, to avoid for a new technical blog.
