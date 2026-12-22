---
schema: 1
depot: plausible/docs
source_readme_sha: b12b4f13e10022ed
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# plausible/docs

> **Sources Docusaurus** de la documentation de Plausible Analytics.

## Le problème
La documentation d'un produit d'analyse web doit rester versionnée et modifiable par pull request.

## Ce que ça fait vraiment
Assemble les pages Markdown en site statique, avec guides de proxy, propriétés personnalisées, API Stats et Events et un terrain de jeu d'API.

## Comment c'est branché
```mermaid
flowchart TD
  GU["docs guides"] --> SB["sidebars.js"]
  SB --> DC["docusaurus.config.js"]
  TH["src/theme"] --> DC
  API["stats-api.md"] --> PL["apiv2-playground.tsx"]
  PL --> EX["apiv2-examples"]
```

## Essayer
```bash
npm install
npm run start
npm run build
```

## Coût et pièges
Gratuit ; Node requis, et Caddy pour servir avec plausible/analytics.

## Ce que ce n'est pas
Pas le logiciel Plausible lui-même.

## Alternatives
- plausible/analytics : le dépôt de l'application, si c'est le produit qui t'intéresse.

## Pour toi
Ignorer : documentation d'un produit ; à lire en ligne si tu utilises Plausible, sans besoin de cloner.

