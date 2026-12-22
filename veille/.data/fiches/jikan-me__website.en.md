# jikan-me/website

> **SvelteKit showcase site** for Jikan, an unofficial MyAnimeList API.

## The problem
Presenting the API and listing the community's integrations and projects.

## What it actually does
Home and showcase pages fed by JavaScript data files that are extended by pull request. SCSS styling, Netlify deployment.

## How it is wired
```mermaid
flowchart TD
  LAY["+layout.svelte"] --> NAV["Nav.svelte"]
  PAGE["+page.svelte"] --> REQ["RequestExamples.svelte"]
  PAGE --> CARD["IntegrationCard"]
  SHOW["showcase/+page.svelte"] --> CARD
  CARD --> INT["integrations.js"]
  CARD --> SD["showcase.js"]
```

## Trying it
```bash
npm run dev -- --open
npm run build
```

## Cost and gotchas
Free; Netlify builds and deploys from the repository. No licence declared.

## What it is not
It is not the Jikan API: only its site.

## Alternatives
No alternative named in the README.

## For you
Skip: for anime data, the API is what matters, not this site.
