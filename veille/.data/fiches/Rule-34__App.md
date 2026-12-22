---
schema: 1
depot: Rule-34/App
source_readme_sha: c44e003987bd4085
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Rule-34/App

> **Application web progressive pour parcourir des sites de contenu adulte de type booru.**

## Le problème
Les différents booru ont chacun leur interface, peu adaptée au mobile.

## Ce que ça fait vraiment
Agrège plusieurs sources derrière une seule navigation avec recherche par tags, sur tout navigateur moderne. Une option premium synchronise les données via PocketBase. Application Nuxt 4.

## Comment c'est branché
```mermaid
flowchart TD
  PG["posts/[domain]/[tag].vue"] --> PC["PostComponent.vue"]
  PG --> BL["useBooruList.ts"]
  DB["premium/dashboard.vue"] --> CS["usePremiumCloudSync.ts"]
  CS --> RP["PremiumCloudRepository.ts"]
  RP --> PB["usePocketbase.ts"]
  NX["nuxt.config.ts"] --> CSP["config/csp.ts"]
```

## Essayer
```bash
cp .example.env .env
pnpm install
pnpm dev
```

## Coût et pièges
Développement avec Node 24 et pnpm 11.2.2 ou plus, clone avec sous-modules. Contenu adulte explicite : à ne pas ouvrir sur un poste professionnel.

## Ce que ce n'est pas
Ne stocke pas le contenu : il passe par une API vers les booru. Ce n'est pas un jeu de données.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : contenu pour adultes sans rapport avec un profil data, IA ou MLOps.

