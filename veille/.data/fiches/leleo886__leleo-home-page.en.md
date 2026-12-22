# leleo886/leleo-home-page

> **Personal page in Vue and Vuetify, configurable through a single file, documented in Chinese.**

## The problem
Creating a showcase page with projects and skills without coding it from scratch.

## What it actually does
Displays an avatar, skills, projects, wallpaper and music.
Everything is set in `config.js` or through the `VITE_CONFIG` variable.
Deployment on Vercel or Cloudflare Pages.

## How it is wired
```mermaid
flowchart TD
  H["index.html"] --> M["src/main.js"]
  M --> A["src/App.vue"]
  C["src/config.js"] --> A
  A --> R["hoemright.vue"]
  R --> T["tabs"]
  T --> P["polarchart.vue"]
```

## Trying it
```bash
git clone https://github.com/leleo886/leleo-home-page.git
cd leleo-home-page
npm install
npm run dev
```

## Cost and gotchas
Free (MIT). `.vercel.app` domains may be unreachable in mainland China.
The priority between `config.js` and the environment variable differs between Vercel and Cloudflare.

## What it is not
Not a CMS or a blog.
A badly formatted JSON variable breaks the display.

## Alternatives
None named in the README.

## For you
Skip it: a web showcase template, with no data or AI contribution.
