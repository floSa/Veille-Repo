---
schema: 1
depot: kailong321200875/vue-element-plus-admin
source_readme_sha: ea67950537c648d2
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# kailong321200875/vue-element-plus-admin

> **Gabarit d'interface d'administration en Vue 3 et Element Plus**, pour développeurs web.

## Le problème
Chaque back-office refait routes, sessions, mises en page, formulaires et traductions avant le premier écran métier.

## Ce que ça fait vraiment
Routes fournies par l'API, quatre mises en page, mode mobile, thèmes et langues.
Workspace pnpm avec paquets partagés (composants, hooks CRUD et formulaires, client de requêtes).
API simulée intégrée, documentation VitePress.

## Comment c'est branché
```mermaid
flowchart TD
  WS["pnpm-workspace.yaml"] --> AD["apps/admin"]
  DOC["apps/docs"] --> AD
  AD --> CP["packages/components"]
  AD --> HK["packages/hooks"]
  AD --> RQ["packages/request"]
  AD --> ST["packages/styles"]
```

## Essayer
```bash
git clone --branch master --single-branch https://github.com/kailong321200875/vue-element-plus-admin.git
cd vue-element-plus-admin
pnpm install
pnpm dev:admin
```

## Coût et pièges
Node 20.19 ou plus et pnpm. Identifiants de démonstration `admin`/`admin`. L'API simulée est embarquée aussi en production si `VITE_USE_MOCK=true`.

## Ce que ce n'est pas
Pas un back-office complet : le métier, le serveur et le contrôle des droits restent à écrire. Les paquets ne sont pas publiés sur npm.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, sauf si tu dois bâtir une console d'administration pour un modèle en production : sinon trop de front pour ton besoin.

