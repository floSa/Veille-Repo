---
schema: 1
depot: iview/iview
source_readme_sha: 9fb257fccf19237b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# iview/iview

> **Bibliothèque de composants** d'interface Vue.js 2 pour développeurs d'applications web.

## Le problème
Créer soi-même tableaux, formulaires et sélecteurs de date prend beaucoup de temps.

## Ce que ça fait vraiment
Elle fournit des composants Vue avec styles Less, traductions et déclarations TypeScript.
`src/index.js` les exporte, avec mixins et directives partagés.
Elle annonce le support de SSR, Nuxt, TypeScript et Electron.

## Comment c'est branché
```mermaid
flowchart TD
  I["src/index.js"] --> C["src/components"]
  C --> M["mixins/emitter.js"]
  C --> D["directives/clickoutside.js"]
  I --> L["locale/index.js"]
  C --> S["styles/components"]
  T["types/index.d.ts"] --> I
```

## Essayer
```bash
npm install iview --save
```

## Coût et pièges
Gratuit. Licence non identifiée par GitHub, et dernier push en janvier 2024.
Plus de 1 200 tickets ouverts ; certains composants ne fonctionnent pas sur IE.

## Ce que ce n'est pas
Pas compatible avec Vue 3 d'après le README, qui ne cite que Vue 1 et 2.
Pas un cadre applicatif complet.

## Alternatives
- iView-Admin : gabarit d'administration du même écosystème.

## Pour toi
À ignorer : composants Vue 2 peu actifs, à éviter pour un nouveau tableau de bord de modèles.

