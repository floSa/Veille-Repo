---
schema: 1
depot: S3DFX-CYBER/GSoC-Org-Finder-
source_readme_sha: d3e177b6f17699d7
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# S3DFX-CYBER/GSoC-Org-Finder-

> **Site statique pour choisir une organisation Google Summer of Code 2026, destiné aux candidats.**

## Le problème
Parcourir à la main les 184 organisations et plus est fastidieux.

## Ce que ça fait vraiment
Recherche, filtres par langage et concurrence, comparaison de trois organisations.
Une fonction Vercel interroge GitHub pour les statistiques et les tickets débutants.
Analytique limitée au `localStorage`.

## Comment c'est branché
```mermaid
flowchart TD
  F["fetch-official-projects.js"] --> P["data/projects-2026.json"]
  P --> APP["src/js/app.js"]
  H["index.html"] --> APP
  APP --> R["recommender.js"]
  API["api/github.js"] --> APP
  SW["sw.js"] --> H
```

## Essayer
```bash
node agent/scripts/validate-ideas-urls.js
npm test
vercel dev
vercel --prod
```

## Coût et pièges
Gratuit (Apache-2.0). Les statistiques en direct demandent un `GITHUB_TOKEN`.
La compétition annoncée est subjective, et les dates de candidature 2026 sont passées.

## Ce que ce n'est pas
Pas un site officiel de Google.
Les données sont tenues à la main.

## Alternatives
- summerofcode.withgoogle.com : la source officielle citée par le README.

## Pour toi
Ignorer : utile aux candidats GSoC, pas au travail data ou IA.

