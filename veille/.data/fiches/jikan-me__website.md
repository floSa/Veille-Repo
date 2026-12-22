---
schema: 1
depot: jikan-me/website
source_readme_sha: 8a8813858d52b75b
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# jikan-me/website

> **Site vitrine SvelteKit** de Jikan, API non officielle de MyAnimeList.

## Le problème
Présenter l'API et recenser les intégrations et projets de la communauté.

## Ce que ça fait vraiment
Pages d'accueil et de vitrine alimentées par des fichiers de données JavaScript qu'on complète par pull request. Style SCSS, déploiement Netlify.

## Comment c'est branché
```mermaid
flowchart TD
  LAY["+layout.svelte"] --> NAV["Nav.svelte"]
  PAGE["+page.svelte"] --> REQ["RequestExamples.svelte"]
  PAGE --> CARD["IntegrationCard"]
  SHOW["showcase/+page.svelte"] --> CARD
  CARD --> INT["integrations.js"]
  CARD --> SD["showcase.js"]
```

## Essayer
```bash
npm run dev -- --open
npm run build
```

## Coût et pièges
Gratuit ; Netlify construit et déploie à partir du dépôt. Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas l'API Jikan : seulement son site.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : pour des données d'anime, c'est l'API qui compte, pas ce site.

