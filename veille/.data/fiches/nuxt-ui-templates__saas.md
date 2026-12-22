---
schema: 1
depot: nuxt-ui-templates/saas
source_readme_sha: a0c314dcc809e7dc
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# nuxt-ui-templates/saas

> Modèle de site SaaS Nuxt avec accueil, tarifs, blog et documentation, pour démarrer un produit.

## Le problème
Monter les pages vitrines d'un SaaS depuis zéro est répétitif.

## Ce que ça fait vraiment
Fournit des pages d'accueil, de tarifs, de blog, de documentation et de journal des changements avec Nuxt UI.
Le contenu vit dans `content/`, décrit par des collections dans `content.config.ts`.

## Comment c'est branché
```mermaid
flowchart TD
  NC["nuxt.config.ts"] --> AV["app/app.vue"]
  AV --> LY["layouts/default.vue"]
  LY --> PG["pages/index.vue"]
  CT["content.config.ts"] --> CI["content/"]
  CI --> PG
  CI --> BL["pages/blog"]
  CI --> DC["pages/docs"]
```

## Essayer
```bash
npm create nuxt@latest -- -t ui/saas
pnpm install
pnpm dev
```

## Coût et pièges
Node et pnpm ; le serveur de développement écoute sur le port 3000.

## Ce que ce n'est pas
Ce n'est pas un SaaS fonctionnel : rien n'indique d'authentification ni de paiement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : gabarit web marketing, utile seulement si tu dois habiller un produit data avec un site vitrine.

