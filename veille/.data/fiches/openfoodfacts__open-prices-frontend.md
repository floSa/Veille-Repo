---
schema: 1
depot: openfoodfacts/open-prices-frontend
source_readme_sha: dd449075df63d12b
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [licence copyleft]
verdict: surveiller
---

# openfoodfacts/open-prices-frontend

> **Interface Vue.js d'Open Prices** pour ajouter et consulter des prix alimentaires.

## Le problème
Les prix en magasin sont rarement disponibles sous forme de données ouvertes.

## Ce que ça fait vraiment
Application Vue 3 avec scan de code-barres, pages et composants, traductions, données de marques et de pays régénérées par des scripts Python, tests Cypress. Elle s'appuie sur un serveur Open Prices.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/main.js"] --> APP["App.vue"]
  APP --> RT["router.js"]
  RT --> VIEWS["src/views"]
  VIEWS --> COMP["BarcodeScannerDialog"]
  GEN["generate_brands_json.py"] --> DATA["src/data"]
  VIEWS --> DATA
  E2E["tests/e2e"] --> VIEWS
```

## Essayer
Aucune commande documentée dans ce README : voir CONTRIBUTING.md.

## Coût et pièges
Node et yarn, plus un serveur Open Prices. Les données sont sous ODbL (mention de la source et reversement) ; le code sous AGPL-3.0.

## Ce que ce n'est pas
Ce n'est pas l'API ni la base de prix, qui sont dans le dépôt serveur.

## Alternatives
- openfoodfacts/open-prices : le serveur et l'API, à préférer pour exploiter les données.

## Pour toi
À surveiller pour les données : l'API Open Prices peut alimenter une analyse d'inflation, ce front ne sert qu'à la saisie.

