---
schema: 1
depot: zeon-studio/hugoplate
source_readme_sha: c047097d8f86a8cf
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# zeon-studio/hugoplate

> **Modèle de site** Hugo et Tailwind, pour démarrer un blog ou une vitrine statique.

## Le problème
Monter un site Hugo complet demande recherche, multilingue, SEO et déploiement à assembler.

## Ce que ça fait vraiment
Il fournit plus de quinze pages, multi-auteurs, recherche, mode sombre, étiquettes et commentaires.
La configuration passe par des fichiers TOML et JSON ; des scripts installent le thème.
Des configurations existent pour Netlify, Vercel, GitHub Actions, GitLab CI et Amplify.

## Comment c'est branché
```mermaid
flowchart TD
  S["scripts/projectSetup.js"] --> H["exampleSite/hugo.toml"]
  H --> B["layouts/baseof.html"]
  P["params.toml"] --> E["_partials/essentials"]
  B --> E
  MD["content/english/blog"] --> L["blog/list.html"]
  B --> N["netlify.toml"]
```

## Essayer
```bash
npm run project-setup
npm install
npm run dev
npm run build
```

## Coût et pièges
Hugo Extended 0.144+, Node 22+ et Go 1.24+. Penser à changer `baseURL`. L'éditeur Sitepins est un service tiers proposé.

## Ce que ce n'est pas
Pas un CMS auto-hébergé ni un générateur de documentation d'API. Certaines commandes de retrait doivent précéder `project-setup`.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Option correcte pour un portfolio ou un blog technique statique ; inutile si ta documentation vit déjà dans un autre outil.

