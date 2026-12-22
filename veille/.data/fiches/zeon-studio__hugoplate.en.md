# zeon-studio/hugoplate

> **Site template** with Hugo and Tailwind, to start a blog or a static showcase.

## The problem
Setting up a complete Hugo site requires assembling search, multilingual support, SEO and deployment.

## What it actually does
It provides more than fifteen pages, multiple authors, search, dark mode, tags and comments.
Configuration goes through TOML and JSON files; scripts install the theme.
Configurations exist for Netlify, Vercel, GitHub Actions, GitLab CI and Amplify.

## How it is wired
```mermaid
flowchart TD
  S["scripts/projectSetup.js"] --> H["exampleSite/hugo.toml"]
  H --> B["layouts/baseof.html"]
  P["params.toml"] --> E["_partials/essentials"]
  B --> E
  MD["content/english/blog"] --> L["blog/list.html"]
  B --> N["netlify.toml"]
```

## Trying it
```bash
npm run project-setup
npm install
npm run dev
npm run build
```

## Cost and gotchas
Hugo Extended 0.144+, Node 22+ and Go 1.24+. Remember to change `baseURL`. The Sitepins editor is an offered third-party service.

## What it is not
Not a self-hosted CMS or an API documentation generator. Some removal commands must come before `project-setup`.

## Alternatives
No alternative repository named in the README.

## For you
A decent option for a portfolio or a static tech blog; pointless if your documentation already lives in another tool.
