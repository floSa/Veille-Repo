---
schema: 1
depot: Bootstrap-Academy/frontend
source_readme_sha: 5f88adc7577511da
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# Bootstrap-Academy/frontend

> **Interface Nuxt** de la plateforme d'apprentissage Bootstrap Academy, pour ses contributeurs.

## Le problème
La plateforme de cours a besoin d'une interface web pour le catalogue, les leçons et les achats.

## Ce que ça fait vraiment
Affiche pages et layouts, protégés par des middlewares.
Alimente le catalogue de cours par composables et utilitaires.
Exécute les activités via un moteur de protocole de leçons validé par des schémas.
Documente conditions d'achat et rétractation.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app.vue"] --> LAY["layouts/default.vue"]
  LAY --> PG["pages/learn.vue"]
  MW["middleware/auth.ts"] --> PG
  PG --> CO["components/learning"]
  CO --> LP["lesson-protocol/engine.ts"]
  LP --> SCH["schemas"]
```

## Essayer
```bash
npm ci
npm run dev
```

## Coût et pièges
Version exacte de Node fixée dans `.node-version`. Comptes distincts entre test et production.
Le backend n'est pas dans ce dépôt ; AGPL-3.0 à respecter.

## Ce que ce n'est pas
Pas une plateforme d'apprentissage autonome : c'est le seul frontend.
Les tickets généraux vont dans le dépôt principal.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : front lié à un service précis ; le protocole de leçons est le seul point à lire par curiosité.

