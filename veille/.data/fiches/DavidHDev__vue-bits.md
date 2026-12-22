---
schema: 1
depot: DavidHDev/vue-bits
source_readme_sha: 43a5c760aa124383
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# DavidHDev/vue-bits

> **Collection de composants Vue animés** à copier dans ses projets Vue ou Nuxt.

## Le problème
Écrire soi-même animations de texte, fonds et effets d'interface coûte du temps.

## Ce que ça fait vraiment
Plus de 90 composants paramétrables par props, portage officiel de React Bits.
Chaque composant de `src/content` est décrit dans `src/constants`, puis converti en registre `public/r` installable via jsrepo.
Un site Vite présente les démos.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.ts"] --> APP["src/App.vue"]
  APP --> DEMO["src/demo"]
  CONST["src/constants"] --> DEMO
  DEMO --> CONT["src/content"]
  CONT --> GEN["generateComponent.js"]
  GEN --> REG["public/r"]
```

## Essayer
Aucune commande documentée dans le README ; les étapes figurent sur la page de chaque composant (vue-bits.dev).

## Coût et pièges
Gratuit. La licence n'est pas reconnue par GitHub : la lire avant usage commercial.

## Ce que ce n'est pas
Pas un système de design complet ni une bibliothèque de formulaires.

## Alternatives
React Bits : la version d'origine, pour un projet React.

## Pour toi
Sans intérêt data ; à retenir seulement pour habiller une démo Vue.

