---
schema: 1
depot: nuxt/devtools
source_readme_sha: eeb8e997b78c937d
ecrite_le: 2026-12-22
nature: extension
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [télémétrie]
verdict: ignorer
---

# nuxt/devtools

> **Outils de développement intégrés aux applications Nuxt, pour développeurs Vue.**

## Le problème
Inspecter une application Nuxt à la main ralentit le développement.

## Ce que ça fait vraiment
La version 4 s'affiche dans le panneau Vite DevTools sous le groupe Nuxt.
Elle est activée par défaut et s'ouvre au clavier.
Une API permet aux modules d'ajouter leurs outils.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["pnpm-workspace.yaml"] --> DT["packages/devtools"]
  DT --> KIT["packages/devtools-kit"]
  DT --> UI["packages/devtools-ui-kit"]
  ONB["devtools-onboard"] --> DT
  PG["playgrounds"] --> DT
  E2E["tests/e2e"] --> PG
```

## Essayer
```js
export default defineNuxtConfig({
  devtools: {
    enabled: true
  }
})
```

## Coût et pièges
La v4 exige Nuxt 4.5 ou plus (Vite 8).
Une télémétrie anonyme est activée ; DO_NOT_TRACK=1 la coupe.

## Ce que ce n'est pas
Pas un outil pour d'autres cadres que Nuxt, ni utile en production.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, sauf si tu développes le front d'une application IA en Nuxt.

