---
schema: 1
depot: primefaces/primevue
source_readme_sha: 3e93ddda556f484a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# primefaces/primevue

> **Composants d'interface** Vue, dont ce dépôt ne reçoit plus que des correctifs de sécurité.

## Le problème
Construire tableaux, formulaires et dialogues Vue à la main est long.

## Ce que ça fait vraiment
Monorepo de composants, thèmes, icônes et formulaires, compilés par Rollup.
Le développement actif se poursuit sous PrimeUI.
Les versions MIT existantes restent MIT.

## Comment c'est branché
```mermaid
flowchart TD
  CO["packages/core"] --> PV["packages/primevue"]
  TH["packages/themes"] --> PV
  IC["packages/icons"] --> PV
  FM["packages/forms"] --> PV
  PV --> SH["apps/showcase"]
  PV --> VO["apps/volt"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Versions MIT gratuites ; le modèle de PrimeUI n'est pas détaillé ici. Issues en lecture seule.

## Ce que ce n'est pas
Pas un projet abandonné en sécurité, mais sans nouveautés ici.
Pas réservé à un autre framework que Vue.

## Alternatives
PrimeUI : successeur désigné où le développement continue.

## Pour toi
À ignorer : ne pas démarrer un projet neuf sur un dépôt en fin de développement.

