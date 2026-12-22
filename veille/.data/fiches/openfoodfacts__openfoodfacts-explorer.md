---
schema: 1
depot: openfoodfacts/openfoodfacts-explorer
source_readme_sha: f7b31ea7761a834f
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: fondation
alertes: [licence copyleft]
verdict: surveiller
---

# openfoodfacts/openfoodfacts-explorer

> **Nouveau frontal SvelteKit** d'Open Food Facts pour chercher, comparer et enrichir des produits.

## Le problème
L'interface actuelle évolue lentement et complique les contributions.

## Ce que ça fait vraiment
Recherche, scan de code-barres, fiche produit, panneaux de connaissance, prix, comparaison.
Édition des informations, nutrition et photos après connexion OAuth.
Interroge les API Open Food Facts et Open Prices.

## Comment c'est branché
```mermaid
flowchart TD
S["search/+page.svelte"] --> SA["search.ts"]
SA --> API["API Open Food Facts"]
SC["scan"] --> P["fiche produit"]
P --> PA["product.ts"]
PA --> API
P --> PR["Prices.svelte"]
E["édition"] --> PA
```

## Essayer
```bash
cp .env.example .env
pnpm install
pnpm run dev
```

## Coût et pièges
Développement précoce, pas prêt pour la production selon le README.
AGPL-3.0.

## Ce que ce n'est pas
Pas la base de données elle-même.
Pas le site officiel en service.

## Alternatives
Aucune nommée hors le frontal actuel d'Open Food Facts.

## Pour toi
Surveiller, car les données ouvertes Open Food Facts servent à des projets data, mais ce dépôt n'en est que l'interface.

