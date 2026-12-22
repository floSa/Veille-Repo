# vuejs/docs

> Sources of the official Vue documentation, for its readers and contributors.

## The problem
A framework's documentation has to keep up with its changes.
There needs to be a shared base where it can be corrected and enriched.

## What it actually does
The repository holds the Markdown pages of vuejs.org and its theme.
VitePress generates the static site from `src`, with embedded Vue components.
Writing guides frame contributions.
Deployment relies on the netlify.toml and vercel.json files.

## How it is wired
```mermaid
flowchart TD
  src["src Markdown"] --> vp[".vitepress/config.ts"]
  theme[".vitepress/theme"] --> vp
  vp --> ci[".github/workflows"]
  ci --> net["netlify.toml"]
  ci --> ver["vercel.json"]
```

## Trying it
No command documented in the README, which points to the VitePress and writing guides.

## Cost and gotchas
Free to read.
The licence is not identified by GitHub: check it before any reuse.

## What it is not
Not the code of the Vue framework.
Not a documentation generator reusable as is.

## Alternatives
None named in the README.

## For you
Skip unless you contribute to Vue: these are front-end documentation pages, outside the data and AI scope.
