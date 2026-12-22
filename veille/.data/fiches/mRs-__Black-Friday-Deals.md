---
schema: 1
depot: mRs-/Black-Friday-Deals
source_readme_sha: b3781fc8d0d68cef
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# mRs-/Black-Friday-Deals

> Liste de promotions Black Friday sur des logiciels et livres macOS, iOS.

## Le problème
Les promotions logicielles de fin d'année sont dispersées.

## Ce que ça fait vraiment
Recense les offres avec codes, par catégories : développement, IA, marketing, sécurité.
Les contributions passent par pull request et sont validées par des scripts.
Un site statique est généré à partir des mêmes données.

## Comment c'est branché
```mermaid
flowchart TD
  CAT["deals/categories.yml"] --> SL["scripts/lib/catalog.mjs"]
  D["deals/2026"] --> SL
  SL --> VAL["validate.mjs"]
  SL --> BR["build-readme.mjs"]
  D --> SITE["site/build.mjs"]
  TS["tests/catalog.test.mjs"] --> SL
```

## Essayer
Aucune commande documentée pour l'utilisateur ; le déploiement se fait par GitHub Actions.

## Coût et pièges
Consultation gratuite. Le README affiche des offres 2025 avec dates limites probablement expirées.

## Ce que ce n'est pas
Pas un comparateur vérifié : les offres sont déclarées par les contributeurs, souvent leurs propres produits.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : intérêt saisonnier et commercial, sans valeur technique.

