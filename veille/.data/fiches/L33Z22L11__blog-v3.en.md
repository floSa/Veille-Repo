# L33Z22L11/blog-v3

> **Personal Nuxt 4 blog reusable as a theme, for front-end developers.**

## The problem
Setting up a polished static blog with feeds, friend links and search requires a lot of assembly.

## What it actually does
"Clarity" theme: Markdown articles via Nuxt Content, Atom and OPML feeds, statistics, Twikoo comments, initialisation script. Static deployment on Vercel, Netlify, Cloudflare or EdgeOne. Documentation in Chinese.

## How it is wired
```mermaid
flowchart TD
  CT["content/"] --> APP["app/"]
  APP --> SRV["server/api et routes"]
  BC["blog.config.ts"] --> APP
  NX["nuxt.config.ts"] --> APP
  APP --> DIST["pnpm generate vers dist"]
  RD["redirects.json"] --> APP
```

## Trying it
```bash
pnpm i
pnpm init-project
pnpm dev
pnpm generate
```

## Cost and gotchas
Node 22.19+, 24.11+ or 26+. `init-project` erases the whole `content` folder: back it up first. The author's articles are under CC BY-NC-SA, not to be republished.

## What it is not
Not a turnkey theme: a heavily customised blog, with sometimes breaking changes, that requires front-end skills.

## Alternatives
- it985/hugo-theme-clarity: Hugo port in progress.
- acanyo/theme-clarity: port for Halo.
- jkjoy/theme-clarity: port for Typecho.

## For you
Skip: a simpler generator is enough for a technical data blog.
