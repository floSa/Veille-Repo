---
schema: 1
depot: ethereum/ethereum-org-website
source_readme_sha: 1263bb36a29b4e30
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: ignorer
---

# ethereum/ethereum-org-website

> **Code du site** ethereum.org, portail multilingue de la communauté Ethereum, ouvert aux contributeurs.

## Le problème
Une communauté mondiale a besoin d'un portail d'information à jour et traduit.
Ce dépôt permet de le maintenir par contributions.

## Ce que ça fait vraiment
Application Next.js assemblant composants, traductions, contenus et données pour chaque langue.
Déploiements de prévisualisation Netlify pour chaque pull request.
Tests unitaires, de bout en bout et Storybook.
La branche master est déployée en continu.

## Comment c'est branché
```mermaid
flowchart TD
  NET["netlify/edge-functions"] --> PX["proxy.ts"]
  PX --> LOC["app/[locale]"]
  LOC --> CMP["src/components"]
  LOC --> CT["public/content"]
  I["src/intl"] --> LOC
  API["app/api"] --> DL["src/data-layer"]
```

## Essayer
```bash
corepack enable
pnpm install
cp .env.example .env.local
pnpm dev
```

## Coût et pièges
Gratuit. Construire toutes les langues est lent : limiter avec NEXT_PUBLIC_BUILD_LOCALES=en.
Le programme de traduction n'accueille plus de nouveaux traducteurs.

## Ce que ce n'est pas
Ce n'est pas le code de la blockchain Ethereum.
Pas un modèle de site générique prêt à réutiliser.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer, sauf comme exemple d'internationalisation Next.js à grande échelle : rien de data ni d'IA.

