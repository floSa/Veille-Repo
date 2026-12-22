---
schema: 1
depot: nextcloud-libraries/nextcloud-vue
source_readme_sha: 81ff0749af2caaa9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# nextcloud-libraries/nextcloud-vue

> **Kit de composants Vue** pour construire des applications Nextcloud.

## Le problème
Chaque application Nextcloud devrait sinon refaire ses boutons, listes et navigation à sa façon.

## Ce que ça fait vraiment
Exporte les composants `Nc*`, des composables et des fonctions depuis `src/index.ts`.
Gère les traductions, avec tests unitaires et Playwright.
La v9 vise Vue 3 et Nextcloud 31+, la v8 Vue 2.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/index.ts"] --> B["NcButton.vue"]
  A --> C["NcActions.vue"]
  A --> D["NcSelect.vue"]
  C --> E["utils/focusTrap.ts"]
  D --> F["src/l10n.ts"]
  G["styleguide.config.cjs"] --> A
```

## Essayer
```bash
npm i @nextcloud/vue@next
npm ci
npm run styleguide
```

## Coût et pièges
Gratuit. L'en-tête du README indique AGPL-3.0, à vérifier avant usage ; `npm link` est déconseillé.

## Ce que ce n'est pas
Ce n'est pas un kit d'interface générique : il est calé sur Nextcloud.
Les anciennes versions sont en maintien minimal ou abandonnées.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu construis une application Nextcloud.

