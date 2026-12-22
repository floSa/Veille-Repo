# S3DFX-CYBER/GSoC-Org-Finder-

> **Static site for choosing a Google Summer of Code 2026 organisation, aimed at applicants.**

## The problem
Going through the 184+ organisations by hand is tedious.

## What it actually does
Search, filters by language and competition, comparison of three organisations.
A Vercel function queries GitHub for statistics and beginner issues.
Analytics limited to `localStorage`.

## How it is wired
```mermaid
flowchart TD
  F["fetch-official-projects.js"] --> P["data/projects-2026.json"]
  P --> APP["src/js/app.js"]
  H["index.html"] --> APP
  APP --> R["recommender.js"]
  API["api/github.js"] --> APP
  SW["sw.js"] --> H
```

## Trying it
```bash
node agent/scripts/validate-ideas-urls.js
npm test
vercel dev
vercel --prod
```

## Cost and gotchas
Free (Apache-2.0). Live statistics require a `GITHUB_TOKEN`.
The advertised competition level is subjective, and the 2026 application dates have passed.

## What it is not
Not an official Google site.
The data is maintained by hand.

## Alternatives
- summerofcode.withgoogle.com: the official source cited by the README.

## For you
Skip: useful to GSoC applicants, not to data or AI work.
