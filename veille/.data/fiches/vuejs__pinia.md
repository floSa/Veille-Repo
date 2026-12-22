---
schema: 1
depot: vuejs/pinia
source_readme_sha: 39b8cdedeecf0418
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# vuejs/pinia

> **Gestion d'état** typée pour applications Vue, successeur officiel de Vuex.

## Le problème
Partager un état entre composants Vue sans store devient vite confus.
Les modules dynamiques de Vuex ne sont pas typés.

## Ce que ça fait vraiment
`createPinia` installe la racine ; chaque `defineStore` déclare un état, des getters et des actions.
Intégration aux devtools, rechargement à chaud et abonnements.
Des paquets Nuxt et de test complètent le cœur.

## Comment c'est branché
```mermaid
flowchart TD
  CP["createPinia.ts"] --> ST["store.ts"]
  ST --> SUB["subscriptions.ts"]
  ST --> DT["devtools"]
  NX["nuxt/src/module.ts"] --> CP
  TS["testing/src/testing.ts"] --> ST
```

## Essayer
```bash
npm install pinia @vue/devtools-api
```

## Coût et pièges
Gratuit, MIT. La version actuelle vise Vue 3 ; la branche v2 sert Vue 2.

## Ce que ce n'est pas
Pas une bibliothèque de requêtes ni de cache serveur.
Sans intérêt hors de l'écosystème Vue.

## Alternatives
Vuex : l'ancien store, que Pinia remplace.

## Pour toi
À surveiller : à connaître seulement si tu bâtis une interface Vue autour d'un modèle.

