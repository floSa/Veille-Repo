---
schema: 1
depot: jetlinks/jetlinks-ui-vue
source_readme_sha: adf5aa847ea8f580
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# jetlinks/jetlinks-ui-vue

> **Interface Vue de la plateforme IoT JetLinks, avec modules métier intégrés par subtree.**

## Le problème
Administrer une plateforme IoT demande une console web.
Ici, plusieurs sous-dépôts métier doivent être assemblés correctement.

## Ce que ça fait vraiment
Application Vue dont `src/modules` contient les modules métier embarqués par `git subtree`.
Vite et des plugins maison la construisent ; nginx la sert.
La documentation est en chinois.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.ts"] --> A["src/App.vue"]
  A --> L["src/layout"]
  L --> V["src/views"]
  V --> MO["src/modules"]
  MO --> API["src/api"]
  VI["vite.config.ts"] --> CF["configs/plugin"]
```

## Essayer
```bash
pnpm install
pnpm update:tsconfig
pnpm dev
pnpm build
```

## Coût et pièges
Node 20+, pnpm 10+ ; `pnpm update:tsconfig` est obligatoire, et la mise à jour des subtrees demande une clé SSH.
Après connexion, les menus s'initialisent via `/init-home`.

## Ce que ce n'est pas
Ce n'est que le front : le serveur JetLinks n'est pas inclus.
Aucune licence déclarée au catalogue, donc réutilisation non autorisée par défaut.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : interface IoT sans licence, sans usage direct pour la donnée ou l'IA.

