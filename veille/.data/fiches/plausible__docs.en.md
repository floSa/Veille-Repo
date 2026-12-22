# plausible/docs

> **Docusaurus sources** for the Plausible Analytics documentation.

## The problem
The documentation of a web analytics product must stay versioned and editable through pull requests.

## What it actually does
Assembles Markdown pages into a static site, with proxy guides, custom properties, the Stats and Events APIs and an API playground.

## How it is wired
```mermaid
flowchart TD
  GU["docs guides"] --> SB["sidebars.js"]
  SB --> DC["docusaurus.config.js"]
  TH["src/theme"] --> DC
  API["stats-api.md"] --> PL["apiv2-playground.tsx"]
  PL --> EX["apiv2-examples"]
```

## Trying it
```bash
npm install
npm run start
npm run build
```

## Cost and gotchas
Free; Node required, and Caddy to serve it with plausible/analytics.

## What it is not
Not the Plausible software itself.

## Alternatives
- plausible/analytics: the application repository, if the product is what interests you.

## For you
Skip it: product documentation; read it online if you use Plausible, no need to clone.
